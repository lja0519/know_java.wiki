원인 파악	
새로운 index 를 만들고 걸었지만 해당 index 를 타지 못해 발생 	
	
해결방법	
1) DEV DB	
	기존에 없던 table 은 analyze table XXX 로 mysql 엔진이 인덱스 공부를 하게 시킴 
2) REAL DB	
	ㄴ stage DB
	analyze table 명령어로 해결함 (테이블을 새로 만들 경우, row 가 적을 경우 유효함)
	ㄴ master DB
	DEV DB 가 index 를 잘 타서 잘 될줄 알았지만  REAL DB 는 slow query exception 을 냄
	analyze table 명령어로 해결이 안됌
이 경우엔
	1) table drop 2) index drop , create 를 해야 하는데 이미 존재하는 테이블이고 row 가 1600만 row 가 있어서 새로 만든 index (아직 서비스상에서 쓰지 않음) 를 drop, 재생성 하니 index 를 탐 -> 오래 걸리지는 않았음. 몇 분 내 작업
	
결론	
	1. analyze table 명령어를 날린다
	2. index drop , create 를 한다 
	
	
	
주의	
	이미 서비스 중인 table & row 수가 크면 analyze, index 하는 동안 걸리는 시간이 길수 있음 -> 서비스에 영향을 줄 수 있으므로 DA 와 함께 작업해야 함