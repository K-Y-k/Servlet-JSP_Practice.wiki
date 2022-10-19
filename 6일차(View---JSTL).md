## * View 페이지 은닉

MVC model2는 자바 클래스인 컨트롤러에서 실행되어 html을 가져오기에 

.jsp인 사용자가 직접 요청으로 오면 안되기에 View인 페이지를 은닉할 필요가 있다.

즉, View는 사용자 요청이 올수 없는 곳에 두어야한다. --> WEB-INF 디렉토리에 View페이지들을 넣기

​

​

​

## * View에서 흐름 제어를 위한 자바 코드 블록 제거하기 

### - 태그 설정을 위한 JSTL 라이브러리 다운 및 적용

1. https://mvnrepository.com/artifact/javax.servlet/jstl/1.2

2. jar파일 다운

3. WEB-INF의 lib 폴더에 넣기

4. jsp 코드에 <%@ taglib prefix = "c" uri ="http://java.sun.com/jsp/jstl/core" %> 넣기​

                                                             위 "c"가 접두사로 설정한 것이다.

​

​

### - 자바의 반복문을 이용한 제어구조 -> 태그를 이용한 제어구조로 변환

ex) 자바 반복문 제어구조

 <% List<Notice> list = (List<Notice>)request.getAttribute("list");

      for(Notice n : list) {

         pageContext.setAttribute("n", n);

 %> 

     <tr>

        <td>${n.id}</td>

        <td class="title indent text-align-left"><a href="detail?id=${n.id}">${n.title}</a></td>

        <td>${n.writerId}</td>

        <td>${n.regdate}</td>

        <td>${n.hit}</td>

    </tr>

<%} %>

​

-> 태그를 이용한 제어구조 변환 시의 ex)

<c:forEach var="n" items="${list}">  <!-- html태그인지 이해하기 위해 태그앞에 설정했던 접두사 사용 -->

                                                                 <!-- el이 값을 하나씩 꺼낸 것을 pageContext인 지역변수 n에 

                                                                          저장했기에 사용가능해진 것-->

    <tr>

        <td>${n.id}</td>

        <td class="title indent text-align-left"><a href="detail?id=${n.id}">${n.title}</a></td>

        <td>${n.writerId}</td>

        <td>${n.regdate}</td>

        <td>${n.hit}</td>

    </tr>

</c:forEach>

​

​

​

## * JSTL (JSP Standard Tag Library) 

view에 사용하는 제어를 태그로 사용한 것이다.

### - 5개의 범주 태그 라이브러리 

1. JSTL Core(태그 라이브러리가 필요한 가장 기본적인 제어 행위) 

    <%@ taglib prefix = "c" uri ="[http://java.sun.com/jsp/jstl/core" %>](http://java.sun.com/jsp/jstl/core%22%C2%A0%25%3E)

    <c:remove> <c:choose> <c:otherwise><c:forEach>

    <c:url> <c:set> <c:if> <c:when> <c:forTokens>

2.Formating(값 출력시 포멧팅이 필요할 때) 

3.Functions (저장소 데이터 사용 시 대소문자 변환 등의 문자 조작이 필요할 때의 함수 묶어논 것)

4.SQL (4~5는 사용 안함)

5.XML

​

​

### - forEach 속성 사용하기

varStatus 속성: forEach문이 반복할 때 관리되는 상태 값을 사용할 수 있게 하는 속성

ex)

<%@ taglib prefix = "c" uri ="[http://java.sun.com/jsp/jstl/core" %>](http://java.sun.com/jsp/jstl/core%22%C2%A0%25%3E)

<c:forEach var="n" items="${list}" begin="1" end="3" varStatus="st"> 

${st.current} : 객체 반환

${st.index}    : 현재 반복된 index 값 출력

${st.count}   : 반복된 횟수 출력

${st.first}       : 현재 반복되는게 첫 번째면 true 아니면 false반환

${st.last}        : 현재 반복되는게 마지막 번째면 true 아니면 false반환

${st.begin}    : 범위 설정 첫 인덱스 값

${st.end}       :  범위 설정 끝 인덱스 값

${st.step}      : 증가량

​

​

### - JSTL로 Page 번호 만들기(set/forEach 속성 활용)

ex)

