## * JSP를 이용한 자바 웹 프로그래밍

지금까지 자바 웹 프로그래밍을 하기 위해 서블릿이라는 플랫폼을 사용하였고

여기에 JSP 소프트웨어를 더하여 서블릿을 좀 더 쉽게 만들 수 있다.

​

### - JSP가 필요한 이유

ex) HTML 출력이 많인 결과 페이지

결과를 돌려주는 웹 문서가 복잡한 html형태로 보내주는데

즉, java 클래스에 write() 메서드로 일일히 작성해야하는 불편함이 있다.

일일히 작성 ex) PrintWriter out = resp.getWriter();

                      out.write("<!DOCTYPE html>");

                      out.write("<html>");  ..... 

​

​

### - 위를 극복한 JSP(Jasper)

.jsp형태로 저장하면 사용자가 해당 jsp가 요구할 때 출력할 수 있는 형태로 바꾸어준다.

​

서블릿 코드에서는 url을 따로 했기에 저장되는 파일명과 열의명이 달랐지만 

jsp는 그 자체가 url 이름이 된다. ex) add.jsp ->add_jsp.java

jsp파일명이 url로 매핑되기 때문에 소문자로 작성한다.

​

서블릿의 변경이 있을 때는 서버를 재시작 해야 갱신되는데 jsp의 내부 변경은 서버 재시작 없이 바로 적용된다.

​

JSP는 많은 출력에 용이하지만 복잡해지는 단점(스파게티 코드)이 있어

최근에는 주로 출력을 위한 부분에만 포커스를 둔 템플릿 페이지로 사용한다.

​

​

### - JSP를 이용한 코드 블록 작성법 (JSP를 통한 서블릿 만들기)

<% // 출력하는 것이 아닌 서블릿 안에 자바 코드를 삽입 하고 싶을 때 사용

   ex) int x = 3;

        int y =4;

%>

​

ex) jsp에 y의 값은 : <% =y %> 작성 시

-> jsp.java 파일에서의 변화

// 멤버 함수, 멤버 변수

public final class calculator_jsp extends org.apache.jasper.runtime.HttpJspBase

    implements org.apache.jasper.runtime.JspSourceDependent,

                 org.apache.jasper.runtime.JspSourceImports

{

​

    // 지역 변수 알고리즘 -> 출력하는 코드가 들어 가는 곳

    public void _jspService(final javax.servlet.http.HttpServletRequest request, final javax.servlet.http.HttpServletResponse response)

          throws java.io.IOException, javax.servlet.ServletException

    {

                out.write("y의 값은 : ";

                out.print(y);

     }

}

​

ex) jsp에 메서드를 작성하고 싶을 때

<% !

      public int sum(int a, int b)

      { 

         return a + b;

      }

%>

-> jsp.java 파일에서의 변화

​

// 멤버 함수, 멤버 변수

public final class calculator_jsp extends org.apache.jasper.runtime.HttpJspBase

    implements org.apache.jasper.runtime.JspSourceDependent,

                 org.apache.jasper.runtime.JspSourceImports

{

     public int sum(int a, int b)  // 메서드는 메서드 안에 못 쓰기에 여기로 들어가게 한다.

      { 

         return a + b;

      }

​

    // 지역 변수 알고리즘 -> 출력하는 코드가 들어 가는 곳

    public void _jspService(final javax.servlet.http.HttpServletRequest request, final javax.servlet.http.HttpServletResponse response)

          throws java.io.IOException, javax.servlet.ServletException

    {

​

     }

}

​

​

### - JSP 코드 블록의 종류

- <%=     %> : 출력을 위한 코드 블록

ex) <%=x+y %>  == <% out.print(x+y); %>

​

- <%!     %> : 맴버 변수 정의를 위한 코드 블록

​

- <%@  %> : 페이지 지시자 블록

<%@ page language="java" contentType="text/html; charsert=UTF-8"

         pageEncoding="UTF-8"

 %>

어떠한 형태의 인코딩 방식 및 컨텐트 타입을 지정하는 것

​

​

### - JSP의 JDBC 드라이버 연결

원래 JDBC 프로젝트의 build path에서 데이터베이스의jdbc.jar파일을 설정했는데

​

웹 개발은 컴파일한 결과물이 톰캣에 배포하여 실행하기에 build path가 달라진다.

그래서 WEB-INF의 하위 폴더인 lib에 데이터베이스의jdbc.jar파일(ex) ojdbc8.jar)을 넣어야한다.

(즉, 특수한 드라이버는 lib폴더에 넣어야한다.)

​

​

​

## *  JSP 내장 객체란?

JSP가 미리 만들어 놓은 내장 객체 변수

ex) <%

                  int page = 1; 을하면 page가 이미 선언되었다고 한다.

         %>

​

### - JSP가 미리 만들어 놓은 내장 객체들

 public void _jspService(final javax.servlet.http.HttpServletRequest request, final javax.servlet.http.HttpServletResponse response)

      throws java.io.IOException, javax.servlet.ServletException 

{

    final javax.servlet.jsp.PageContext pageContext;  // page 내에서 데이터를 저장할 수 있는 곳 

    javax.servlet.http.HttpSession session = null;

    final javax.servlet.ServletContext application;      // application은 ServletContext로 즉 전역적으로 사용​​

    final javax.servlet.ServletConfig config;

    javax.servlet.jsp.JspWriter out = null;                // 출력 도구

    final java.lang.Object page = this;                       // 페이지 객체 참조

    javax.servlet.jsp.JspWriter _jspx_out = null;

    javax.servlet.jsp.PageContext _jspx_page_context = null;

​

1.request 2.response 

3.pageContext 4.session 5.application 

6.config 7.out 8.page

​

-> JSP는 jspService 함수를 만들면서 page라는 변수가 만들어져 있기 때문에 충돌한다.

​




​

​

## * JSP MVC model

ex) 복잡해지는 스파게티 코드 블록

    <% 

            if (num % 2 == 0) %> 

                 짝수입니다.

    <%

            else

     %>

                 홀수입니다.

     <%  %>

