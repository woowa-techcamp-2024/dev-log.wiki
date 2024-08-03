<h2>수업 - bulk insert</h2>
<ul>
<li>csv, spring batch, ..</li>
<li>B트리의 높이가 3~4이기 때문에 인덱스의 10~15% 이상의 Row를 갖게 되면 풀스캔이 빠르다.</li>
<li>커버링 쿼리 → 인덱스만 가지고 연산을 완료할 수 있음</li>
<li>데이터베이스 생성시 이름으로 폴더가 생김</li>
<li>테이블 생성시 폴더 안에 파일이 생김</li>
<li>인덱스 만들면 파일안에 B+ Tree 자료구조가 생김 → 디스크에 생성됨</li>
<li>세컨더리 인덱스 읽고 프라이머리 인덱스로 감 → 필요한 내용만 읽음,세컨더리 페이지 3~4, 프라이머리 인덱스 페이지 3~4, 데이터 페이지 1 → 7~9페이지 정도 읽음</li>
</ul>
<h2>Servlet</h2>
<h3>Servlet Life Cycle</h3>
<ul>
<li>클라이언트가 Servlet 요청 시 Servlet은 객체를 생성하고 초기화 작업을 거친 후, 요청을 처리하는 생명 주기를 갖고 있음</li>
<li>서블릿 인스턴스가 존재하지 않는 경우 웹 컨테이너</li>
</ul>
<ol>
<li>요청이 오면, Servlet 클래스가 로딩되어 요청에 대한 <strong>Servlet 객체가 생성됨</strong></li>
<li>서버는 init() <strong>메소드를</strong> 호출해서 <strong>Servlet을 초기화</strong> 함</li>
<li>service() 메소드를 호출해서 Servlet이 <strong>브라우저의 요청을 처리</strong>하도록 함</li>
<li>service() 메소드는 특정 <strong>HTTP 요청(GET, POST 등)을 처리</strong>하는 메서드 (doGet(), doPost() 등)를 호출함.</li>
<li>서버는 destroy() 메소드를 호출하여 <strong>Servlet을 제거함.</strong>
<ol>
<li>여기서 Servlet은 서버가 종료 될 때 제거됨</li>
</ol>
</li>
</ol>
<ul>
<li>Servlet 객체를 생성하고 초기화하는 작업은 비용이 많이 들기 때문에 또 올 요청에 대비하여 이미 생성된 Servlet객체는 메모리에 남겨둠.</li>
<li>톰캣 종료나 reload 되기 전에 모든 Servlet을 제거함</li>
<li>웹 컨테이너는 서비스에서 서블릿을 제거해야 하는지 결정할 수 있음(예: 컨테이너가 메모리 리소스를 회수하려고 하거나 종료되는 경우).</li>
<li>초기화 프로세스를 완료할 수 없는 경우 서블릿은 UnavailableException을 발생시킵니다.</li>
</ul>
<h3>라이프 사이클 표</h3>

Object | Event | Listener Interface and Event Class
-- | -- | --
Web context | Initialization and destruction |  
초기화 및 제거 | javax.servlet.ServletContextListener and ServletContextEvent |  
Web context | Attribute added, removed, or replaced |  
속성이 추가, 제거 또는 교체 | javax.servlet.ServletContextAttributeListener and ServletContextAttributeEvent |  
Session | Creation, invalidation, activation, passivation, and timeout |  
생성, 무효화, 활성화, 비활성화 및 시간 초과 | javax.servlet.http.HttpSessionListener, javax.servlet.http.HttpSessionActivationListener, and HttpSessionEven |  
Session | Attribute added, removed, or replaced |  
속성이 추가, 제거 또는 교체 | javax.servlet.http.HttpSessionAttributeListener and HttpSessionBindingEvent |  
Request | A servlet request has started being processed by web components |  
웹 구성 요소에서 서블릿 요청 처리가 시작 | javax.servlet.ServletRequestListener and ServletRequestEvent |  
Request | Attribute added, removed, or replaced |  
속성이 추가, 제거 또는 교체 | javax.servlet.ServletRequestAttributeListener and ServletRequestAttributeEvent |  


<h3>JSP 객체 라이프 사이클(스코프)</h3>
<ul>
<li>
<p>Request</p>
<ul>
<li>클라이언트가 HTTP 요청시마다 생성되고 결과를 응답할 때 사라집니다.</li>
<li>즉 세 번의 요청이 있으면 세 개의 request 객체가 생성됩니다.</li>
<li>최종 결과를 응답(출력) 할때까지는 소멸되지 않기 때문에 JSP에서 forward 또는 include 하는 페이지에서도 scope가 공유됩니다.</li>
</ul>

![image](https://github.com/user-attachments/assets/b4d76bc6-a994-420f-bf2f-f0ed7495d82f)

![image](https://github.com/user-attachments/assets/5ab7e4de-3134-4b3e-b897-5eac28710632)

</li>
<li>
<p>PageContext</p>
<ul>
<li>JSP 페이지를 요청했을때 JSP 페이지를 처리하는 범위동안 생성됩니다.</li>
<li>오로지 하나의 JSP 페이지에서만 범위를 갖기 때문에 request 객체보다 범위가 작습니다.</li>
</ul>

![image](https://github.com/user-attachments/assets/5e217a75-99bd-483b-8d5b-e94991e043ad)

</li>
<li>
<p>Application</p>
<ul>
<li>웹 어플리케이션 범위를 가지며, 웹 어플리케이션이 시작될 때 생성되었다가 웹 어플리케이션이 종료될 때 소멸됩니다. 따라서 모든 JSP 페이지에서 같이 공유할 수 있는 범위입니다.</li>
</ul>

![image](https://github.com/user-attachments/assets/d72b7650-3a5f-46bb-8ed0-09ea06f4d66c)

</li>
<li>
<p>Session</p>
<ul>
<li>브라우저 단위로 생성됩니다.</li>
<li>즉 하나의 컴퓨터에서 Internet Explorer와 Chrome을 각각 두 개 띄워 웹서버에 접근했다면 세션은 두 개 생성되며, 브라우저가 종료될때까지 해당 웹 어플리케이션에 대한 세션은 소멸되지 않습니다.</li>
</ul>

![image](https://github.com/user-attachments/assets/83863a52-4385-42b5-9c80-1b7fa6b22583)

</li>
</ul>
<h3>애플리케이션 설정 값 관리</h3>
<ul>
<li>web.xml에 환경 변수를 등록하고 ServletContext에서 꺼내어 쓰면 굳이 컴파일, 빌드 배포를 반복하지 않고 바뀐 web.xml만 올리면 등록이 된다.</li>
</ul>
<h3>출처</h3>
<ul>
<li><a href="https://dololak.tistory.com/475">https://dololak.tistory.com/475</a></li>
<li><a href="https://docs.oracle.com/javaee/6/tutorial/doc/bnafi.html">https://docs.oracle.com/javaee/6/tutorial/doc/bnafi.html</a></li>
</ul>
<h2>네트워킹 데이 - 개인적으로 느낀 점</h2>
<ul>
<li>프로젝트 의사결정의 기록을 남겨보자</li>
<li>지속가능한 성장에 대해서 고민해보자 → 여기서 미래에 성장에 대해 고민해보자.</li>
<li>고민거리들을 남겨보자</li>
</ul>
<!-- notionvc: 3759b8fb-c72c-45b8-b892-d3529483bd93 -->