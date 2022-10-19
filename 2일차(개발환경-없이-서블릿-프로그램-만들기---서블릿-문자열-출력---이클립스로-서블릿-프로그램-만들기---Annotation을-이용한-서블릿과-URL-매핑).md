## * Servlet 프로그램 만들기

Servlet 클래스는 WAS를 통해 로드된다.

​

### - 서블릿 코드 작성과 실행

ex) 

import javax.servlet.*;

import javax.servlet.http.*;

import java.io.*;

​

public class Test extends HttpServlet // Servlet과 관련된 추상 클래스로

{

    public void service(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException {

           // service는 구현하기 위해 약속된 함수 -> main 함수급

            System.out.println("hello Servlet");​

    }

}

​

​

### - 이클립스 없이 메모장/jdk/톰캣만으로 서블릿 실행법(requset 활용)

1. 클래스 컴파일 하기

1-1) 메모장에 ANSI로 저장 이름은 클래스명.java로 저장 

1-2) cmd에서 

           -> cd 해당 경로 

           -> javac -cp "tomcat폴더의 lib의 폴더 경로\servlet-api.jar" 텍스트명.java

ex) javac -cp "C:\Users\kyk49\OneDrive\바탕 화면\apache-tomcat-9.0.67\lib\servlet-api.jar" Test.java

1-3) 아무 이상없으면 정상된 것 dir 입력시 class가 추가되어 있을 것이다.

  

2. 클래스 호출(Servlet 객체 생성과 실행)법

2-1) 생성된 클래스 파일을 약속되어 있는 예약된 폴더(WEB-INF - classes에 두기)

(PS) 그러면 WEB-INFO/class/Test의 경로일까?

   -> 아니다 저 폴더는 서버에서만 확인하는 private 공간으로 클라이언트는 접근 불가능하다

         그래서 WEB-INFO 안에 설정 및 프로그램 코드를 넣는 것이다.

         대신 약속된 serlvet mapping을 설정하여 다른 이름으로 설정해 클래스를 접근한다.)

2-2) tomcat 폴더 -> webapps -> ROOT -> WEB-INF -> classes에 넣는다.

2-3) servlet(class) mapping 설정하기 WEB-INF-> web.xml에서 편집 

            version="4.0"

            metadata-complete="true">

   

            <servlet>                        // 여기부터

                <servlet-name>na</servlet-name>   // 실행하는 서블릿 명 설정

                <servlet-class>Test</servlet-class>  // 실행 클래스 지정 만약 패키지명도 있으면 같이써야함 

                                                                                             ex) com.kyk Test​

            </servlet>

​

            <servlet-mapping>

                <servlet-name>na</servlet-name>  // url 패턴에 hello가오면 na 서블릿을 실행하라는 뜻

                <url-pattern>/hello</url-pattern>     //사용자에게 제공할 url 맵핑할 이름

            </servlet-mapping>  // 여기까지 작성​

​

           <display-name>Welcome to Tomcat</display-name>

           <description>

​

3. tomcat 폴더 -> bin -> startup.bat으로 톰캣 실행

​

4. localhost:8080/매핑한이름 입력하면 tomcat 서버자 콘솔에 클래스 실행되어 전송된다.

    즉, 출력이 서버->클라이언트(response도구)

                       클라이언트->서버(requset도구)    2가지로 나뉘어진다.

​

​

​

## * Servlet 문자열 출력(서버 -> 사용자에게 문자 보내는 법)

웹이 담당하는 것 (UI(사용자 입/출력))

콘솔 - 웹 - 윈도우

​

### - response를 이용한 출력 방법

ex) 

import javax.servlet.*;

import javax.servlet.http.*;

import java.io.*;

​

public class Test extends HttpServlet // Servlet과 관련된 추상 클래스로

{

    public void service(HttpServletRequest request, HttpServletResponse response) throws IOException, ServletException {

         // service는 구현하기 위해 약속된 함수 -> main 함수급

        // response 도구를 활용한 것  

        OutputStream os = response.getOutputStream(); // 파일 또는 콘솔 입출력의 기본 Stream

        PrintStream out = new PrintStream(os, true); // 문자열 출력 편하게 쓰는 객체로 Stream은 

                                                 출력 버퍼가 기본 8kbyte가 쌓여야 보내는데 true면 상관없이 프린트 단위로 보낸다는 뜻

        (위 2줄을 간단하게 사용(문자열+다국어 사용시) -> PrintWriter out = response.getWriter();)

        out.println("Hello Servlet!!");

    }

}

