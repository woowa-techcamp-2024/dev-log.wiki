## Web Server
웹 서버 코드를 작성하면서 크게 세 가지를 고려했습니다. 첫째, 테스트할 수 있는지 여부, 둘째, 각 요청마다 스레드를 어떻게 관리할 것인지, 셋째, 서버 소켓에 대한 예외를 누가 담당해야 하는지입니다.

```java
public WebServer(int port, int backlog, int threadPoolSize) {
    this.PORT = port;
    this.BACKLOG = backlog;
    this.THREAD_POOL_SIZE = threadPoolSize;
}
```
생성자에서 포트 번호, 백로그, 스레드풀 크기를 받아 서버 인스턴스를 생성합니다. 서로 다른 포트와 설정으로 서버를 테스트할 수 있도록 static을 사용하지 않고 인스턴스 형태로 만들었습니다.

```java
public void start() {
    try {
        running = true;
        ExecutorService threadPool = Executors.newFixedThreadPool(THREAD_POOL_SIZE);
        logger.info("Starting web server on port {}", PORT);
        try (ServerSocket serverSocket = new ServerSocket(PORT, BACKLOG)) {
            while (running) {
                threadPool.submit(new HttpProcessor(serverSocket.accept()));
            }
        }
        threadPool.shutdown();
    } catch (IOException e) {
        logger.error("서버가 비정상적으로 종료되었습니다.");
        logger.error(e.getMessage(), e);
    }
}
```
로그를 기록하고, 생성자에서 지정한 스레드풀 크기로 스레드풀을 생성합니다. ExecutorService를 사용해 스레드 생성과 소멸로 인한 자원 낭비를 줄이고, 이미 생성된 스레드로 각 HTTP 요청을 처리합니다.

서버소켓이 Accept() 하고 Socket 을 반환하여 클라이언트 소켓을 HttpProcessor 에게 할당합니다.

ServerSocket 생성과 실행 중 발생하는 예외를 처리합니다. ServerSocket은 WebServer가 관리해야 하는 리소스이므로, 여기서 예외를 처리합니다. WebServer를 실행시키는 Main에서는 예외 처리를 하지 않습니다.

이렇게 코드를 작성하여 서버의 테스트 가능성을 높이고, 스레드 관리의 효율성을 개선하며, 책임 분리를 하였습니다.