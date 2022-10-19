## * 상태 유지의 필요성

요청을 처리하는 서블릿은 메모리에 올라가면 

다음 요청을 기다리는 일정 타임아웃 시간이 지나면 메모리에서 사라지고  service 처리는 다중 스레드로 처리된다.

즉, 웹 서버 프로그램은 조각으로 나뉘어져 있어 

전역변수의 개념이 필요한데 조각난 어플리케이션 사이에서 값을 유지해야할 경우에 상태 유지가 필요하다.

​

### - 상태 유지를 위한 5가지 방법

application / session / cookie / hidden input / querystring

​

### 1. Application 객체

> * Application 저장소 = 서블릿 컨텍스트(Context)

서블릿 Context는 데이터 문맥을 이어갈 수 있는 저장소로 자원을 공유할 수 있다.

​

- 사용법

1-1) 객체 생성

ServletContext application = req.getServletContext(); // 값을 저장하기 위한 Application 객체 생성

1-2) 저장소에 데이터 담기

application.setAttribute("value", v);                                      // 키와 값을 저장소에 담는 것

application.setAttribute("operator", operate_); 

1-3) 저장소에 데이터 가져오기

int x = (Integer)application.getAttribute("value");          // Application 저장소에서 값을 꺼내오는 것 

String operate = (String)application.getAttribute("operator"); 

​

​

### 2. Session 객체

- Application 객체와의 차이점

Application은 전역으로 사용

Session은 현재 접속한 사용자 개별적으로 공간이 다르므로 각 Session 범주 내에 사용

ex) 엣지 브라우저에서 담은 데이터가 크로 브라우저로 들어가서는 그 담은 데이터가 없음 (개별적 Session)

        동일 브라우저에서 창이 달라도 동일한 이유는 브라우저는 여러 프로세스로 동작하는 것이 아니라

        하나의 프로세스에 프로세스의 흐름을 나눠 갖는 하위 스레드로 창을 띄운 것이기에 같은 Session으로 인식

​

- 사용법

2-1) 객체 생성

HttpSession session = req.getSession();             // Session 객체 생성

2-2) 저장소에 데이터 담기

session.setAttribute("value", v);                             // 키와 값을 저장소에 담는 것

session.setAttribute("operator", operate_);

2-3) 저장소에 데이터 가져오기

int x = (Integer)session.getAttribute("value"); // Session 저장소에서 값을 꺼내오는 것

String operate = (String)session.getAttribute("operator");

​

- 웹 서버가 현재 사용자(Session)을 구분하는 방식

사용자의 ID인 SID(Session ID)를 가지고 있어야 그 사용자의 공간에 넣을 수 있다.

​

첫 번째 요청 때는 SID가 없고 서버(WAS)가 그 후 SID를 부여해주고 그 SID에 해당하는 공간이 생성된다.

두 번째 요청 때는 그 SID에 해당하는 공간에 넣는다.

즉, 서버에서 SID를 부여하고 그 SID를 브라우저가 가지고 있는다.(그렇기에 같은 브라우저는 동일했던 것)

브라우저를 닫으면 사라진다.

​

- 세션 메소드

void setAttribute(String name, Object value)

지정된 이름으로 객체를 설정

​

Object getAttribute(String name)

지정한 이름의 객체를 반환

​

void invalidate()

세션에서 사용되는 객체들을 바로 해제

​

void setMaxInativelnterval(int interval)

세션 타임아웃을 정수(초)로 설정

​

boolean isNew()

세션이 새로 생성되었는지를 확인

​

Long getCreationTime()

세션이 시작된 시간을 반환, 1970년 1월 1일을 시작으로 하는 밀리초

​

long getLastAccessedTime()

마지막 요청 시간 1970년 1월 1일을 시작으로 하는 밀리초

​

-> 즉 세션은 시간을 중요시한다. 

     세션 타임 내에 요청을 하면 설정한 세션 타임이 +되고 

     세션 타임이 지나고 요청하면 새로운 유저로 인식

​

​

### 3. Cookie 객체

SID 브라우저를 가져가지만 클라이언트가 가져갈 수 있는 저장소가 있다. (<- Cookie)

​

- 사용법

3-1) 쿠키 저장하기

Cookie cookie = new Cookie("c", String.valueOf(result));  // 쿠키 객체 생성

resp.addCookie(cookie);

3-2) 쿠키 읽기

Cookie[] cookies = req.getCookies();                                       // 쿠키는 여러 개 올 수 있기에 배열로​

String _c = "";

if (cookies != null)                                                                            // 해당 키 값을 찾기

    for (Cookie cookie : cookies)

        if("c".equals(cookie.getName()))

            _c = cookie.getValue();

​

- 단점

무조건 반복문으로 찾아야 하는 비효율성 O(n) x x

​

- 쿠키 옵션

1. path 옵션

서블릿 마다 쿠키가 다르기에 쿠키는 모든 페이지마다 동일하지 않는다.

-> setPath를 사용하면  쿠키(response header)에 지정한 path 경로도 같이 전송된다.

     해당 경로로 접근하지 않으면 쿠키가 따라오지 않는다.

     해당 경로로 접근한 경우에 저장한 쿠키값(request header)이 달려 오는 것을 확인할 수 있다.

     이는 불필요한 데이터 전송 방지, 변수이름 중복 방지의 효과가 있다.

ex) valueCookie.setPath("/"); // 설정한 path의 valueCookie를 가져오라는 뜻, 

                                                                  만약 /notice/이면 notice를 포함하는 하위 경로 요청시 적용

