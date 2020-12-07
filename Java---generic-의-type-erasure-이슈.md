문제 발생	
UserAgreeInfo info = agreeMap.get(key);	
을	
UserAgreeInfo info = agreeMap.get(key.name());	
로 코드 변경을 하면서 객체를 가져오지 못하고 null 을 가져오게 됌	
	
원인 파악	
제네릭의 erasure 기능때문에 실제로 <Enum, UserAgreeInfo> 를 리턴한걸 <String, UserAgreeInfo> 타입으로 할당받고, Enum 으로 get 하던걸 String 으로 get 해서 null 을 리턴해 주고 있었음 (Exception 은 안남)	
	
해결	
원래 코드로 원복	
	
상세 내용	
 source를 보면	
	
LoginService.java 에서	
	
HashMap<String, UserAgreeInfo> agreeMap = userDao.getAgreement(kakao_map_user_id);	
	
이렇게 agreeMap 을 받고 있고,	
	
UserDaoImpl.java 에선	
	
@SuppressWarnings({ "unchecked", "rawtypes" })	
@Override	
public HashMap<String, UserAgreeInfo> getAgreement(String kakao_user_id) {	
	
HashMap<String, UserAgreeInfo> result = (HashMap) getSqlSession().selectMap("user.selectUserAgrees", kakao_user_id, "key");	
	
return result;	
}	
	
이렇게 데이터를 주고 있었습니다.  LoginService.java 에서	
UserAgreeInfo info = agreeMap.get(key);	
-> 이 부분에서 warning 이 떠서	
UserAgreeInfo info = agreeMap.get(key.name());	
-> 으로 개발자가 변경함 
	
LoginService.java 에선	
HashMap<String, UserAgreeInfo> agreeMap 으로 key 의 type 이 String 으로 명시되어 있으니	
agreeMap.get(key); -> agreeMap.get(key) 가  agreeMap.get(key.toString()) 으로 작동해서 같은 일을 할거라고 생각했지만 	
실상 agreeMap의 타입은	
HashMap<Enum, UserAgreeInfo> agreeMap 이므로 agreeMap.get((Enum)key) != agreeMap.get((String) key.name()) 으로 작동하면서, null  value 리턴, 문제가 생긴거였습니다	
	
HashMap<String, UserAgreeInfo> agreeMap = userDao.getAgreement(kakao_map_user_id);	
개발자가 헷갈렸던 부분 ->이 부분에서 타입 캐스팅 컴파일 에러를 안뱉었으니 당연히 key 가 String 타입이라고 착각을 하게 된거였습니다.	
	
사실, 이클립스가 제네릭 경고를 해주긴 합니다. UserDaoImpl.java 에서 warning (unchecked assignment) 툴박스로 권고가 뜹니다 (이클립스가 권해주는 어노테이션. 컴파일러가 일반적으로 경고하는 내용 중 "이건 하지마"하고 제외시킬 때 쓰는 것, rawtypes : 제너릭을 사용하는 클래스 매개 변수가 불특정일 때의 경고) 	
 그래서 개발자는 습관적?으로 자동완성으로 @SuppressWarnings({ "unchecked", "rawtypes" }) 이 어노테이션을 자동완성으로 붙인걸로 보입니다.	
	
---> 근데 왜 타입 캐스팅 컴파일 에러를 안뱉었는지 궁금해 졌고, 찾아보았습니다.	
	
generic의 erasure , reflection 기능 때문에 컴파일 에러를 내지 않았던거라고 하네요.	
제가 제네릭의 erasure 을 잘 몰라 찾아보니	
“”” "erasure는 generic type 정보를 전부 제거해버리는 작업이다. List<String>을 List로 바꿔버리는 것처럼 <> 사이에 감싸진 모든 정보를 날려버린다.” ( 참고  http://ohgyun.com/51 , https://docs.oracle.com/javase/tutorial/java/generics/erasure.html  ) “”” 라고 하네요.	
	
getSqlSession()  == DefaultSqlSession.java 에서 제네릭으로 Map 을 리턴하고 있었고요.	
	
@Override	
public <K, V> Map<K, V> selectMap(String statement, Object parameter, String mapKey) {	
return this.selectMap(statement, parameter, mapKey, RowBounds.DEFAULT);	
}	
	
그래서 컴파일 시점엔 <String, UserAgreeInfo> result = <Object, Object> hashMap 할당이 되어서 컴파일 에러를 내지 않았던 거 같습니다. 경고는 해주고요.	
	
**결론	**
제네릭의 타입 캐스팅은 컴파일 에러를 안낸다! (개발자가 알아서 잘 챙겨야 함)

Intellij 컴파일러는 warning 을 띄워줍니다. 자동완성을 하면 함수 앞에 @SuppressWarnings("unchecked”) 어노테이션이 붙습니다. 
이게 type 을 raw type 으로 인식하니까 조심해라 라는 뜻이었던 것이었습니다
따라서 워닝 정도라 그냥 이 어노테이션 달고 끝낸 경우도 있었는데 조심해야 겠단 생각이 드네요... 워닝도 잘 보고 넘어가자~ -0-	

	
참고1. 제네릭. https://stackoverflow.com/questions/19163453/how-to-check-types-of-key-and-value-if-object-instanceof-hashmap “”” You can't. Due to type erasure, reflection will show you have an instance of HashMap, but the types are dropped at runtime. Effectively, you have HashMap< Object,Object >.	
That said, you still have some options, and some advice I'd suggest you take. Among them:	
* Check to see if it's an instance of 'Map' rather than 'HashMap'. It will make your API much more flexible since you most likely only care that you have rapid access by key rather than any particular impementation	
* Take advantage of java.util.Map's api which defines 'containsKey(Object)' and 'get(Object)', so you can still use mapInst.get("stringKey") safely, even without having to cast.	
* You can't ensure all values are strings, but you can take advantage of java.lang.Object's toString() method and obtain a String for each value regardless.	
In short: treat this like any Map, and attempt to access the keys as Strings even without the cast, and attempt to utilize each value as a String by doing a null check then calling .toString() and you'll have a much safer implementation.”””	
	
참고2. 제네릭. https://stackoverflow.com/questions/1129795/what-is-suppresswarnings-unchecked-in-java “”” Sometimes Java generics just doesn't let you do what you want to, and you need to effectively tell the compiler that what you're doing really will be legal at execution time.	
I usually find this a pain when I'm mocking a generic interface, but there are other examples too. It's usually worth trying to work out a way of avoiding the warning rather than suppressing it (the Java Generics FAQ helps here) but sometimes even if it is possible, it bends the code out of shape so much that suppressing the warning is neater. Always add an explanatory comment in that case!	
The same generics FAQ has several sections on this topic, starting with "What is an "unchecked" warning?" - it's well worth a read. “””	
	
참고3.@SuppressWarnings   http://agagomty.blogspot.kr/2012/12/suppresswarningsrawtypes.html	
	
	