# 그룹 리뷰 시 공부한 사항
- **byte[] 배열 버퍼 길이 1024로 했을 때 문제 생기는건 String으로 바꾸다가 오류생기는거같음**
    - UTF-8 같은 가변 길이 인코딩을 사용할 때, 버퍼의 끝에서 문자 경계가 깨질 수 있다고함
    - byte 배열을 String으로 변환할 때 잘못된 문자열이 생성되거나, `MalformedInputException` 같은 오류가 발생할 수 있음
- **ExecutorService나 ThreadPoolExecutor중 어떤걸로 해야할지**
    - ExeucotrService는 인터페이스이기때문에 메서드가 제한됨
- **ExecutorService에서 submit과 execute의 차이**
    - executorService submit 메서드 까보면 내부적으로 Future로 wrapping하고 있음
    - 그래서 작업의 결과가 필요하면 submit을 사용하고, 그렇지 않으면 execute를 사용
- **301과 302의 의미차이**
    - 301은 영구 리다이렉션을 의미해서, 클라이언트는 이후 요청부터 새로운 URL을 사용해야함
    - 302는 일시적 리다이렉션을 의미해서, 클라이언트는 다음 요청에서 원래 URL을 다시 사용할 수 있음
- **threadExecutor prestartAllCoreThreads로 thread 미리 준비 가능**
- **concurrenthashmap이 완벽하게 동기화문제를 해결할 수 없음 (get과 put이 원자적 연산이 안 됨 → get이후 락이 풀림)**

# 구현 시 공부한 사항

# Socket

ServerSock에서 accept를 하면 연결을 기다리는데

내부에 `SocketImpl` 필드가 있음 → 소켓의 실제 구현체를 정하는 역할
<img width="1948" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/3c03963d-53db-46ac-9ba8-f0bf75fbcd62">
다양한 구현체가 존재하는데, Factory에서 만들어내는 구현체들에 따라 달라지지 않게 전략으로 구현함

<img width="1760" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/145cfc4f-9057-4ef4-a275-d14a4b0f28e4">

ServerSocket을 생성할 때, 사용할 소켓 구현체를 setImpl 메서드 내에서 정하게됨

이후 SocketImplFactory를 통해 SocketImpl 구현체를 동적으로 생성 가능

`InetSocketAddress`는 IP 주소, 포트 번호를 결합한 네트워크 소켓 주소를 나타냄

<img width="1929" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/0d4cfe89-276f-444b-a386-1756becdb790">

ServerSocket에서 사용하는 SocketImpl의 bind메서드는

AbstractPlainSocketImpl에 구현돼있고

<img width="1908" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/2f9a3504-a298-4683-8a7f-55af68abc43b">

socketBind() 추상 메서드가 구현돼있는 PlainSocketImpl를 보면

<img width="1898" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/9c1e55cb-1664-4ce0-86d5-b370e9af35c0">

native 메서드로 구현돼있음

C코드에서는 JNI를 통해 네이티브 메서드를 구현하는데

---

결국 ServerSocket에서 bind하고 accept하고 있으면

내부적으로

new Socket을 만들어서 ImplAccept(s)를 하고

implAccept를 통해 PlatformSocketImpl (플랫폼 종속적인 소켓 구현체) 생성

<img width="1920" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/63e71c1d-de85-41c9-94d2-e3c8e8c9cbe9">
SocketImpl의 구현체인 AbstractPlainSocketImpl에 보면 fd 만들고 socketAccept를 하는데


<img width="1926" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/f90e4ac7-b3be-44c9-ba46-e631d2083058">

socketAccpet native코드로 구현된 것을 확인할 수 있음

# 개발하다 문제 생긴 것

Socket 내의 InputStream을 try-with-resources로 구현했는데, 

input parsing 후 inputStream이 닫히는데 Socket까지 닫혀버리는 현상이 발생함 그 이유는

내부 close메서드가 호출되면 socket까지 전부 호출돼버림

---

InputStream과 OutputStream의 원리는?

ByteArrayOutputStream???

---

### MIME 타입

SMTP 단점을 보완하여 메세지에 다른 파일을 전송할 수 있게 하는 전자메일 프로토콜임

→ MIME으로 인코딩 하면 Content-type 필드를 헤더에 담고, 전송된 자원의 형식을 명시함

원래는 메일 프로토콜이였지만, 웹을 통해 여러 파일을 전송하는데 사용됨

**Media Type(MIME Type)의 구조**

type/ subtype 의 구조로 이루어져있음

type: 파일의 종류

subtype: 파일의 포맷

```
[type]/[subtype];[parameter=value]
text/plain;charset=us-ascii
```

위와 같은 구조로도 사용되는데, 뒤는 파라미터

### **Content-Type 처리 힌트**

응답 헤더의 Content-Type을 text/html로 보내면 브라우저는 html 파일로 인식하기 때문에 css가 정상적으로 동작하지 않는다.

Stylesheet인 경우 응답 헤더의 Content-Type을 text/css로 전송한다. Content-Type은 확장자를 통해 구분할 수도 있으며, 요청 헤더의 Accept를 활용할 수도 있다.

