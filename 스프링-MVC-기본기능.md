## 로깅 간단히 알아보기
앞으로 로그를 사용할 것이기 때문에 로그에 대해서 간단히 실습  
운영 시스템에서는 System.out.println() 같은 시스템 콘솔을 사용해서 필요한 정보를 출력하지 않고 별도의 로깅 라이브러리를 사용해서 로그를 출력한다.  
지금은 최소한의 사용 방법만 알아봄

### 로깅 라이브러리
스프링 부트 라이브러리를 사용하면 스프링 부트 로깅 라이브러리(spring-boot-starter-logging)가 함께 포함된다.  
스프링 부트 로깅 라이브러리는 기본으로 다음 로깅 라이브러리를 사용한다  
* SLF4J- http://www.slf4j.org
* Logback- http://logback.qos.ch

로그 라이브러리는 Logback,Log4J, Log4J2 등등 수 많은 라이브러리가 있는데, 그것을 통합해서 인터페이스로 제공하는 것이 바로 SLF4J 라이브러리다.  
SLF4J는 인터페이스이고 그 구현체로 Logback 같은 로그 라이브러리를 선택하면 됨  
실무에서는 스프링 부트가 기본으로 제공하는 Logback을 대부분 사용한다.

### 로그 선언
* private Logger log =LoggerFactory.getLogger(getClass());
* private static final Logger log = LoggerFactory.getLogger(Xxx.class);
* @Slf4j : 롬복 사용 가능

### 로그 호출
* log.info("hello")
* System.out.println("hello")
시스템 콘솔로 직접 출력하는 것 보다 로그를 사용하면 당므과 같은 장점이 있다. 실무에서는 항상 로그를 사용해야 함

### 매핑 정보
* @RestController
   - @Controller는 반환 값이 String 이면 뷰 이름으로 인식됨, 그래서 뷰를 찾고 뷰가 랜더링 됨
   - @RestController는 반환 값으로 뷰를 찾는 것이 아니라, HTTP 메세지 바디에 바로 입력함 따라서 실행 결과로 ok메세지를 받을수 있다.

### 테스트
* 로그가 출력되는 포멧 확인
    - 시간, 로그 레벨, 프로세스 ID, 쓰레드 명 , 클래스명, 로그 메세지
* 로그 레벨 설정을 통해서 출력 결과를 보자
    - LEVEL: TRACE> DEBUG > INFO > WARN > ERROR
    - 개발 서버는 debug 출력
    - 운영 서버는 info 출력
* @Slf4j 로 변경

### 로그 레벨 설정
application.properties에 
> #전체 로그 레벨 설정(기본 info)  
> logging.level.root=info  
> #hello.springmvc 패키지와 그 하위 로그 레벨 설정  
> logging.level.hello.springmvc=debug

### 올바른 로그 사용법 
* log.debug("data="+data)
   - 로그 출력 레벨을 info로 설정해도 해당 코드에 있는 "data=" +data가 실제 실행이 되어 버림 결과적으로 문자 더하기 연산이 발생 
* log.debug("data={}",data)
   - 로그 출력 레벨을 info 로 설정하면 아무일도 발생하지 않는다. 따라서 앞과 같은 의미없는 연산이 발생하지 않는다.  

### 로그 사용시 장점
* 쓰레드 정보, 클래스 이름 같은 부가 정보를 함께 볼 수 있고, 출력 모양을 조정할 수 있다.
* 로그 레벨에 따라 개발 서버에서는 모든 로그를 출력하고, 운영서버에서는 출력하지 않는 등 로그를 상황에 맞게 조절할 수 있다.
* 시스템 아웃 콘솔에만 출력하는 것이 아니라, 파일이나 네트워크 등, 로그를 별도의 위치에 남길 수 있다.  
특히 파일로 남길 때는 일별, 특정 용량에 따라 로그를 분할하는 것도 가능하다.
* 성능도 일반 System.out보다 좋다. (내부 버퍼링, 멀티 쓰레드 등등) 그래서 실무에서는 꼭 로그를 사용해야한다.

## 요청 매핑-API 에시
회원 관리를 HTTP API 로 만든다고 생각하고 매핑을 어떻게 하는지 알아보기
(실제 데이터가 넘어가는 부분은 생략하고 URL 매핑만)

### 회원 관리 API
* 회원 목록 조회: GET /users
* 회원 등록: POST /users
* 회원 조회: GET /users/{userId}
* 회원 수정: PATCH /users/{userId}
* 회원 삭제: DELETE /users/{userId}


