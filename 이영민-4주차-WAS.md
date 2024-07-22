## SQL Join

### 종류
SQL 조인의 종류는 네스티드 루프 조인(Nested Loop Join) 과 해시 조인(Hash Join) 이 있습니다.

### 네스티드 루프 조인 (Nested Loop Join)
네스티드 루프 조인은 두 테이블을 비교할 때 한 테이블의 각 행에 대해 다른 테이블의 모든 행을 비교하는 방식입니다.
1. 외부 루프(Outer Loop) : 첫 번째 테이블의 각 행을 순차적으로 선택합니다.
2. 내부 루프(Inner Loop) : 외부 루프에서 선택된 각 행에 대해 두 번째 테이블의 각 행을 비교합니다.
3. 비교 : 조인 조건을 만족하는 경우 결과에 추가합니다.
시간 복잡도는 O(M * N) 입니다.

### 해시 조인 (Hash Join)
해시 조인은 두 테이블을 조인할 때 해시 테이블을 사용하는 방법입니다.
1. 빌드 단계(Build Phase) : 첫 번째 테이블 (일반적으로 더 작은 테이블) 의 각 행에 대해 해시 테이블을 만듭니다.
이 해시 테이블은 조인 키를 기준으로 각 행을 해시 값으로 매핑합니다.
2. 프로브 단계(Probe Phase) : 두 번째 테이블의 각 행에 대해 해시 테이블을 검색하여 일치하는 행을 찾습니다.
시간 복잡도는 O(M + N)입니다.

### 비교
네스티드 루프 조인은 작은 테이블에 적합하며, 인덱스가 없으면 성능이 저하될 수 있습니다.
해시조인은 큰 테이블에 적합하며 속도가 빠르지만, 해시 테이블이 메모리를 차지하므로 메모리 부족 시 성능 저하가 있을 수 있습니다.
그리고 등치 조인이 아닌 범위 조건에 대해서는 효율적이지 않습니다.
복잡한 조인 조건이나 비등치 조인에서는 네스티드 루프 조인 또는 병합 조인이 더 나을 수 있습니다.

## JDBC Driver
### Driver
데이터베이스와의 연결을 관리하는 클래스입니다. 
java.sql.Driver 인터페이스를 구현하며, 드라이버 매니저에 등록됩니다.
### DriverManager
드라이버를 관리하고 애플리케이션이 요청할 때 적절한 드라이버를 제공하는 클래스입니다.
### Connection
데이터베이스와의 연결을 나타내는 클래스입니다. 
java.sql.Connection 인터페이스를 구현하며 트랜잭션을 관리합니다.
### Statement
SQL 쿼리를 실행하기 위한 클래스입니다. 
java.sql.Statement 인터페이스를 구현합니다.
### PreparedStatement
사전에 컴파일된 SQL 문을 나타내는 클래스입니다. 
java.sql.PreparedStatement 인터페이스르 구현합니다. 
반복적인 실행에 적합하고 보안 향상을 제공합니다.
### ResultSet
쿼리 실행 결과를 저장하고, 데이터를 읽을 수 있도록 하는 클래스입니다.
java.sql.ResultSet 인터페이스를 구현하며, 결과 집합에서 데이터를 순차적으로 읽고 처리할 수 있습니다.

