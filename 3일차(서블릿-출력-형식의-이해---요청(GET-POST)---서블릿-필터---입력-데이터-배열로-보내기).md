## * Servlet 출력 형식의 이해 - 사용자에게 어떻게 출력할 것인가

### - Content 타입 설정

웹 문서는 println이여도 내려쓰기가 발생하면 안된다. 

(웹에서는 <br>이 그 역할을 하기에)

​

브라우저에 따라 다르게 인식한다.

ex) 엣지, 크롬은 println인식 ->text로 해석 / explore는 <br>인식 -> html로 해석

​

즉, 브라우저에 컨텐츠 형식을 알려주지 않은 경우 자의적인 해석이 이루어짐

컨텐츠 형식 설정법 ex) resp.setContentType("text/html; charset=UTF-8"); 

                                           // 브라우저에게 Content 형식(html로)이랑 UTF-8형식으로 해석 설정​

​

​

### - 한글 정상 출력하기

한글이 깨지는 이유는 유럽에서 사용하는 웹서버 기본단위인 ISO-8859-1이기 때문

즉, 한글인 2바이트로 구성되는데 ISO-8859-1은 1바이트 단위로 보내기에 안맞음

​

해결법 = 인코딩 방식 지정

response.setCharaterEncoding("UTF-8");                    // 보내는 것을 UTF-8형식으로 보냄 

resp.setContentType("text/html; charset=UTF-8"); // 브라우저에게 Content 형식(html로)이랑 

                                                                                                             UTF-8형식으로 해석 설정

​

​

## * 요청

### - GET 요청(사용자 요청의 기본)과 QueryString

무엇을 달라고 하는 요청에는 옵션이 있을 수 있다.

​

// 사용자에게 값을 받아와서 능동적으로 지정한 반복 GET과 QueryString 활용

int cnt = Integer.parseInt(req.getParameter("cnt"));

for(int i=0; i<cnt; i++) {

     out.println((i+1)+": 안녕! <br/>");

}

추가적인 옵션 질의 ex) http://localhost/hello?cnt=3   // 3번만 반복하도록

여기서 cnt=3이 쿼리 스트링

​

​

### - 사용자가 전달하지 않았을 때(쿼리가 없을 때)의 기본 값 사용하기

ex) http://localhost/hello?cnt=3   -> "3" 전달

        http://localhost/hello?cnt=     -> ""전달

        http://localhost/hello?              -> null

        http://localhost/hello                 -> null

즉, null이 아닌지와 빈문자열이 아닌 경우를 설정한다.

​

ex)

String cnt_ = req.getParameter("cnt");   // 확인을 위해 임시변수에 저장 

int cnt = Integer.parseInt(cnt_);                // 기본값 선언

​

if(cnt_ !=null && !cnt_.equals("")) {       // null또는 빈문자열이 아닌 경우 

                                                                                    (null은 String이 아니기에 null먼저 확인해야되서 순서 지켜야함)

    cnt = Integer.parseInt(cnt_);  // 쿼리 정상 진행

}

-> 이렇게 설정하면 <a href="hello?cnt=3">반복</a> 같이 값을 지정해 활용할 수 있다.

​

​

### - 사용자 입력을 통한 GET 요청의 필수요소 폼태그(액션태그) / text타입 name속성 submit타입

<form action="hello"> // 폼태그 안에서 액션명 지정하여 http://../hello와 연계됨

    <div>

        <input type="text" name="cnt" />       // name 속성이 쿼리의 변수명

        <input type="submit" value="출력" />

    </div> 

</form>

​

PS) html 생성시 기본 인코딩 설정법

window->preferences->web-> 각 파일들 encoding을 ISO 10646/Unicode(UTF-8)로 선택

​

​

### - POST 요청 (입력할 내용이 많은 경우) 

요청과 제출인 2단계로 나누어 처리할 때의 2가지 요청

1. 폼에 등록(GET 요청) 후 

2. 전달(POST 요청)

즉, html과 서블릿 코드 2가지가 필요하다.  (form 액션태그명과 @WebServlet명 동일해야함)

​

이는 url에 폼에 적은 내용까지 추가되는데 

보완문제점이 있을 수 있고, 많아지면 url의 길이 제한에 걸린다.

-> 폼 액션 태그에서 method="post" 옵션추가하면 위 내용들이 문서요청 바디에 따로 저장되고 url은 깨끗해짐

​

한글 입력후 전달되는 것을 서버에서 받지 못하는 문제 = 멀티 바이트 문자 전송문제)

톰캣 서버에서 2바이트문자를 1바이트로 읽어내기 때문이다.

-> request.setCharacterEncoding("UTF-8");  // 위치는 실행 앞부분에 넣기

​

​

​

## * 서블릿 필터

​

                 requset   |

웹 서버 <-> WAS    ->      |(filter)   ->Servlet Container(Servlet들 보관소)

                  <-       |          <-

                response

만약 한글 인코딩 과정이 모든 서블릿에 있는데 WAS에 설정은 부담스럽기에

중간에 가로채기해서 실행되는 '필터'라는 소프트웨어를 활용(인증, 접근권한 등의 수문장 역할도 가능)

​

### - 필터 생성

새로운 패키지(web.filter)에 class 생성할 때 인터페이스 add로 javax serlvet 추가하고 생성

필터는 설정만하면 어떤 요청이 와도 실행됨

처음 톰캣 실행 시 무조건 한번 출력으로 처음에는 2번 실행됨

​

​

### - 필터 설정

1번째 방법 : web.xml에 추가

ex)

    <filter>

           <filter-name>characterEncodingFilter</filter-name>

           <filter-class>com.kyk_servlet.web.filter.CharacterEncodingFilter</filter-class>​

    </filter>

​

   <filter-mapping>

          <filter-name>characterEncodingFilter</filter-name>

          <url-pattern>/*</url-pattern>

   </filter-mapping>

​

2번째 방법 : Annotation

@WebFilter("/*")   (/*은 모든 것들을 필터할 때 사용)

​

​

### - 필터 클래스의 chain 역할

실행하기 전과 후의 동작을 나눌 수 있다.

ex)

System.out.println("chain 실행 전에 해야할 설정들"); ​

chain.doFilter(req, resp); // 흐름을 넘겨 다음 필터 또는 서블릿 실행

System.out.println("chain 실행 후에 해야할 것들");​

(주의점 request, response, chain이름 동일하게)

​

​

​

## * 입력 데이터 배열로 보내기

<input type= "text" name ="" />에서 name으로 선언한 변수명으로 보내지는데

이것이 여러개라면 name의 변수를 동일하게 할 시 배열로 저장됨

-> 즉 반복문으로 배열로 꺼낼 수 있다.

​

예시)

String[] num_ = req.getParameterValues("num");

for(int i=0; i< num_.length; i++) {

    int num = Integer.parseInt(num_[i]);

    result+=num;

}