## HTTP 요청- 기본,헤더 조회
애노테이션 기반의 스프링 컨트롤러는 다양한 파라미터를 지원한다.
이번에는 HTTP 헤더 정보를 조회하는 방법을 알아볼려고함  
* HttpServletRequest
* HttpServletResponse
* HttpMethod: HTTP 매서드를 조회한다. `org.springframework.http.HttpMethod`
* Locale: Locale 정보를 조회한다.
* `@RequestHeader MultiValueMap<String,String> headerMap`
   - 특정 HTTP 헤더를 조회한다.
   - 속성
       - 필수 값 여부: required
       - 기본 값 속성: defaultValue
* @CookieValue(value="myCookie",required=false) String cookie
   - 특정 쿠키를 조회한다.
   - 속성
       - 필수 값 여부: required
       - 기본 값: defaultValue

`MultiValueMap`  
* MAP과 유사한데, 하나의 키에 여러 값을 받을 수 있다.
* HTTP header, HTTP 쿼리 파라미터와 같이 하나의 키에 여러 값을 받을 때 사용한다.
   - keyA=value1&keyA=value2

MultiValueMap<String, String> map = new LinkedMultiValueMap();  
map.add("keyA", "value1");  
map.add("keyA", "value2");  
//[value1,value2]  
List<String> values = map.get("keyA");  

### @Slf4j
다음 코드를 자동으로 생성해서 로그를 선언해준다. 개발자는 편리하게 log라고 사용하면된다.
private static final org.slf4j.Logger log =  
org.slf4j.LoggerFactory.getLogger(RequestHeaderController.class);  


## HTTP 요청 파라미터 -쿼리 파라미터,HTML Form
### HTTP 요청 데이터 조회- 개요
서블릿에서 학습했던 HTTP 요청 데이터를 조회하는 방법을 다시 떠올려봄. 그리고 서블릿으로 학습했던 내용을 스프링이 얼마나 깔끔하고 효율적으로 바꾸어주는지 알아보자  

HTTP 요청 메세지를 통해 클라이언트에서 서버로 데이터를 전달하는 방법을 알아보자

### 클라이언트에서 서버로 요청 데이터를 전달할 때는 주로 다음 3가지 방법을 사용한다.
## GET-쿼리 파라미터
* /url?username=hello&age=20
* 메시지 바디 없이, URL의 쿼리 파라미터에 데이터를 포함해서 전달
* 예) 검색,필터,페이징등에서 많이 사용하는 방식
## POST- HTML Form
* content-type: application/x-www-form-urlencoded
* 메세지 바디에 쿼리 파라미터 형식으로 전달 username=hello&age=20
* 예) 회원가입,상품,주문,HTML Form 사용
## HTTP message body에 데이터를 직접 담아서 요청
* HTTP API에서 주로 사용,JSON,XML,TEXT
* 데이터 형식은 주로 JSON 사용
* POST,PUT,PATCH

***
## 요청 파라미터-쿼리파라미터,HTML Form 
HttpServletRequest의 request.getParameter()를 사용하면 다음 두가지 요청 파라미터를 조회할 수 있다.
### GET,쿼리 파라미터 전송
예시  
`http://localhost:8080/request-param?username=hello&age=20`
### POST,HTML Form 전송
예시  
`POST /request-param....  `  
`content-type: application/x-www-form-urlencoded`  
`username=hello&age=20`  

GET 쿼리 파라미터 전송 방식이든 ,POST HTML Form 전송 방식이든 둘다 형식이 같으므로 구분없이 조회할 수 있다.  
이것을 간단히 요청 파라미터(request parameter) 조회라 한다.

### request.getParameter()
여기서는 단순히 HttpServletRequest가 제공하는 방식으로 요청 파라미터를 조회했다.
### GET 실행
http://localhost:8080/request-param-v1?username=hello&age=20


## HTTP 요청 파라미터 -@RequestParam
스프링이 제공하는 @RequestParam을 사용하면 요청 파라미터를 매우 편리하게 사용할 수 있다.

### requestParamV2
* @RequestParam: 파라미터 이름으로 바인딩
* @ResponseBodyt: View 조회를 무시하고,HTTP message body에 직접 해당 내용 입력

@RequestParam의 name(value) 속성이 파라미터 이름으로 사용
* @RequestParam("username")String memberName
* ->request.getParameter("username")

### requestParamV3
HTTP 파라미터 이름이 변수 이름과 같으면 @RequestParam(name="xx") 생략 가능  

### requestParamV4
String , int , Integer 등의 단순 타입이면 @RequestParam 도 생략 가능

