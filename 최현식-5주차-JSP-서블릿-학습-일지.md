# 🔥 이번주에 한 것!
톰캣 위에서 서블릿과 JSP 다뤄보기


<br/>

# 👾 상세
## WAR 파일이 실행되는 과정
1. WAR 파일을 톰캣 `webapps`디렉토리에 배치
    - 톰캣이 WAR 파일을 탐지하여 압축을 해제하고 애플리케이션 디렉토리가 생성됨 
2. 애플리케이션 초기화
    - 톰캣은 애플리케이션의 web.xml 파일을 읽어 구성 정보를 로드함 (서블릿, 필터, 리스너, 매핑 정보 등이 기록)
    - 톰캣이 ServletContext 객체를 생성하며, 해당 Context는 해당 애플리케이션의 모든 서블릿과 JSP가 공유함
    - ServletContextListener 인스턴스가 생성되고 contextInitialized 메서드가 호출됨
3. 서블릿 및 JSP 초기화
    - web.xml에 정의된 서블릿과 초기화 매개변수들이 로드됨
    - load-on-startup이 설정된 경우 로드와 함께 인스턴스가 생성됨
    - 일반적인 경우 최초로 호출되는 시점에 인스턴스가 생성되며 init 메서드가 호출됨 
4. 요청 처리
    - 클라이언트 요청은 톰캣을 거쳐 관련된 서블릿과 JSP로 전달됨
    - 서블릿의 service() 호출 -> 연관 메서드 호출 (doGet(), doPost() 등) 하여 작업을 처리
5. 애플리케이션 종료
    - 톰캣 종료 또는 애플리케이션이 종료될 때, 각 서블릿의 destroy() 메서드가 호출됨
    - JSP의 경우 jspDestroy() 메서드가 호출됨
    - 애플리케이션이 사용한 모든 리소스와 메모리를 해제하고, 컨텍스트를 종료함


<br/>


## 예외를 어떻게 처리할 것인가
- 에러가 발생하면 기본 에러 페이지로 모든 에러가 사용자에게 노출되는 문제가 있다.
- 해결을 위해 1차적으로 ExcpetionHandlingFilter에서 자바 예외를 처리한다.
- 2차적으로 톰캣 레벨에서 400, 404, 500 상태를 catch하여 error.jsp로 연결한다.