​

2. maxAge 옵션

쿠키에 maxAge를 설정하지 않으면 브라우저의 생존주기와 같다.

쿠키의 장점은 기간(maxAge)을 설정하면 그 기간 내까지 계속 유지하는 특징을 갖는다.

​

- 쿠키 삭제하기

1. 쿠기 MaxAge 옵션에서 0으로 설정(단 항상 소멸되는 방식은 그러니 해당 상황에 따른 조건문 지정)

2. 원하는 변수를 빈공백으로 설정

ex) if(operator != null && operator.equals("C")) {    // C라면 쿠키 삭제​

               exp = "";

     }

     if(operator != null && operator.equals("C")) {   

                expCookie.setMaxAge(0);

     }

​

​

### - 각 상태 저장을 위한 값의 저장소 특징

1. Application

사용 범위 : 전역 범위에서 사용하는 저장 공간

생명 주기 : WAS가 시작해서 종료할 때까지

저장 위치 : WAS 서버의 메모리

​

2. Session

사용 범위 : 세션 범위에서 사용하는 저장 공간

생명 주기 : 세션이 시작해서 종료할 때까지

저장 위치 : WAS 서버의 메모리

​

3. Cookie

사용 범위 : 웹 브라우저별 지정한 path 범주(특정 url) 공간

생명 주기 : 브라우저에 전달한 시간 ~ 만료시간 까지

저장 위치 : 웹 브라우저의 메모리 또는 파일

​

사용 용도 예시)

데이터가 세션 타임아웃을 넘어서는 기간을 유지해야 할때  -> Cookie 사용

notice 관련 데이터를 사용할 때                                               -> Cookie 사용  특정 url이기 때문

​

​

### - 저장소 정리

서버측)

하나의 서블릿 페이지에 대한 저장소는 pageContext

하나의 Web application에 대한 저장소는 Application(ServletContext(전역 변수))

forward 관계에서 사용되는 저장소는 Request

특정 Session에 대한 저장소는 Session

​

클라이언트측)

Client에 저장하는 저장소는 Cookie

​

​

​

## * 서버에서 페이지 전환해주기(Redirect)

요청이 오고 서버에서 아무 것도 돌려주지 않으면 백지 상태인데

서버에서 해당 페이지의 경로로 우회해서 돌려주는 것

즉, 자주 사용되므로 중요하다!

ex) resp.sendRedirect("calc2.html"); // 해당 페이지 경로를 우회해서 전송해줌​

​

​

​

## * 동적인 페이지(서버 페이지)의 필요성

html은 정적인 페이지라서 버튼을 눌러도 페이지에 동적으로 반영이 힘들기 때문에 

요청이 들어오면 서버에서 동적인 문서를 만들어서 그것을 사용자에게 보내야 한다.

​

즉, 사용자가 입력한 내용을 서버에서 페이지를 만들 때 넣어야 한다.

(다른 출력할 문서 페이지에 쿠키를 읽어서 출력해야함)

​

​

​

## * 동적인 페이지 서블릿으로 직접 만들어보는 법 

   (JSP가 있어서 비효율이지만 한번만 해보기)

서비스함수에 동적인 페이지 코드를 넣는다. (doGet(...) / doPost(...))

​

### - 일일히 넣는 법

동적인 페이지를 만들기 위해서는 html 문서의 복사한 서블릿(java) 파일을 만들어야 한다. 

(html 문서 내용을 전부 out.write로 감싸고 계산할 식은 out.printf을 이용한다)

요청이 들어오면 서버에서 서블릿 파일이 만들어져서 사용자에게 보내준다.

예시) PrintWriter out = resp.getWriter();

           out.write("html 내용들 모두 넣음")

​

출력부분을 예시로 out.printf("<td class=\"output\" colspan=\"4\">%d</td>", 3+4); 

이렇게하면 동적인 페이지 출력이 가능해진다.

​

​

​

## * GET/POST 요청에 특화된 서비스 함수

따로 설정하지 않은 서비스 함수(protected void service)는 GET/POST 구분 없이 진행했었다.

​

### - 첫 번째 방법 : 조건문으로 설정

ex) if(req.getMethod().equals("GET"))  // 단 html에서의 선언은 소문자로도 되지만 

                                                                                       java 클래스에서는 무조건 대문자로 해야 인식된다!

​

### - 두 번째 방법 : super.service의 본래 메소드인 doGet/doPost 활용

1) 서비스 함수에 super.service(req, resp); 넣기

2) 서비스 함수 바깥에 새로 오버라이딩한 doGet/doPost 넣기

ex)

@Override

protected void doGet(HttpServletRequest req, HttpServletResponse resp) {

         System.out.println("doGET 메소드가 호출 되었습니다.");​

}

(service 함수를 오버라이딩 했었는데 service 함수 선언 없이 

  doGet/doPost 메서드를 선언한다. 그러면 1번 super.service(req, resp); 안 넣어도 되고 이게 제일 나음)

​

즉, 구분해서 요청할 필요가 있으면 doGet/doPost를 사용하고 

      구분하지 않고 둘을 하나로 처리하고 싶을 때는 그냥 service 를 사용

​

ex) GET요청과 POST요청이 각각 있는 페이지를 쿠키를 통일 시키기 위해 하나로 합치려면 이를 사용

       (그러면 자기 페이지라서 form action태그는 선언 할 필요가 없어짐)

       (같은 페이지에서 두 개의 메서드가 작동하여 url이 바뀌지 않는다.)