### 파라미터 필수 여부- requestParamRequired
* @RequestParam.required
   - 파라미터 필수 여부
   - 기본값이 파라미터 필수(true)이다.
* /request-param 요청
   - username이 없으므로 400 예외가 발생한다.

주의!- 파라미터 이름만 사용  
`/request-param?username=`  
파라미터 이름만 있고 값이 없는 경우 -> 빈문자로 통과

주의!- 기본형(primitive)에 null 입력
* /request-param 요청
* @RequestParam(required=false) int age

null 을 int에 입력하는 것은 불가능(500 예외 발생)  
따라서 null 을 받을 수 있는 Integer로 변경하거나, 또는 다음에 나오는 defaultValue 사용  

### 기본 값 적용 -requestParamDefault

파라미터에 값이 없는 경우 defaultValue를 사용하면 기본 값을 적용할 수 있다.  
이미 기본 값이 있기 때문에 required는 의미가 없다.

defualtValue는 빈 문자의 경우에도 설정한 기본 값이 적용된다.  
`/request-param?username=`  

### 파라미터를 Map으로 조회하기-requestParamMap
파라미터를 Map, MultiValueMap 으로 조회할 수 있다.  

* @RequestParam Map
   - Map(key=value)
* @RequestParam MultiValueMap
   - MultiValueMap(key=[value1,value2,....] ex) (key=userIds, value=[id1,id2])
파라미터의 값이 1개가 확실하다면 Map 을 사용해도 되지만, 그렇지 않다면 MultiValueMap 을 사용하자.  

## HTTP 요청 파라미터 -@ModelAttributre
실제 개발을 하면 요청 파라미터를 받아서 필요한 객체를 만들고 그 객체에 값을 넣어주어야함, 보통 다음과 같은 코드를 작성함
> @RequestParam String username;  
> @RequestParam int age;  
> HelloData data = new HelloData();  
> data.setUsername(username);  
> data.setAge(age);  

스프링은 이 과정을 완전히 자동화 해주는 @ModelAttribute 기능을 제공함  
먼저 요청 파라미터를 바인딩 받은 객체를 만들어 줌

* 롬복 @Data는 @Getter, @Setter ,@ToString, @EqualsAndHashCode, @RequiredArgsConstructor를 자동으로 적용해준다.

### @ModelAttribute 적용 - modelAttributeV1

스프링 MVC는 @ModelAttribute가 있으면 다음을 실행함  
* HelloData 객체를 생성함
* 요청 파라미터의 이름으로 HelloData 객체의 프로퍼티를 찾는다. 그리고 해당 프로퍼티의 setter를 호출해서 파라미터의 값을 입력(바인딩) 한다. 
* 예) 파라미터 이름이 username이면 setUsername() 메서드를 찾아서 호출하면서 값을 입력한다.

### 프로퍼티
객체에 getUsername(), setUsername() 메서드가 있으면, 이 객체는 username이라는 프로퍼티를 가지고 있다.  
username 프로퍼티의 값을 변경하면 setUsername() 이 호출되고, 조회하면 getUsername()이 호출된다.  

> class HelloData {  
> getUsername();  
>  setUsername();  
> }
### @ModelAttribute 생략 - modelAttributeV2
@ModelAttribute는 생략할 수 있다.
그런데 @RequestParam도 생략할 수 있으니 혼란이 발생할 수있다.  

스프링이 해당 생략시 다음과 같은 규칙을 적용한다.
* String, int , Integer 같은 단순 타입= @RequestParam
* 나머지 = @ModelAttribute (argument resolver로 지정해둔 타입 외)  


## HTTP 요청 메세지-단순 텍스트
* HTTP message body에 데이터를 직접 담아서 요청
   - HTTP API에서 주로 사용, JSON,XML,TEXT
   - 데이터 형식은 주로 JSON 사용
   - POST,PUT,PATCH

요청 파라미터와 다르게, HTTP 메세지 바디를 통해 데이터가 직접 데이터가 넘어오는 경우는 @RequestParam,@ModelAttribute를 사용할 수 없다.(물론 HTML Form 형식으로 전달되는 경우는 요청 파라미터로 인정된다.)  
* 먼저 가장 단순한 텍스트 메세지를 HTTP 메세지 바디에 담아서 전송하고 읽을거임
* HTTP 메세지 바디의 데이터를 InputStream을 사용해서 직접 읽을 수 있다.

###  Input,Output 스트림,Reader-requestBodyStringV2