![image](https://github.com/user-attachments/assets/5f9881e3-7110-4bf3-884d-1673fc0bc71d)

![image](https://github.com/user-attachments/assets/0201ae42-b31d-4f5b-bd0d-c1e379d09078)

![image](https://github.com/user-attachments/assets/b45e0bed-b3dd-4277-8247-a2a8729ba89d)



<br/>

## Session 다루기
인증, 인가 정보를 활용하기 위해서 로그인 기능을 추가하고 관련 내용을 Session을 통해 관리할 필요가 생겼습니다.
톰캣에서 기본적으로 HttpSession을 제공하기 때문에 이를 활용하여 간단히 세션 정보를 관리할 수 있게 되었습니다.

톰캣 세션
1. 세션 생성
    - 클라이언트가 웹 애플리케이션에 처음 접속할 때, 톰캣은 새로운 HttpSession 객체를 생성
    - request.getSession(true) 메서드를 호출하며 이루어짐
    - 톰캣은 세션에 고유한 세션ID를 자동으로 부여하며 이는 클라이언트에게 JSESSIONID 형태의 쿠키로 전달 됨
2. 세션 저장
    - HttpSession.setAttribute("key", value) 메서드를 통해 데이터를 저장할 수 있음
    - HttpSession.getAttribute("key") 메서드를 통해 데이터를 불러올 수 있음
3. 세션 타임아웃
    - 세션은 일정시간 동안 클라이언트 요청이 없는 경우 만료됨
    - 기본 세션 타임아웃은 30분
    - web.xml 파일에서 <session-config><session-timeout> 을 통해 타임아웃 시간을 지정할 수 있음
4. 세션 임의 만료
    - 로그아웃 등을 통해 명시적으로 세션을 무효화하기 위해 HttpSession.invalidate()를 호출할 수 있음
    - 톰캣은 해당 세션에 저장된 모든 데이터를 삭제하고, 해당 JSESSIONID를 무효화 시킴
5. 세션 리스닝
    - 세션의 생성, 소멸, 속성 변경 등을 감지하기 위해 HttpSessionListener를 구현할 수 있음




인증 정보를 세션에 추가하는 예시
```java
    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String userId = request.getParameter("userId");
        String password = request.getParameter("password");

        try {
            userService.validateUser(userId, password);
            final User foundUser = userService.findByUserId(userId);

            HttpSession session = request.getSession();
            session.setAttribute("user", foundUser);
            logger.debug("세션을 통해 유저 정보를 저장합니다. {}: {}", session.getId(), foundUser.getUserId());
            SendPageUtil.redirect("", getServletContext(), response);
        } catch (IllegalArgumentException e) {
            throw new LoginFailedException("아이디 또는 비밀번호가 틀립니다. 다시 로그인 해주세요.", e.getCause());
        }
    }
```

인증/인가 확인 예시
```java
    private void authorizeUserAccess(final HttpServletRequest request, final String userId) {
        final HttpSession session = request.getSession(false);
        final User sessionUser = (User) session.getAttribute("user");
        if (sessionUser == null) {
            throw new LoginRequiredException("로그인이 필요한 작업입니다.");
        }

        // 다른 사용자의 정보를 수정하려는 경우 예외 발생
        if (!sessionUser.getUserId().equals(userId)) {
            throw new AuthorizationException("다른 사용자 정보에 접근할 수 없습니다.");
        }
    }
```

<br/>

### 들었던 생각들


- 서버에 시작주소가 변경되는 경우, 이를 어떻게 동적으로 대응할 것인지에 대한 고민이 있었습니다. ServletContext에서 ContextPath를 가져와 이에 대응 할 수 있지만 일반적인 HTML 파일에서는 이러한 ContextPath를 알 수 있는 방법이 없습니다. 이럴 때는 모든 HTML을 JSP로 변경해야하는걸까요? 😇
- 위와 동일하게 글꼴을 불러오는 구문이 bootstrap.min css에 존재했습니다. 마찬가지로 서버에 리소스 자원에 Path를 통해 접근하고 있었습니다. css에서도 ContextPath를 알 수가 없어 우선은 공통으로 사용하는 JSP HEADER 부분에서 해당 구문을 수행하도록 변경했습니다. 이게 최선일까요 😱
- Servlet 또는 WebServer 단위의 테스트를 진행해야 할까요? 저희가 Tomcat을 사용하는 시점에서 관심사는 비즈니스 로직으로 넘어온 것 같습니다. 이러한 상황에서 까다로운 Servlet 테스트를 진행하는것이 맞을지 고민이 됩니다... (다들 하시려는 것 같은데 저는 잘.. ^^)

- 하나의 서블릿 doMethod 내에서 if를 통한 분기로 요청을 처리하며 많은 책임을 가지고 있습니다. 이를 어떻게 깔끔하게 나눌 수 있을지 고민해봐야 할 것 같습니다.
- JSTL에서 record를 활용하지 못합니다. 정확히는 어떤 클래스던 getter를 참고해 값을 가져오기 때문에 record에도 getter를 추가해줘야합니다. 따라서 record 타입을 활용하기에는 어려움이 있을 것 같습니다.
- ContextPath 경로는 실행시점(Tomcat에서)에 결정되는데 어떻게 대응 할 수 있을지 고민이 있었습니다. ServletContext를 통해 해당 Path를 확인할 수 있으므로 이를 참고하도록 수정하였습니다.

- 기존 자바내에서 동작하던 InMemoryDao를 살려둘지에 대한 고민이 있었습니다. 테스트를 위해 H2를 추가한 시점에서 이를 활용할 곳이 없어졌다는 판단이 들었고, 관리 포인트를 늘릴 필요는 없을 것 같아 제거하였습니다.
- 현재 데이터베이스 간의 연관관계 없이 저장한 그대로 단순히 값을 출력하고 있습니다. 다음 단계인 로그인까지 진행하고 나서 관련 작업을 진행할 것 같습니다 ㅎㅎ

-  커스텀 에러 페이지를 생성했지만, 기본 에러 페이지가 나오는 문제가 있었습니다. servlet의 sendError 메세지를 직접 확인하는 방법이 모호하여, 직접 attribute를 설정해 에러 메세지를 전달하여 해결한다.

<br/>

# 🎉 마무리
WAS 만들기 미션을 끝내고, 기성 기술인 톰캣과 서블릿을 사용한다고 하였을 때 앞으로의 미션들이 생각보다 빨리 끝날 것이라고 예상했습니다. 하지만 예상외로 이번주 미션을 진행해보면서 많은 시간이 소요되었습니다. 아무래도 마감시간이 정해져있다보니 '코드야 어찌되었던 동작 가능하게!'라는 마인드로 작업을 했는데, 관련된 지식이 전문한 상태에서 작업을 하다보니 오히려 시간이 더뎌지게 된 것 같습니다. 차라리 가장 기초가 되는 컨셉은 한번 확인하고 작업을 했더라면 더 빠르고 깔끔하게 작업할 수 있었겠다는 생각이 듭니다..! 다음주에는 이런 점들에 유의하며 이번주에 놓친 부분들을 채우고 더 배워가는 일주일이 되었으면 좋겠습니다. 😊