하지만 수정하면 컴파일/클래스 배포/클래스 classes폴더에 옮기기/톰캣서버실행/브라우저띄어 주소입력 까지의 

절차 다시해야하기에 쉽게 수정하기위해 통합개발환경 이클립스 활용한다.

​

​

​

## * 웹 개발을 위한 이클립스 IDE

### - 프로젝트 관리 + 코드 편집 도구

코드 수정 -> 컴파일 -> 배포 -> 톰캣 서버 재시작 -> 브라우저 요청

이클립스를 통해 이 작업들을 Ctrl + F11로 한번에 가능해진다.

​

​

### - 프로젝트 생성

NEW -> Dynamic Web Project -> target부분 new runtime 톰캣9 지정 -> tomcat 폴더 경로 지정 후 next

->next-> generate web.xml deployment descriptor 체크 finish

​

만약 web이나 tomcat 관련 없을시 

help -> install new software -> http:download org -> web관련 설치

​

생성된 프로젝트의 홈 디렉토리는 WebContent이다. 

(버전 업데이트로 Java Resources의 src ->src/main/java, WebContent->webapps 로 기본 설정이 변경 됨)

(프로젝트 이름에 우클릭 해야 하며 source folder는 src/main/java이다.)

​

이제는 ctrl + f11(run) 하나로 모든 톰캣 연결 실행 과정 한번에 가능해짐

(실행파일을 톰캣으로 옮겨지고 톰캣실행 후 브라우저로 띄워짐)

​

​

​

## * 이클립스를 이용한 서블릿 프로그래밍

### - 브라우저 설정법

window->web browser에서 지목가능 내 브라우저로 실행하고싶으면 01 default system web browser

​

​

### - 기본은 경로명에 컨텍스트가 프로젝트명인데 다른이름으로 변경법

프로젝트명에 우클릭 -> properties -> web project settings에서 /로 변경

-> 이클립스트 server탭에서 tomcat stop -> server탭의 프로젝트명 삭제 

​

​

### - 서블릿 문서 만들기

1. Java Resources의 src/main/java 우클릭해서 클래스 패키지 생성 (New>Servlet으로도 가능)

2. 문서작성 예시)

package com.kyk_servlet.web;​

​

import java.io.IOException;

import java.io.PrintWriter;

import javax.servlet.ServletException;

import javax.servlet.http.HttpServlet;

import javax.servlet.http.HttpServletRequest;

import javax.servlet.http.HttpServletResponse;

​

public class Test extends HttpServlet {

​

    @Override

protected void service(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {

            PrintWriter out = resp.getWriter();

           out.println("hello");

         }

}

​

3. web.xml에서 설정하기

<servlet>                    // 여기부터

     <servlet-name>kyk</servlet-name> // 실행하는 서블릿 명 설정

     <servlet-class>com.kyk_servlet.web.Test</servlet-class>  // 실행 클래스 지정 만약 패키지명도 있으면

                                                                                                                                같이써야함 ex) com.kyk Test

</servlet>

​

<servlet-mapping>

    <servlet-name>kyk</servlet-name> // url 패턴에 hello가오면 na 서블릿을 실행하라는 뜻

    <url-pattern>/hello</url-pattern>     //사용자에게 제공할 url 맵핑할 이름

</servlet-mapping>  // 여기까지 작성

​

4. 실행해보면 잘 전송됨

​

​

​

## * Annotation을 이용한 서블릿과 URL 매핑

Annotation은 클래스나 메소드 등에 붙여주는 주석으로

원래 서블릿을 이용하려면 web.xml에서 일일히 매핑정보를 설정을 해야했는데

어노테이션만 작성하면 바로 매핑됨 -> 서블릿 3.0이상부터 가능해진 것이다. 

​

ex) 클래스 위에 @WebServlet("/hello")

(단, web.xml에 metadata-complete="false"로 설정해야함)