스프링 MVC는 다음 파라미터를 지원한다.  
* InputStream(Reader): HTTP 요청 메세지 바디의 내용을 직접 조회
* OutputStream(Writer): HTTP 응답 메세지의 바디에 직접 결과 출력

### HttpEntity-requestBodyStringV3
스프링 MVC는 다음 파라미터를 지원한다.  
* HttpEntity:HTTP header,body 정보를 편리하게 조회
   - 메세지 바디 정보를 직접 조회
   - 요청 파라미터를 조회하는 기능과 관계없음 @RequestParam X, @ModelAttribute X
* HttpEntity는 응답에도 사용 가능
   - 메세지 바디 정보 직접 반환
   - 헤더 정보 포함 가능 
   - view 조회 X
HttpEntity를 상속받은 다음 객체들도 같은 기능을 제공한다.
* RequestEntity
   - HttpMethod url 정보가 추가,요청에서 사용
* ResponseEntity
   - HTTP 상태 코드 설정 가능, 응답에서 사용
   - return new ResponseEntity<String>("Hello World", responseHeaders, HttpStatus.CREATED)

***

### @RequestBody-requestBodyStringV4
### @RequestBody
@RequestBody를 사용하면 HTTP 메세지 바디 정보를 편리하게 조회할 수 있다. 참고로 헤더 정보가 필요하다면 HttpEntity를 사용하거나 @RequestHeader를 사용하면 된다.  
이렇게 메세지 바디를 직접 조회하는 기능은 요청 파라미터를 조회하는 @RequestParam, @ModelAttribute와는 전혀 관계가 없다.

### 요청 파라미터vs HTTP 메세지 바디
* 요청 파라미터를 조회하는 기능: @RequestParam, @ModelAttribute
* HTTP 메세지 바디를 직접 조회하는 기능: @RequestBody

### @ResponseBody
@ResponseBody를 사용하면 응답 결과를 HTTP 메세지 바디에 직접 담아서 전달할 수 있다. 물론 이 경우에도 view를 사용하지 않는다.

## HTTP 요청 메세지 - JSON
HTTP API에서 주로 사용하는 JSON 데이터 형식을 조회해볼것임(기존 서블릿에서 사용했던 방식과 비슷하게 시작)  

### RequestBodyJsonController
* HttpServletRequest를 사용해서 직접 HTTP 메세지 바디에서 데이터를 읽어와서, 문자로 변환한다.
* 문자로된 JSON 데이터를 Jackson 라이브러링니 objectMapper를 사용해서 자바 객체로 변환

### requestBodyJsonV2-@RequestBody 문자 변환
* 이전에 학습 했던 @RequestBody를 사용해서 HTTP 메세지에서 데이터를 꺼내고 messageBody에 저장한다. 
* 문자로된 JSON 데이터인 messageBody를 objectMapper를 통해서 자바 객체로 변환한다.

문자로 변환하고 다시 json으로 변환하는 과정이 불편하다. @ModelAttribute처럼 한번에 객체로 변환할 수는 없을까?

### requestBodyJsonV3- @RequestBody 객체 변환

* @RequestBody 객체 파라미터
   - @RequestBody HelloData data
   -  @RequestBody에 직접 만든 객체를 지정할 수 있다.
HttpEntity,@RequestBody를 사용하면 HTTP 메세지 컨버터가 HTTP 메세지 바디의 내용을 우리가 원하는 문자나 객체 등으로 변환 해준다.  
HTTP 메세지 컨버터는 문자 뿐만 아니라 JSON도 객체로 변환해주는데, V2에서 했던 작업을 대신 처리해준다.  


* @RequestBody는 생략 불가능
스프링은 @ModelAttribute,@RequestParam 해당 생략시 다음과 같은 규칙을 적용한다.
* String, int, Integer 같은 단순 타입=@RequestParam
* 나머지= @ModelAttribute(argument resolver로 지정해둔 타입 외)
따라서 이 경우 HelloData에 @RequestBody를 생략하면 @ModelAttribute가 적용되어버린다.  
HelloData data-> @ModelAttribute HelloData data  
따라서 생략하면 HTTP 메세지 바디가 아니라 요청 파라미터를 처리하게 된다.  

### requestBodyJsonV4- HttpEntity
### requestBodyJsonV5
@ResponseBody  
응답의 경우에도 @ResponseBody를 사용하면 해당 객체를 HTTP 메세지 바디에 직접 넣어줄 수 있다.  
물론 이 경우에도 HttpEntity를 사용해도 된다.  
* @RequestBody 요청
  - JSON요청 -> HTTP 메세지 컨버터 -> 객체
