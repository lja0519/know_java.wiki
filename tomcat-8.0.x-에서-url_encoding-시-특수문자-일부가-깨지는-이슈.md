원인 파악	
1. - 클라이언트에서 사용하는 라이브러리 up 을 해서 일부가 url_encoding 을 하지 않고 있었음 	
2. tomcat 8.0.x 버전 이상에서 특수문자 일부가 url_encoding 이 깨지는 문제가 발생	
	https://stackoverflow.com/questions/46567332/getting-400-bad-request-with-tomcat-8-5-9?noredirect=1&lq=1
	
해결방법	
1. 클라이언트가 url_encoding() 을 한다 	
	- 클라이언트가 다른 라이브러리를 사용해서 해결함 
2. 톰캣 버전을 하위로 바꾼다.	
	- 앞으로 서버 유지관리를 위해서는 지양
3. 톰캣 conf 파일에 해당 특수문자를 명시한다	
	- 특수문자를 일일히 다 입력해야 하는지, 서버 이전시 conf 파일을 가지고 다녀야 하는 유지보수 문제가 생김
	
참고	
- https://stackoverflow.com/questions/41053653/tomcat-8-is-not-able-to-handle-get-request-with-in-query-parameters/41150474
	
	