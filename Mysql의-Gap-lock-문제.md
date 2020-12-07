문제 발생		
즐겨찾기 INSERT / UPDATE 에서 TIMEOUT / DEADLOCK 에러가 간헐적으로 나타남		
		
원인 파악		
대량 INSERT FROM SELECT 배치잡이 일어날 때 서비스쪽 쿼리 에러가 난다는 사실을 파악함		
INSERT / DELETE / UPDATE 시 스태틱 한 값이 아닌 서브 쿼리를 이용한 값 도출은 해당 서브 쿼리가 조회하는 로우들에 대한 락을 잡기 때문에 인덱스 Gap lock이 발생하여 경쟁에서 진 서비스용 sql은 timeout error 를 뱉게 됌		
		
해결		
상세 내용 > 2번 방법으로 해결 		
		
상세 내용		
A쿼리의 Timeout ERROR 가 간헐적으로 떨어짐		
A-1)	### The error may involve favorite.addFavorite-Inline	
	### The error occurred while setting parameters	
	### SQL: INSERT INTO    stddb.map_favorite_kakao     ( `kakao_map_user_id` , `type` ,      `display1` , `display2` ,`memo` ,      `key`, `enc_x`, `enc_y`,       `route_form`,       `ext_param1`,       `ext_param2`,      `color`,`folderid`,      `createdttm`,      `updatedttm`)   VALUES     (  ? , ? ,      ? , ?, ?,      ? , HEX(AES_ENCRYPT(?, 'enc_x')) , HEX(AES_ENCRYPT(?, 'enc_y' )),       ?,      ?, ?,      ?, ?,               now()              , now()      )	
	### Cause: com.mysql.jdbc.exceptions.MySQLTimeoutException: Statement cancelled due to timeout or client request	
		
A-2)	### SQL: INSERT INTO    stddb.map_favorite_kakao     ( `kakao_map_user_id` , `type` ,      `display1` , `display2` ,`memo` ,      `key`, `enc_x`, `enc_y`,       `route_form`,       `ext_param1`,       `ext_param2`,      `color`,`folderid`,      `createdttm`,      `updatedttm`)   VALUES     (  ? , ? ,      ? , ?, ?,      ? , HEX(AES_ENCRYPT(?, 'enc_x')) , HEX(AES_ENCRYPT(?, 'enc_y' )),       ?,      ?, ?,      ?, ?,               now()              , now()      )	
	### Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction	
		
단순 INSERT 구문인데 timeout이 나서 이상하다고만 생각하다가, 대량으로 batch job 서버에서 INSERT SELECT 하는 구문이 생각남		
B)	INSERT INTO stddb.map_favorite_kakao_del (folderid, kakao_map_user_id, max_deletedttm)	
	SELECT * FROM (	
		SELECT folderid, kakao_map_user_id, MAX(IFNULL(a.deletedttm, a.updatedttm)) as new_max_deletedttm
		FROM stddb.map_favorite_kakao a
		WHERE a.folderid != 0 AND a.deletedttm < "2018-04-23 14:07:01"
		GROUP BY a.kakao_map_user_id, a.folderid
		LIMIT 500
	) a	
	ON DUPLICATE KEY UPDATE max_deletedttm = GREATEST(IFNULL(a.new_max_deletedttm, 0), max_deletedttm)	
		
-> 즐겨찾기를 삭제해본 유저가 즐겨찾기를 추가하는 시각과 배치잡 시각이 맞으면서 A 와 B 쿼리의 갭락이 발생함 (insert를 위한 select시작시 조건에 해당하는 모든 Row 를 lock 을 잡게 됌)		
이 갭락문제를 해결하려면 		
1. B쿼리의 갭락을 없애서 경합을 제거한다.		
	- INSERT FROM SELECT 중첩쿼리를 INSERT 와 SELECT 로 나눔	
	"
 SELECT a.folderid, a.kakao_map_user_id, a.max_deletedttm, a.seqs, IF(a.max_deletedttm != a.del_deletedttm, '1', '0') as deltime_sync
        FROM (
                SELECT 
                        a.folderid, 
                        a.kakao_map_user_id,    
                        NULLIF(MAX(GREATEST(a.updatedttm, IFNULL(b.max_deletedttm, 0))), 0) AS max_deletedttm, 
                        IFNULL(b.max_deletedttm, 0) as del_deletedttm,
                        GROUP_CONCAT(DISTINCT seq SEPARATOR ',') AS seqs
                FROM stddb.map_favorite_kakao a
                LEFT JOIN stddb.map_favorite_kakao_del b ON a.kakao_map_user_id = b.kakao_map_user_id AND b.folderid = a.folderid
                {}
                GROUP BY a.kakao_map_user_id, a.folderid
                LIMIT {limit}
        ) a;  

INSERT INTO stddb.map_favorite_kakao_del (folderid, kakao_map_user_id, max_deletedttm)
 VALUES ('161', '753589885', '2018-04-24 11:25:10')
 ON DUPLICATE KEY UPDATE max_deletedttm = GREATEST('2018-04-24 11:25:10', max_deletedttm)"	
		
		
2. B쿼리가 바꾼 데이터 내용이 A쿼리에게 상관 없다면 A쿼리를 실행할 때 isolation level 을 Repeatable read -> Read commited 모드로 낮춰준다 		
	- 카맵의 isolation level은 Repeatable read 모드인데  Timeout이 나는 쿼리(A쿼리) 만 read committed 레벨로 바꿈	
	제한 조건	
	- 2번 방법으로 해결하려면 다음의 2가지 조건을 만족해야 함	
	- 1. A쿼리가 처음 read (Snapshot)한 내용이 B가 변경한 내용으로 바뀌어도 상관이 없어도 된다 	
	- 2. isolation level 을 지정가능하다 	
	- 카맵 조건상 두가지 조건을 만족했지만, 기존 카맵은 isolation 개별 지정이 없었기 때문에, 이 문제로 구지 이렇게 관리해야 하나.. 라는 생각으로 1번으로 해결 가능하기에 유지보수상 2번 해결방법은 포기	
	"@Service
public class StoreServiceImpl implements StoreService {
 
    @PersistenceContext(unitName = ""persistenceUnit"")
    private EntityManager entityManager;
 
    @Override
    @Transactional(isolation = Isolation.SERIALIZABLE)
    public void purchase(Long productId) {        
        Session session = (Session) entityManager.getDelegate();
        session.doWork(new Work() {
            @Override
            public void execute(Connection connection) throws SQLException {
                LOGGER.debug(""Transaction isolation level is {}"", Environment.isolationLevelToString(connection.getTransactionIsolation()));
            }
        });
    }
}"	
		
		
참고		
https://cecil1018.wordpress.com/2016/06/18/mysql-innodb-locks/		
https://www.percona.com/blog/2012/03/27/innodbs-gap-locks/		
http://gywn.net/2012/05/mysql-transaction-isolation-level/		
		
* MySQL Isolation level		
- READ UNCOMMITTED		
- READ COMMITTED – 일반적으로 많이 사용		
- REPEATABLE READ – MySQL의 기본값		
-SERIALIZABLE		