* @ResponseBody 응답
  - 객체 -> HTTP 메세지 컨버터 -> JSON 응답

## HTTP 응답 - 정적 리소스, 뷰 템플릿
응답 데이터는 이미 앞에서 일부 다룬 내용들이지만, 응답 부분에 초첨을 맞추어서 정리  
스프링(서버)에서 응답 데이터를 만드는 방법은 크게 3가지
* 정적 리소스
   - 예) 웹 브라우저에 정적인 HTML,css,js을 제공할 때는, 정적 리소스를 사용한다.
* 뷰 템플릿 사용
   - 예) 웹 브라우저에 동적인 HTML을 제공할 때는 뷰 템플릿을 사용한다.
* HTTP 메세지 사용
   - HTTP API를 제공하는 경우에는 HTML이 아니라 데이터를 전달해야 하므로,HTTP 메세지 바디에 JSON 같은 형식으로 데이터를 실어 보낸다.

### 정적 리소스
스프링 부트는 클래스패스의 다음 디렉토리에 있는 정적 리소스를 제공한다.  
/static , /public , /resources , /META-INF/resources  
src/main/resources 는 리소스를 보관하는 곳이고, 또 클래스패스의 시작 경로이다.  
따라서 다음 디렉토리에 리소스를 넣어두면 스프링 부트가 정적 리소스로 서비스를 제공한다  
### 정적 리소스 경로
src/main/resources/static  
다음 경로에 파일이 들어있으면 
src/main/resources/static/basic/hello-form.html  
웹 브라우저에서 다음과 같이 실행하면 된다.    
http://localhost:8080/basic/hello-form.html  
정적 리소스는 해당 파일을 변경 없이 그대로 서비스하는 것  

### 뷰 템플릿
뷰 템플릿을 거쳐서 HTML이 생성되고, 뷰가 응답을 만들어서 전달한다.  
일반적으로 HTML을 동적으로 생성하는 용도로 사용하지만, 다른 것들도 가능하다.  
뷰 템플릿이 만들 수 있는 것이라면 뭐든지 가능하다.  
스프링 부트는 기본 뷰 템플릿 경로를 제공한다.  
뷰 템플릿 경로  
src/main/resources/templates  
뷰 템플릿 생성  
src/main/resources/templates/response/hello.html  

### String을 반환하는 경우 -View or HTTP 메세지
@ResponseBody 가 없으면 response/hello로 뷰 리졸버가 실행되어서 뷰를 찾고 ,렌더링함.  
@ResponseBody가 있으면 뷰 리졸버를 실행하지 않고,HTTP메세지 바디에 직접 response/hello라는 문자가 입력됨  

여기서 뷰의 논리 이름인 response/hello를 반환하면 다음 경로의 뷰 템플릿이 렌더링 되는것을 확인할 수있다.

### Void를 반환하는 경우
* @Controller를 사용하고, HttpServletResponse, OutputStream(Writer) 같은 HTTP 메세지 바디를 처리하는 파라미터가 없으면 요청 URL을 참고해서 논리 뷰 일므으로 사용
   - 요청 URL:/response/hello
   - 실행: templates/response/hello.html
* 참고로 이 방식은 명시성이 너무 떨어지고 이렇게 딱 맞는 경우도 많이 없어서, 권장하지 않음

### HTTP 메시지
@ResponseBody , HttpEntity 를 사용하면, 뷰 템플릿을 사용하는 것이 아니라, HTTP 메시지 바디에
직접 응답 데이터를 출력할 수 있다


## HTTP 응답 - HTTP API, 메세지 바디에 직접 입력
HTTP API를 제공하는 경우에는 HTML이 아니라 데이터를 전달해야 하므로,HTTP 메세지 바디에 JSON 같은 형식으로 데이터를 실어 보낸다.  
HTTP 요청에서 응답까지 대부분 다루었으므로 정리를 함

> 참고
> HTML이나 뷰 템플릿을 사용해도 HTTP 응답 메세지 바디에 HTML데이터가 담겨서 전달됨. 여기서 설명하는 내용은 정적 리소스나 뷰 템플릿을 거치지 않고, 직접 HTTP 응답 메세지를 전달하는 경우를 말함

### ResponseBodyController
* responseBodyV1

서블릿을 직접 다룰 때 처럼  
HttpServletResponse 객체를 통해서 HTTP 메세지 바디에 직접 ok응답 메세지를 전달함  
response.getWriter().writer("ok");
* responseBodyV2

