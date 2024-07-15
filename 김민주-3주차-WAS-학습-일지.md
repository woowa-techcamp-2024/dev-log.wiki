## ThreadLocal의 동작 원리

**ThreadLocal**

- 각 스레드마다 별도의 변수 값을 저장할 수 있도록 해주는 역할

ThreadLocal은 공부해보고 나니 책임 분리가 명확하게 되어있는 사례였음

### 내부 구조

각 스레드가 자신만의 `ThreadLocalMap`을 가지고 있는데, `ThreadLocalMap` 는 `ThreadLocal`을 key로 가진다.

<img width="1589" alt="image" src="https://github.com/user-attachments/assets/8553e2b4-c527-46ea-b3c7-8d6f5696739a">

ThreadLocal에는 inner class로 ThreadLocalMap이 정의돼있는데, 이걸 Thread가 필드로 가지고 있음

<img width="1585" alt="image" src="https://github.com/user-attachments/assets/a4ad4640-3be4-4c39-875a-a5ab90ffd7fc">

<img width="1569" alt="image" src="https://github.com/user-attachments/assets/561a2f9c-f22f-49ba-986a-855f823f5f13">

ThreadLocal클래스에서느 getMap을 할 때 Thread의 필드에 바인딩된 threadLocals라는 ThreadLocalMap을 가져오고, 

<img width="1581" alt="image" src="https://github.com/user-attachments/assets/3a528315-1df7-41e5-a6db-224ecda7f4e2">

ThreadLocal 내에서 Thread.currentThread()를 통해 ThreadLocalMap을 가져오고, 값을 반환한다.

### 구조가 조금 이상한 것 같은데, 왜 이렇게 설계된 것일까?

### **근데 그냥 Thread에서 getThreadLocal을 해도 되는게 아닌가? 왜 이런 구조냐**

ThreadLocalMap에 정보가 각 Thread 객체에 저장되는데,  Thread를 상속하더라도 package-private라 threadlocalMap에 접근할 수 없음

왜 이렇게 설계를 했는지 생각해보면

관리는 Thread에서 하게 하되, ThreadLocal 저장소 접근에 대한 책임은 ThreadLocal에 맡기게 하는 것이고 저장만 Thread에 의존하게 하는 방식임

책임 분리 원칙이 엄격하게 적용됐다고 보면 될듯

Thread가 관리하는 ThreadLocalMap에 대한 접근을 ThreadLocal이 하는 것

### 만약 그렇다면 이미 Thread에 바인딩 된 ThreadLocal의 Value를 왜 ThreadLocalMap 자료구조를 통해 key ‘this’를 이용하게 만들었는지

ThreadLocalMap이 아니라, 그냥 제네릭 타입 T를 감싸는 다른 Wrapper여도 괜찮은거아닌지?

**ThreadLocal 인스턴스로 key로 한다는 것이 포인트**

ThreadLocal을 여러 개 관리할 때, 

다양한 ThreadLocal<T>를 만들고, Thread의 ThreadLocalMap에 

만든 ThreadLocal 인스턴스를 key로 하게 만들어서 사용할 수 있음

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/527266c4-fc0e-441c-b5d4-4dfffee7ed57/03b466c7-eaf2-4db5-ba67-d1afd91f9d76/Untitled.png)

ThreadLocal 인스턴스인 this를 key로 반환함으로써 ThreadLocalMap은 한 스레드라도 여러 개의 ThreadLocal을 관리할 수 있게 됨

ThradLocal은 WeakReference를 사용하는데, 

<img width="1590" alt="image" src="https://github.com/user-attachments/assets/512e2d5e-9a28-4ec2-9573-4fcb529a2af6">
<img width="1567" alt="image" src="https://github.com/user-attachments/assets/f6f5a929-7bd5-460d-af56-e75bdba0755c">


객체가 **약한 참조** 상태에 있을 때, 해당 **객체가 가비지 컬렉터에 의해 회수될 수 있도록** 한다.

**약한 참조**는 객체의 생명 주기를 관리하기 위해 사용되며, 이는 객체의 메모리 누수를 방지하는 데 유용함

이건 공부 더 해봐야할 것 같다 왜 이렇게 하는지 모르겠네

### 약한 참조, 강한 참조를 보려면 GC까지 연결되는듯

---

# JVM

### 클래스 로딩

프로그램 실행 시

로딩 단계에서 클래스 파일을 읽어 JVM의 메모리의 **Runtime Data Area(Method area)**에 로드함

**메소드 영역은?**

- 클래스 멤버 변수의 이름,
- 데이터 타입,
- 접근 제어자 정보 같은 **field** 정보
- 메소드의 이름
- return타입
- 파라미터
- 접근 제어자 정보 같은 **method** 정보들
- **type**정보, **Constant Pool**, **static**변수, **final class**변수 등이 생성되는 영역.

그럼 리플렉션을 수행하면 메서드 영역을 참조하여 읽어오는건가?

그 Class<?> 이게 Method Area에 있음

이 Class<?> 이거는 javac로 컴파일 이후 바이트 코드에 있는 메타 데이터를 읽어서 메서드 영역에 올리는거

