## * JSP/서블릿이란
자바를 사용해서 웹개발을 할 때의 API 

자바 프로그램에 + 서블릿을 얹으면 => 자바 웹 프로그램
하지만 서블릿만으로는 HTML 코드 출력 문제로 문서출력을 간결하게 만들어주는 JSP 도구가 필요
JSP를 사용하다가 스파게티 코드문제로 코드를 나누어서 정리를 잘하게하는 JSP MVC방식
-> 최종 Spring MVC

### - 왜 웹 서버 응용프로그램의 명칭을 Servlet이라고 할까?
모든 기능을 사용하지 않기에 필요한 요청만 실행시키기 위해서(효율성)
만약 GET: list/reg/edit/del이면, 해당 관련 코드가 읽혀지므로 
Server Application Let 서버 어플리케이션이 조각났다는 뜻


## * 웹 서버 프로그램이란?
과거에는 컴퓨터 내부 db의 프로그램만 있었지만 
현대는 DB가 네트워크 원격으로도 가능하게 만들어진 서버 프로그램


### - 클라이언트 프로그램 (사용자의 요청이 이루어지는 프로그램)
GET Request
<-> (HTTP 웹) 
Response
서버 프로그램(요청을 받아 요청받은 데이터를 전송해주는 제공자의 프로그램)


### - 불편함 
클라이언트와 서버 모두 동기화가 이루어져야하는데
클라이언트가 여러 곳이면 설치 배포의 부담이 커져
웹을 이용하게 된 것이다. (소켓/RPC 등등)


### - WAS (WEB APPLICATION SERVER)
사용자가 요구한 내용이 동적인 문서(ex) http://www.saddsa/member/list)이면 
코드를 실행시키는 것이 필요한데 이때 실행해서 결과를 돌려주는 것
-> Server App
즉, 웹 프로그램의 실행환경은 Web Server + WAS이다.




## * 서블릿 구축 환경(톰캣)
1. [https://tomcat.apache.org/]에서 다운 후
2. bin 폴더에서 startup이름의 window.bat파일 실행후 
3. localhost:8080사이트가 들어가지면 정상설치된 것 
   (tomcat폴더 -> webapps->ROOT 폴더의 index.jsp가 실행된 것이다.)


tomcat은 WAS + 웹 서버(웹 문서를 제공하는 서비스)

​
### - 간단한 테스트 문서 만들고 서비스해보기

1. 내용이 있는 메모장을 tomcat폴더 -> webapps->ROOT 폴더에 넣기
  (메모장 저장할때 인코딩 방식을 ANSI방식으로 저장해야함 글씨 깨짐)
2. http://localhost:8080/메모장이름.txt


즉, 웹서버는 예약되어있는 특정폴더가 있고
그 특정폴더 안에 문서를 저장하고 그것을 다른 원격의 컴퓨터 브라우저에서 주소+리소스로 전달된다.



## * Context 사이트 추가하기 (컨텍스트 매핑(디렉토리) server.xml)
형태 : http:/ IP(or hostname):Port/context/리소스들 

​
사이트를 만들다보면 규모가 넓어지고 파일 수 가 많아지는데

ex) localhost:80/admin/index

                     /dealer/...

                     /community/..

​

즉, 각 부문마다 디렉토리나 서비스는 별개 사이트지만 서비스 문맥은 유지하면서 같은 사이트의 경로로서

물리적으로는 다른 것이지만 경로를 타고 연계하는 것이다.

​

​

### - 각 폴더를 다른 곳에 두고 하위경로로 연계하고싶으면?
tomcat폴더 -> conf 폴더 -> server.xml에서 연결 설정

편집누르면 메모장에서

 <Host name = "locahost" appBase=" ..> 아래에

     이걸 추가 ->   <Context path="하위경로명" docBase="하위경로를 두고싶은 폴더의 실제 경로" privileged="true"/>

  </Host>

하지만 이 방법은 안쓰는게 좋고 각 어플리케이션마다 META-INFO에서 작성한다.