ResponseEntity 엔티티는 HttpEntity를 상속 받았는데, HttpEntity는 HTTP 메세지의 헤더, 바디 정보를 가지고 있다.  
ResponseEntity는 여기에 더해서 HTTP 응답 코드를 설정할 수 있다.  
HttpStatus.CREATED로 변경하면 201응답이 나가는 것을 확인할 수 있다.
* responseBodyV3

@ResponseBody를 사용하면 view를 사용하지 않고, HTTP 메세지 컨버터를 통해서 HTTP 메세지를 직접 입력할 수 있다.  
ResponseEntity도 동일한 방식으로 동작한다.
* responseBodyJsonV1

ResponseEntity를 반환함. HTTP 메세지 컨버터를 통해서 JSON 형식으로 변환되어 반환된다.
* responseBodyJsonV2

ResponseEntity는 HTTP 응답 코드를 설정할 수 있는데, @ResponseBody를 사용하면 이런것을 설정하기 까다롭다.  
@ResponseStatus(HttpStatus.OK) 애노테이션을 사용하면 응답 코드도 설정할 수 있다.  
물론 애노테이션이기 때문에 응답 코드를 동적으로 변경할 수는 없다. 프로그램 조건에 따라서 동적으로변경하려면 ResponseEntity 를 사용하면 된다

* @RestController

@Controller 대신에 @RestController 애노테이션을 사용하면, 해당 컨트롤러에 모두 @ResponseBody가 적용되는 효과가 있다. 따라서 뷰 템플릿을 사용하는 것이 아니라, HTTP 메세지 바디에 직접 데이터를 입력한다. 이름 그대로 REST API(HTTP API)를 만들 때 사용하는 컨트롤러이다.  

참고로 @ResponseBody는 클래스 레벨에 두면 전체에 메서드에 적용되는데, @RestController 에노테이션 안에 @ResponseBody가 적용되어 있다.  


## HTTP 메세지 컨버터
뷰 템플릿으로 HTML을 생성해서 응답하는 것이 아니라, HTTP API 처럼 JSON 데이터를 HTTP 메세지 바디에서 직접 읽거나 쓰는 경우 HTTP 메세지 컨버터를 사용하면 편리하다.

![](https://ifh.cc/g/O45VJI.png)    
* @ResponseBody를 사용
   - HTTP의 BODY에 문자 내용을 직접 반환
   - viewResolver 대신에 HttpMessageConverter가 동작
   - 기본 문자 처리: StringHttpMessageConverter
   - 기본 객체 처리: MappingJackson2HttpMessageConverter
   - byte 처리 등등 기타 여러 HttpMessageConverter가 기본으로 등록되어 있음

### 스프링 MVC는 다음의 경우에 HTTP 메세지 컨버터를 적용함
* HTTP 요청: @RequestBody, HttpEntity(RequestEntity),
* HTTP 응답: @ResponseBody, HttpEntity(ResponseEntity),

### HTTP 메세지 컨버터 인터페이스
HTTP 메세지 컨버터는 HTTP요청,HTTP 응답 둘 다 사용된다.
* canRead(),canWrite(): 메세지 컨버터가 해당 클래스, 미디어타입을 지원하는지 체크
* read(), write(): 메세지 컨버터를 통해서 메시지를 읽고 쓰는 기능

### 스프링 부트 기본 메세지 컨버터
0= ByteArrayHttpMessageConverter  
1= StringHttpMessageConverter  
2= MappingJackson2HttpMessageConverter  

스프링 부트는 다양한 메세지 컨버터를 제공하는데, 대상 클래스 타입과 미디어 타입 둘을 체크해서 사용여부를 결정한다.  
만약 만족하지 않으면 다음 메세지 컨버터로 우선순위가 넘어간다.  

* ByteArrayHttpMessageConverter: byte[] 데이터를 처리한다.  
    - 클래스 타입: byte[], 미디어 타입: */*,
    - 요청 예) @RequestBody byte[] data
    - 응답 예) @ResponseBody return byte[] 쓰기 미디어타입 application/octet-stream
* StringHttpMessageConverter: String 문자로 데이터를 처리한다.
    - 클래스 타입: String,미디어 타입: */*
    - 요청 예) @RequestBody String data
    - 응답 예) @ResponseBody return "ok" 쓰기 미디어타입 text/plain
* MappingJackson2HttpMessageConverter: application/json
    - 클래스 타입: 객체 또는 HashMap, 미디어타입 application/json 관련
    - 요청 예) @RequestBody HelloData data
    - 응답 예) @ResponseBody return helloData 쓰기 미디어타입 application/json 관련