---

**클래스 로딩은?**

클래스를 사용할 때 **동적으로 로딩**함

- 그렇다면 디스크에서 읽어서 메모리에 올리는건가?

올릴 때의 단계

**linking 단계**

- verification이란 걸 함, ex) 바이트코드의 맨 앞에 있는 매직 넘버를 검사한다든지
- 이후 Preparation 단계에서 변수 초기화, 메모리 할당
- 이후 Resolution (구체화라고 생각하면 되려나?) 심볼릭 레퍼런스를 다이렉트 레퍼런스로 변환한다.
    - 심볼릭 레퍼런스는 **클래스 파일에 저장된 문자로 된 참조**
    - 다이렉트 레퍼런스는 **직접 메모리 주소를 참조하여 객체, 메서드, 필드 등에 접근할 수 있게**하는 것
    

**메서드 디스패치 테이블(V-Table)**

메서드 영역에 위치한 

---

static에서 참조랑 데이터 모두 어디 저장되나?

static 변수의 메서드 필드나, 필드 정보도 다 Method area에 저장되긴 함

데이터는??? 힙

---

# 의존성이란

Spring에서도 다양한 Tomcat, Netty, 등 서블릿 컨테이너를 주입받아서 사용함

WebServer가 Application을 아예 몰라야함

WebServer가 Application의 메서드를 호출하면 이건 의존 아닌가? (인터페이스 분리는 다른 얘기로 치자)

내부적으로 Spring과 톰캣도 톰캣 (서블릿 컨테이너)에 DispatcherServlet을 구현하여 사용하는 것이라고 볼 수 있음

Spring의 내부의 WebServer가 있어야한다고 생각했는데 이게 왜 아닐까?

그러니깐 내 요지는 이거야

WebServer의 API를 인터페이스로 빼두고, WebServer의 구현체 중 하나인 Tomcat을 Application에서 이용할 수 있어야하는게 정상적인 구조인 것 같은데

Spring의 DispatcherServlet이 Tomcat의 Servlet Container 내에 등록되어 있는 것 같아서

- 내 구상
    
    아래와 같이 WebServer의 interface를 열어둔다고 가정하고 TomcatWebServer 구현체를 만들고, 
    
    ```java
    package org.springframework.boot.web.embedded.tomcat;
    
    import org.apache.catalina.startup.Tomcat;
    import org.springframework.boot.web.server.WebServer;
    
    import java.io.IOException;
    
    public class TomcatWebServer implements WebServer {
    
        private final Tomcat tomcat;
    
        public TomcatWebServer(Tomcat tomcat) {
            this.tomcat = tomcat;
        }
    
        @Override
        public void start() throws IOException {
            try {
                this.tomcat.start();
            } catch (Exception ex) {
                throw new IOException("Failed to start Tomcat", ex);
            }
        }
    
        @Override
        public void stop() throws IOException {
            try {
                this.tomcat.stop();
            } catch (Exception ex) {
                throw new IOException("Failed to stop Tomcat", ex);
            }
        }
    
        @Override
        public int getPort() {
            return this.tomcat.getConnector().getLocalPort();
        }
    }
    
    ```
    
    만약 Application이 필요한 경우 다른 WebServer의 구현체를 가지도록 하는게 맞다는 생각이 드는데
    
    WebServer ws = new TomcatWebSever();
    
    Application application = new MyApplicaton(ws);
    
    이런 구조가 되어야한다고 생각하는데
    
    Spring의 경우에는 Servlet의 구현체인 DispatchServlet을 Tomcat 내부에 넣어주는 방식을 이용하는 것 같은데
    
    TomcatWebServer tws = new TomCatWebServer();
    
    Servlet servlet = new MyApplication();
    
    tws.registry(servlet);
    
    이런 구조가 되어야한다고 생각함
    

이걸 해결하려면 유일한 방법이 callback을 넣는 방식인데

이것도 결국 의존성 주입이 인터페이스를 통해 들어가는 방식임

그럼 결국 인터페이스를 통해 콜백을 넣는다는게 유일한 방법이라고 생각했을 때 이것의 비효율성을 해결하기 위해 Servlet 컨테이너가 됐으며, Servlet의구현체를 넣어주는 방식으로 구현한건가?

결론을 내보면 **외부에서 오는 요청을 처리하기 위해서는 어느 정도의 의존 구조가 필요함**

이걸 역전 시키려고 해도 callback이 필요한데, 이걸 쓰면 결국 인터페이스를 통해 의존성 주입이 필요해짐

만약 API가 1개이면 람다를 통해 깔끔하게도 되겠지만, 결국 처리하는 구현체가 외부 요청을 받는 클래스로 들어가야한다는 것

# Reflection

그럼 리플렉션에서 invoke를 할 때의 과정은?

일반 메서드 실행 과정이랑 뭐가 다를까

다이렉트 레퍼런스로 실행되는 것과 reflection에서 invoke로 실행되는 것 간의 차이 때문에 reflection이 느린 것

JVM은 메서드 디스패치 테이블을 통해 빠르게 메서드를 찾고 호출할 수 있음

메서드 디스패치 테이블(V-Table)