# Accept헤더는 이제 무시하기로 결정

Spring에서 ReesourceHttpRequestHandler를 보면

<img width="1136" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/35e7da6d-a839-4959-9581-d1d5347cbefd">


https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/resource/ResourceHttpRequestHandler.java#L811

Accept 헤더 파싱 부분이 다른 데 있는 거 같음 → 아마 RequestHandler를 지나고 실제 응답을 작성할 떄 header value를 변경하는게 아닌가 싶음

---

# Path

Path 내에서 파싱작업을 수행하게 하여 응집성에 신경씀

```jsx
package codesquad.http;

import java.io.UnsupportedEncodingException;
import java.net.URLDecoder;
import java.util.*;

public class Path {

    private final String basePath;
    private final String query;
    private final List<String> segments;
    private final Map<String, String> queryParameters;

    public static Path of(String fullPath) {
        return new Path(fullPath);
    }

    public Path(String fullPath) {
        validatePath(fullPath);
        String[] pathParts = splitPathAndQuery(fullPath);
        this.basePath = validateAndNormalizePath(pathParts[0]);
        this.query = pathParts[1];
        this.segments = parseSegments(this.basePath);
        this.queryParameters = parseQueryParameters(this.query);
    }

    public String getBasePath() {
        return basePath;
    }

    public String getQuery() {
        return query;
    }

    public List<String> getSegments() {
        return Collections.unmodifiableList(segments);
    }

    public Map<String, String> getQueryParameters() {
        return Collections.unmodifiableMap(queryParameters);
    }

    private String validateAndNormalizePath(String path) {
        if (path == null || path.trim().isEmpty()) {
            throw new IllegalArgumentException("Path는 null이거나 비어있을 수 없습니다.");
        }

        // /가 여러개인 경우 하나로 줄이기
        path = path.trim().replaceAll("/{2,}", "/");

        // /로 시작하지 않는 경우 /를 추가
        if (!path.startsWith("/")) {
            path = "/" + path;
        }

        // /로 끝나는 경우 /를 제거
        if (path.length() > 1 && path.endsWith("/")) {
            path = path.substring(0, path.length() - 1);
        }

        return path;
    }

    private void validatePath(String path) {
        if (path == null || path.trim().isEmpty()) {
            throw new IllegalArgumentException("Path는 null이거나 비어있을 수 없습니다.");
        }
    }

    private String[] splitPathAndQuery(String fullPath) {
        String[] parts = fullPath.split("\\?", 2);
        String basePath = parts[0];
        String queryString = (parts.length > 1) ? parts[1] : "";
        return new String[]{basePath, queryString};
    }

    private List<String> parseSegments(String basePath) {
        List<String> segments = new ArrayList<>();
        String[] parts = basePath.split("/");

        for (String part : parts) {
            if (!part.isEmpty()) {
                segments.add(part);
            }
        }

        return segments;
    }

    private Map<String, String> parseQueryParameters(String queryString) {
        Map<String, String> queryParameters = new HashMap<>();
        if (!queryString.isEmpty()) {
            String[] pairs = queryString.split("&");

            for (String pair : pairs) {
                String[] keyValue = pair.split("=");
                try {
                    String key = URLDecoder.decode(keyValue[0], "UTF-8");
                    String value = keyValue.length > 1 ? URLDecoder.decode(keyValue[1], "UTF-8") : "";
                    queryParameters.put(key, value);
                } catch (IllegalArgumentException | UnsupportedEncodingException e) {
                    throw new IllegalArgumentException("쿼리 파라미터를 디코딩하는 중 오류가 발생했습니다.");
                }
            }
        }
        return queryParameters;
    }
    
    @Override
    public String toString() {
        return "Path{" +
                "value='" + basePath + '\'' +
                ", segments=" + segments +
                ", queryParameters=" + queryParameters +
                '}';
    }
}

```

JAR는 프로젝트의 종속성 라이브러리임

### 개발 환경에서의 클래스 경로

개발 환경에서는 IDE나 gradle를 사용하여 클래스 경로를 설정함.

1. `src/main/java`, `src/test/java` 등과 같은 디렉토리 경로가 포함
2. **컴파일된 클래스 파일 디렉토리**: `build/classes/java/main` 등의 디렉토리 포함
3. **종속성 라이브러리**: JAR는 IDE나 빌드 도구에 의해 자동으로 클래스 경로에 추가함
4. **리소스 디렉토리**: `src/main/resources`와 같은 디렉토리도 클래스 경로에 포함되어 애플리케이션에서 리소스 파일을 읽을 수 있음

### JAR 파일에서의 클래스 경로

1. 모든 컴파일된 클래스 파일이 JAR 파일 내에 포함
2. `src/main/resources`에 있는 모든 리소스 파일이 JAR 파일 내에 포함
3. **종속성 라이브러리**: 종속성 JAR 파일들은 보통 JAR 파일과 함께 별도로 패키징되거나(ex: `lib` 디렉토리) 하나의 "fat JAR" 또는 "uber JAR"로 병합됨