### HTTP 요청 데이터 읽기
* HTTP 요청이 오고, 컨트롤러에서 @RequestBody,HttpEntity 파라미터를 사용한다.
* 메시지 컨버터가 메시지를 읽을 수 있는지 확인하기 위해 canRead()를 호출한다.
   - 대상 클래스 타입을 지원하는가.
       - 예) @RequestBody의 대상 클래스( byte[], String, HelloData)
   - HTTP 요청의 Content-Type 미디어 타입을 지원하는가 
       - 예) text/plain, application/json, */*
* canRead() 조건을 만족하면 read()를 호출해서 객체 생성하고,반환한다.

### HTTP 응답 데이터 생성
* 컨트롤러에서 @ResponseBody, HttpEntity로 값이 반환된다.
* 메세지 컨버터가 메시지를 쓸 수 있는지 확인하기 위해 canWrite()를 호출한다.
   - 대상 클래스 타입을 지원하는가
        - 예) return 의 대상 클래스 (byte[],String,HelloData)
   - HTTP 요청의 Accept 미디어 타입을 지원하는가(더 정확히는 @RequestMapping의 produces)
        - 예) text/plain, application/json, */*
* canWrite() 조건을 만족하면 write()를 호출해서 HTTP 응답 메세지 바디에 데이터를 생성한다.