## BufferedInputStream
### BufferedInputStream 을 사용해야하는 이유
BufferedInputStream 을 사용해야하는 이유를 알기 위해서는 먼저 InputStream 의 동작에 대해서 이해해야합니다.
하지만 InputStream 은 추상 클래스이고 저희는 java.net.Socket 에서 InputStream 을 받으므로 SocketInputStream 을 알아봐야 합니다. 그리고 java.net.Socket 은 동기 블로킹으로 동작한다는 것을 알아야합니다. 따라서 SocketInputStream 또한 동일하게 동작합니다.
예를 들어 SocketInputStream 에서 한 번에 여러 바이트를 받을 수 있을까요? 한 번에 라는 것은 무슨 의미일까요?
저는 소켓IO 가 한 번 일어났다면 그것을 한 번이라고 하겠습니다.
```java
    private native int socketRead0(FileDescriptor fd,
                                   byte b[], int off, int len,
                                   int timeout)
        throws IOException;
``` 
SocketInputStream 에서의 read 는 결국 이 메서드를 통해 이루어집니다.
해당 메서드는 결국 네이티브로 작성되어 있어 java 레벨에서는 동작을 알기 어렵습니다.
```c
/*
 * Class:     java_net_SocketInputStream
 * Method:    socketRead0
 * Signature: (Ljava/io/FileDescriptor;[BIII)I
 */
JNIEXPORT jint JNICALL
Java_java_net_SocketInputStream_socketRead0(JNIEnv *env, jobject this,
                                            jobject fdObj, jbyteArray data,
                                            jint off, jint len, jint timeout)
{
    char BUF[MAX_BUFFER_LEN];
    char *bufP;
    jint fd, nread;

    if (IS_NULL(fdObj)) {
        /* should't this be a NullPointerException? -br */
        JNU_ThrowByName(env, JNU_JAVANETPKG "SocketException",
                        "Socket closed");
        return -1;
    } else {
        fd = (*env)->GetIntField(env, fdObj, IO_fd_fdID);
        /* Bug 4086704 - If the Socket associated with this file descriptor
         * was closed (sysCloseFD), the the file descriptor is set to -1.
         */
        if (fd == -1) {
            JNU_ThrowByName(env, "java/net/SocketException", "Socket closed");
            return -1;
        }
    }

    /*
     * If the read is greater than our stack allocated buffer then
     * we allocate from the heap (up to a limit)
     */
    if (len > MAX_BUFFER_LEN) {
        if (len > MAX_HEAP_BUFFER_LEN) {
            len = MAX_HEAP_BUFFER_LEN;
        }
        bufP = (char *)malloc((size_t)len);
        if (bufP == NULL) {
            bufP = BUF;
            len = MAX_BUFFER_LEN;
        }
    } else {
        bufP = BUF;
    }

    if (timeout) {
        nread = NET_Timeout(fd, timeout);
        if (nread <= 0) {
            if (nread == 0) {
                JNU_ThrowByName(env, JNU_JAVANETPKG "SocketTimeoutException",
                            "Read timed out");
            } else if (nread == JVM_IO_ERR) {
                if (errno == EBADF) {
                     JNU_ThrowByName(env, JNU_JAVANETPKG "SocketException", "Socket closed");
                 } else {
                     NET_ThrowByNameWithLastError(env, JNU_JAVANETPKG "SocketException",
                                                  "select/poll failed");
                 }
            } else if (nread == JVM_IO_INTR) {
                JNU_ThrowByName(env, JNU_JAVAIOPKG "InterruptedIOException",
                            "Operation interrupted");
            }
            if (bufP != BUF) {
                free(bufP);
            }
            return -1;
        }
    }

    nread = NET_Read(fd, bufP, len);

    if (nread <= 0) {
        if (nread < 0) {

            switch (errno) {
                case ECONNRESET:
                case EPIPE:
                    JNU_ThrowByName(env, "sun/net/ConnectionResetException",
                        "Connection reset");
                    break;

                case EBADF:
                    JNU_ThrowByName(env, JNU_JAVANETPKG "SocketException",
                        "Socket closed");
                    break;

                case EINTR:
                     JNU_ThrowByName(env, JNU_JAVAIOPKG "InterruptedIOException",
                           "Operation interrupted");
                     break;

                default:
                    NET_ThrowByNameWithLastError(env,
                        JNU_JAVANETPKG "SocketException", "Read failed");
            }
        }
    } else {
        (*env)->SetByteArrayRegion(env, data, off, nread, (jbyte *)bufP);
    }

    if (bufP != BUF) {
        free(bufP);
    }
    return nread;
}
```


```c
int NET_Read(int s, void* buf, size_t len) {
    BLOCKING_IO_RETURN_INT( s, recv(s, buf, len, 0) );
}
```
