## Main
```java
package codesquad;

import codesquad.server.WebServer;

public class Main {

	public static void main(String[] args) {
		WebServer webServer = new WebServer(8080, 5, 10);
		webServer.start();
	}
}

```
메인에서는 그저 WebServer 를 생성하고 실행하는 역할만 하고 로그나 예외에 대한 처리도 그 무엇도 하지 않습니다.
Main 클래스는 그저 실행만을 담당하고 있습니다.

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

## HttpProcessor
HttpProcessor를 작성하면서 고려한 사항은 클라이언트 소켓의 예외 처리, HttpStatusException의 예외 처리, 그리고 HTTP 요청을 파싱하고 핸들러로 처리하여 HTTP 응답을 반환하는 핵심 로직입니다.

```java
	@Override
	public void run() {
		try (OutputStream clientOutput = socket.getOutputStream();
			 BufferedReader clientInputReader = new BufferedReader(new InputStreamReader(socket.getInputStream()))) {
			// 클라이언트 연결 로그 출력
			logger.info("Client connected");

			try {
				// HTTP Request
				HttpRequest httpRequest = HttpRequestParser.parse(clientInputReader);
				logger.debug(httpRequest.toString());

				// HTTP Response
				// Dynamic
				HttpResponse httpResponse = httpDynamicHandler.handle(httpRequest);
				// Static
				if (httpResponse == null) {
					httpResponse = httpStaticHandler.handle(httpRequest);
				}
				clientOutput.write(httpResponse.getBytes());

			} catch (HttpStatusException e) {
				logger.error("HTTP 상태 코드 예외 발생: " + e.getStatus().getCode() + " " + e.getMessage());
				HttpResponse errorResponse = new HttpResponse("HTTP/1.1", e.getStatus(), Map.of(),
					e.getStatus().getReasonPhrase().getBytes());
				clientOutput.write(errorResponse.getBytes());
			}

			// write flush
			clientOutput.flush();
		} catch (IOException e) {
			logger.error("클라이언트 소켓의 write 또는 flush 에 실패했습니다.");
			logger.error(e.getMessage());
		}
	}
```
try-with-resources 구문을 통해 OutputStream과 BufferedReader를 자동으로 닫습니다.

HTTP 요청 파싱과 핸들러 처리에서 발생할 수 있는 HttpStatusException을 공통적으로 처리하도록 했습니다.

클라이언트 소켓 예외는 상위 try 블록에서 처리하여, 리소스 관리와 예외 처리를 명확히 분리했습니다.

HttpProcessor의 책임은 HTTP 요청을 처리하고, 예외를 적절히 관리하는 것입니다. 핵심 로직은 요청 -> 파싱 -> 동적 핸들러 -> 정적 핸들러 -> 응답의 흐름을 따릅니다. keep alive 기능은 다음 주에 도전해볼 계획입니다.