##요청 매핑 핸들러 어뎁터 구조
다음 그림에서는 HTTP 메시지 컨버터는 보이지않음  
![](https://ifh.cc/g/LQIqVY.png)  
모든 비밀은 애노테이션 기반 컨트롤러, @RequestMapping을 처리하는 핸들러 어댑터인 RequestMappingHandlerAdapter(요청 매핑 헨들러 어뎁터)에 있다.

### RequestMappingHandlerAdapter 동작방식
![](https://ifh.cc/g/NEIu4t.png)  

### ArgumentResolver
생각해보면, 애노테이션 기반의 컨트롤러는 매우 다양한 파라미터를 사용할 수 있었다.  
HttpServletRequest, Model은 물론이고, @RequestParam, @ModelAttribute같은 애노테이션 그리고 @RequestBody, HttpEntity 같은 HTTP 메시지를 처리하는 부분까지 매우 큰 유연함을 보여줌  
이렇게 파라미터를 유연하게 처리할 수 있는 이유가 ArgumentResolver 덕분이다.  
애노테이션 기반 컨트롤러를 처리하는 RequestMappingHandlerAdaptor는 바로 이 ArgumentResolver를 호출해서 컨트롤러(핸들러)가 필요로 하는 다양한 파라미터의 값(객체)을 생성한다.  
그리고 이렇게 파리미터의 값이 모두 준비되면 컨트롤러를 호출하면서 값을 넘겨준다.  

스프링은 30개가 넘는 ArgumentResolver를 기본으로 제공함

정확히는 HandlerMethodArgumentResolver인데 줄여서 ArgumentResolver라고 부른다.
### 동작방식
ArgumentResolver의 supportsParameter()를 호출해서 해당 파라미터를 지원하는지 체크하고 지원하면 resolveArgument()를 호출해서 실제 객체를 생성. 그리고 이렇게 생성된 객체가 컨트롤러 호출시 넘어가는 것이다.  

### ReturnValueHandler
HandlerMethodArgumentResolver인데 줄여서 ArgumentResolver라고 부른다.  
ArgumentResolver와 비슷함, 이것은 응답 값을 변환하고 처리함  

컨트롤러에서 String으로 뷰 이름을 반환해도, 동작하는 이유가 바로 ReturnValueHandler 덕분이다.
스프링은 10여개가 넘는 ReturnValueHandler 를 지원한다.  
예) ModelAndView , @ResponseBody , HttpEntity , String  

## HTTP 메시지 컨버터
### HTTP 메시지 컨버터 위치
![](https://ifh.cc/g/UJEgBK.png)  
HTTP 메시지 컨버터를 사용하는 @RequestBody도 컨틀러라가 필요로 하는 파라미터의 값에 사용된다.  
@ResponseBody의 경우 컨트롤러의 반환 값을 이용한다.

요청의 경우 @RequestBody 를 처리하는 ArgumentResolver 가 있고, HttpEntity 를 처리하는ArgumentResolver 가 있다.  
이 ArgumentResolver 들이 HTTP 메시지 컨버터를 사용해서 필요한객체를 생성하는 것이다.  


응답의 경우 @ResponseBody 와 HttpEntity 를 처리하는 ReturnValueHandler 가 있다.   
그리고여기에서 HTTP 메시지 컨버터를 호출해서 응답 결과를 만든다.  
스프링 MVC는 @RequestBody @ResponseBody 가 있으면  RequestResponseBodyMethodProcessor (ArgumentResolver)
HttpEntity 가 있으면 HttpEntityMethodProcessor (ArgumentResolver)를 사용한다.  

### 확장
스프링은 다음을 모두 인터페이스로 제공한다. 따라서 필요하면 언제든지 기능을 확장할 수 있다.  
* HandlerMethodArgumentResolver
* HandlerMethodReturnValueHandler
* HttpMessageConverter
스프링이 필요한 대부분의 기능을 제공하기 때문에 실제 기능을 확장할 일이 많지는 않다. 기능 확장은WebMvcConfigurer 를 상속 받아서 스프링 빈으로 등록하면 된다.  
실제 자주 사용하지는 않으니 실제 기능확장이 필요할 때 WebMvcConfigurer 를 검색해보자.


## 상품수정
### 상품 수정 폼 컨트롤러
#### BasicItemController에 추가
수정에 필요한 정보를 조회하고, 수정용 폼 뷰를 호출한다.
#### 상품 수정 폼 뷰
정적 HTML을 뷰 템플릿(templates)영역으로 복사하고 수정함
### 상품 수정 개발
상품 수정은 상품 등록과 전체 프로세스가 유사함
* GET : /items/{itemId}/edit : 상품 수정 폼
* POST : /items/{itemId}/edit : 상품 수정 처리

#### 리다이렉트
상품 수정은 마지막에 뷰 템플릿을 호출하는 대신에 상품 상세 화면으로 이동하도록 리다이렉트를 호출한다.
* 스프링은 redirect:/... 으로 편리하게 리다이렉트를 지원한다.
* redirect:/basic/items/{itemId}"
   - 컨트롤러에 매핑된 @PathBariable의 값은 redirect에도 사용 할 수 있다. 
   - redirect:/basic/items/{itemId}" -> {itemId}는 @PathVariable Long itemId값을 그대로 사용한다.

## PRG- Post/Redirect/Get
addItemV1~ addItemV4 에는 심각한 문제가 있음  
상품을 등록 완료하고 웹 브라우저의 새로고침 버튼을 클릭하면 같은상품이 아이디만 다르고 계속 중복 등록이 된다.  
#### 이유)POST 등록 후 새로고침
![](https://ifh.cc/g/7MiGvy.png)  
웹브라우저의 새로고침은 마지막에 서버에 전송한 데이터를 다시 전송함  
상품 등록 폼에서 데이터를 입력하고 저장하면 POST /add + 상품 데이터를 서버로 전송함  
이 상태에서 새로 고침을 또하면 마지막에 전송한 POST /add + 상품 데이터를 서버로 다시 전송함  
그래서 내용은 같고 ID만 다른 상품데이터가 계속 쌓이게 된다.

#### POST, Redirect GET
![](https://ifh.cc/g/xtkfbp.png)  
웹 브라우저의 새로 고침은 마지막에 전송한 데이터를 다시 전송함  
새로 고침 문제를 해결하려면 상품 저장 후에 뷰 템플릿으로 이동하는 것이 아니라, 상품 상세 화면으로 리다이렉트를 호출하면 된다.  
웹 브라우저는 리다이렉트의 영향으로 상품 저장 후에 실제 상품 상세 화면으로 다시 이동한다. 따라서 마지막에 호출한 내용이 상품 상세 화면인 GET /items/{id}가 되는것이다. 


## RedirectAttributes
RedirectAttributes를 사용하면 URL 인코딩도 해주고,pathVarible, 쿼리파라미터까지 처리해준다.  
* redirect:/basic/items/{itemId}
   - pathVariable 바인딩 : {itemId}
   - 나머지는 쿼리 파라미터로 처리 : ?status=true

#### 뷰 템플릿 메시지 추가
* th:if: 해당 조건이 참이면 실행
* ${param.status} : 타임리프에서 쿼리 파라미터를 편리하게 조회하는 기능
   - 원래는 컨트롤러에서 모델에 직접 담고 값을 꺼내야 한다. 그런데 쿼리 파라미터는 자주 사용해서 타임리프에서 직접 지원한다.

뷰 템플릿에 메시지를 추가하고 실행해보면 저장완료!라는 메시지가 나오는 것을 확인할 수 있다. 물론 상품 목록에서 상품 상세로 이동한 경우에는 해당 메시지가 출력되지않는다.