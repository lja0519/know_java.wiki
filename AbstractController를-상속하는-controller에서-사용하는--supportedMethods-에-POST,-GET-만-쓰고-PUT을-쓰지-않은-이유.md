1. Controller는   AbstractController 를 상속하고 AbstractController는  WebContentGenerator를 상속하고 있습니다.
2. HTTP 메소드 제한을 하려고 하니 (기존엔 제한 없음) WebContentGenerator 에서 제한하는 방법을 따르는 것이 가장 간단하였습니다. 
- WebContentGeneratord 객체의 supportedMethods 사용,
`Ex)
<bean   name="/favorite/add_v2.json"
class ="kakao.map.app.controller.favorite.Favorite2AddController" >
<property name="favoriteService" ref="FavoriteService"/>
<property name="supportedMethods" value="POST"/>
</bean>
`

3. WebContentGenerator 에서는 공식적으로는 GET, POST (내부적으로는 HEAD까지 지원) 을 구별하여 http 메소드 요청을 제어합니다.
4. 따라서 기존 AbstractController를 상속 받는 카맵 프레임워크에서 프레임워크 구조를 변경하지 않는 한 GET, POST 지원만 가능하여서 이 메소드 사용 속성 제어를 두개로 제한하는 수 밖에 없었고, PUT, DELETE 는 POST 속성을 따르는게 맞다고 판단하였습니다.

-> 결론, PUT, DELETE로 상세 Http Method 제한을 두려니 기존 프레임워크를 크게 변경해야 하여 GET, POST 로 제한