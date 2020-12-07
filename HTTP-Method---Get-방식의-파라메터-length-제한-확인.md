1. 상세히는 get url (header)  length 제한으로 인한 POST 방식의 도입입니다.
2. 기존 API는 GET방식만 받다가 (메소드 제한은 걸지 않았지만, GET 방식으로 통용되어 왔음)
3. 유저 입력값이 많아지면서 parameter length 문제로 POST 방식을 도입해야 겠다고 생각했습니다
-> 기존에 알고 있던 지식으로 GET방식은 url 길이 제한(2천 byte 정도) 이 있으니,  POST 방식을 도입해야 겠다고 생각

4. 코드 리뷰 과정에서 아르센께서 최신 문서에 의하면 length 제한이 많이 풀렸다 하여 검색해 보았습니다.
5. https://stackoverflow.com/questions/417142/what-is-the-maximum-length-of-a-url-in-different-browsers 에 따르면 따로 url 의 길이 제한을 두는것은 없으며, 서버는 클라이언트의 요청길이에 응답을 하게 설계되어 있어야 하지만, 일반적으로 2천자 이상 지원을 하지 않는다고 합니다.
6. 그래서 2천자 이상 지원을 해도 된다는 생각에 카맵 적용을 한번 생각해 보았고, 소스를 뜯어보았습니다.
7. Controller는 HttpServletRequest 를 상속 받고 있고, HttpServletRequest는 ServletRequest 를 상속받고 있습니다. 
SerlvetRequest API를 찾아보면 "Request parameters are extra information sent with the request. For HTTP servlets, parameters are contained in the query string or posted form data.” 로 GET방식을 받을 경우엔 query string , POST 방식의 form data 를 이용하므로 length 제한 문제가 있습니다.
8. 실제로 url 에 파라메터를 담아 테스트 결과 " java.lang.IllegalArgumentException: Request header is too large” 라는 에러를 냅니다.

-> 결론: HTTP 문서상 length 제한은 없는게 맞다 -> 그러나 실제 사용할 경우에는 제한을 있다고 판단하는게 맞다 (프레임워크, 브라우저의 영향을 받음)