<!-- 임시변수를 만들 때의 태그 -->

<c:set var="page" value="${(param.p==null)?1:param.p}"/> <!-- null일 경우 1 아니면

                                                                                                                       param.p를 전달 -->

<c:set var="startnum" value="${page-(page-1)%5 }"/> 

​

<ul class="-list- center">

    <c:forEach var="i" begin="0" end="4">

        <li><a class="-text- orange bold" href="?p=${startnum+i}&t=&q=" >${startnum+i}</a></li>

    </c:forEach>

</ul>

​

​

### - JSTL로 이전/다음 page 링크 만들기(if문 활용)

ex)

<div>

    <!-- 이전 페이지가 있을 시 -->

    <c:if test="${startNum > 1}">

        <a href="?p=${startNum-1}&t=&q=" class="btn btn-next">이전</a> 

    </c:if>

​

    <!-- 이전 페이지가 없을 시 -->

    <c:if test="${startNum <= 1}">

        <span class="btn btn-prev" onclick="alert('이전 페이지가 없습니다.');">이전</span>

    </c:if>

</div>

​

<div>

    <!-- 다음 페이지가 있을 시 -->

    <c:if test="${startNum+5 < lastNum}">

        <a href="?p=${startNum+5}&t=&q=" class="btn btn-next">다음</a> 

    </c:if>

​

    <!-- 다음 페이지가 없을 시 -->

    <c:if test="${startNum+5 >= lastNum}">

        <span class="btn btn-next" onclick="alert('다음 페이지가 없습니다.');">다음</span>

    </c:if>

</div>

​

​

### - JSTL: forTokens로 첨부파일 목록 출력하기

파일업로드할 때 서버로 전송하기에 첨부파일 목록을 View에 담아야한다.

첨부파일은 test.txt, hello.hwp 같이 ,로 나누기에 

forTokens의 사용으로 ,기준으로 나누어진 각 단위를 token이라고 한다.

​

ex)

<th>첨부파일</th>

<td colspan="3">

    <c:forTokens var="fileName" items="${n.files}" delims=",">

        <a href="">${fileName}</a>

        <c:if test="${!st.last}"> <!-- 마지막 토큰이 아니면 /로 구분짓기 -->

             /

        </c:if>

    </c:forTokens>

</td>

​

​

### - JSTL: format 태그로 날짜 형식 변경하기

데이터 베이스에서 날짜는 큰 정수로 저장된다. 

그렇기에 JSP에서 원하는 방식으로 변환해주는 것이다.

​

선언하기 <%@ taglib prefix="format" uri="http://java.sun.com/jsp/jstl/fmt" %>​

적용해보기 ex) <format:formatDate pattern="yy-MM-dd" value="${n.regdate}" </format:formatDate>

​

​

### - JSTL: format 태그로 숫자 형식 변경하기

숫자가 커지면 단위를 구분해야 가독성이 좋아진다.

type  pattern 등의 옵션(ex) %, 소수점 제한)을 적절히 사용할 수 있다.

ex) <format:formatNumber  pattern = "##,####원" value="${n.hit}"></format:formatNumber>

​

​

### - JSTL: functions 태그로 EL에서 함수 이용하기

문서 내 문자를 조작하고 싶을 때 사용

이 태그는 태그형태로 사용되지 않고 el 표기 안쪽에서 함수 호출하는 패키지 형태

ex) 데이터 파일은 대소문자를 구분하는데 출력된 것만 대문자로 하고 싶을 때

<a href="${fileName}" style="${stlye }">${fn:toUpperCase(fileName)}</a>

​

​

​

## * 자세한 페이지 구현 법

### - 링크로 적용하기 (?id= 형식으로 적용)

ex)

<td class="title indent text-align-left"><a href="detail.jsp?id=<%=rs.getInt("ID")%>"><%= rs.getString("TITLE") %></a></td>