이렇게 스파게티 코드처럼 코드가 복잡해져서 코드를 간편하게 만들기 위해 MVC model1이 등장

​

ex) 위를 개선한 MVC model -> 출력할 데이틀 변수화

    <% /*----- 입력 코드   ----  입력과 제어를 담당 : Controller [자바 코드]*/  

            if (num % 2 == 0) 

                 model = "짝수"

  

            else 

                 model = "홀수"

     %>

​

     /*----- 출력 코드   ----  출력 담당 : View [HTML 코드]*/

          ....

          <%=model%>입니다.     /* 출력 데이터 : Model */

​

즉, 출력할 데이터를 미리 만들고 넣는 방식이면 코드블록을 한 곳으로 모여서 깔끔하게 작성이 가능해진다.

​

MVC model1 : 코드를 Model를 이용해서 View와 Controller로 나누어 만들도록 생각하자

                              -> 컨트롤러와 뷰가 물리적으로 분리되지 않은 방식

​

MVC model2 : 컨트롤러와 뷰가 물리적으로 분리된 방식

                             -> 뷰만 사용자 요청이 있을 때 서블릿이 만들어져 분량이 줄어들고 미리 컴파일해서 배치하기에 

                                   속도가 개선되고 분리되어 유지보수 가능 

                            + Dispatcher : 컨트롤러에서 View를 연결하기 위해 Dispatcher를 통해 

                                                         forwarding(현재 작업한 내용을 이어가서 공유)을 사용

                                                         즉, 컨트롤러와 뷰페이지를 연결해주는 포워딩을 도와준다.

                                                         모든 컨트롤러에 대한 Dispatcher는 비효율적이므로 

                                                         컨트롤러의 기능만 담는 일반 클래스를 만들고 

                                                         Dispatcher가 사용자 요청에 적절한 컨트롤러를 찾아 수행하는 방식

                           여기서는 jsp가 껍데기이므로 java 클래스에서 실행한다.

                          (java 클래스에서 실행되기에 html을 불러오려면 클래스 내부에 redirect / forward 방식 사용)

​

​

​

## * EL(Expression Language) 표기 언어

저장 객체에서 값을 추출해서 출력하는 표현식으로 JSP를 MVC 방식을 만들 때 주로 사용된다.

​

View에서 <% request.getAttribute("result")%> 코드 블록을 사용해서 꺼내오는데 

이를 ${result}로 간단하게 작성할 수 있게 된다.

​

배열에서 꺼냈을 때의 예시)

- Controller

String[] name = {"yk", "dra"};

req.setAttribute("name", name);

- View 

<% ((List)request.getAttribute("list")).get(0) %> 

-> ${list[0]}  <!--훨씬 편해졌다.-->

​

Map 형태에서 꺼냈을 때의 예시)

- Controller

Map notice = new HashMap("title", "제목");

req.setAttribute("n", notice);

- View

<% ((Map)request.getAttribute("n")).get("title") %>

-> ${n.title}  

​

​

### - EL의 데이터 저장소 

page < request < session < application

​

${ }는 위 저장소를 모두 순회하여 가져오는데

위 각 저장소들을 똑같은 명칭으로 만들면? -> 위 저장소 범위 순서대로 순회하기에 page꺼를 가져옴

​

모든 것을 순회하기 싫으면? Scope한정사 활용

ex) ${sessionScope.result}

​

View에서 데이터 얻는 다른 내장 객체들

ex) ${param.result}   ​// 파라미터 값을 저장하고 있는 저장소

     ${header.result}  // 헤더 정보를 저장하고 있는 저장소

     ${header.["result"]}  // 변수 규칙이 안맞는 /같은 것들은

     ${cookie.result} 

     ${pageContext.request.result}  // 객체를 얻거나 메서드를 호출 할수 있는 것

​

​

### - page와 pageContext()

JSP는 결국 Jasper가 만드는 서블릿 클래스이고 사용자가 JSP 페이지를 요청하면 그 서블릿 클래스가 객체가 된다.  

그 객체를 JSP 페이지의 코드블록에서 참조할 수 있도록 제공하는 변수가 page 이고요.  

pageContext는 page에서 사용할 수 있는 도구들을 모아 놓은 도구상자이다.

그래서 pageContext를 통해서 request, response 등의 도구(서블릿 객체들)를 얻을 수 있다. 

더불어서 pageContext 객체는 페이지 단위의 데이터를 저장할 수 있는 저장객체이기도 한다. 

그래서 application/session/request 처럼 값을 담을 수 있는 저장능력을 가지고 있다.

​

즉, 저장객체는 

- 서버측             : pageContext/request/session/application

- 클라이언트측 : cookie

page 불러온 서블릿 클래스 내에서 사용되는 상태 저장 변수

​

​

## - EL 연산자

[] .

()

not ! empty                     //  empty는 null이거나 빈문자''인 변수 == null || 변수 == '' 와 같다.

* / div % mod

+ -

< > <= >= lt gt le ge        // lt는 <  le는 <=    gt는 >  ge >= 와 같다.  

                                                 html에서는 <가 태그로 사용되어 내부에 쓰는 것에 엄격하기에

== != eq ne                    // ==는 eq   !=는 ne와 같다.

&& and

|| or

? :