# 3주차 회고
- WAS를 직접 구현하며 스프링의 위대함을 깨달았습니다.. 스프링이 그리우면서도 톰캣과 스프링의 동작이 어느정도 이해되고, 그림이 그려져서 뿌듯했습니다.
- 새로운 기능 추가와 리팩토링 하고 싶은 것들은 너무 많은데, 생산성이 그만큼 안나오는 것 같아서 아쉽습니다.
- 하면 할수록 공부하고 싶은것과 개발해보고 싶은 것들이 많아집니다. 지나친 욕심에 멘탈을 망치지 않도록 조심해야 할 것 같습니다.
- 문서화가 왜 필요한지 느끼고 있습니다. 이제 WAS미션의 마지막 주차가 남았는데, 기능 구현도 중요하지만 문서화도 미션의 일부라고 생각하고 마감시간 안에 수행하려고 합니다.

# 학습 내용
## ThreadLocal
ThreadLocal 은 각각의 쓰레드가 별도의 저장공간을 가지도록 하는 클래스입니다.

하지만 ThreadLocal 자체가 값을 가지는 것은 아니고, Thread 클래스 내부에 ThreadLocalMap을 통해 각각의 Thread에 값을 가지고 있습니다.

```java
public class Thread implements Runnable {    
    /* ThreadLocal values pertaining to this thread. This map is maintained
     * by the ThreadLocal class. */
    ThreadLocal.ThreadLocalMap threadLocals = null;
    ...
}
```

ThreadLocalMap은 ThreadLocal 타입을 key로 사용합니다.

```java
  static class Entry extends WeakReference<ThreadLocal<?>> {

      Object value;

      Entry(ThreadLocal<?> k, Object v) {
          super(k);
          value = v;
      }
  }
```

ThreadLocal에서는 Thread의 ThreadLocalMap에 자기 자신을 key로 전달하여 value를 반환받습니다

ThreadLocalMap에 key로 ThreadLocal 변수를 전달하면 해당 쓰레드로컬 변수의 값을 반환합니다.

```java
public T get() {
		//현재 스레드의 스레드 로컬 맵 반환
    Thread t = Thread.currentThread(); 
    ThreadLocalMap map = getMap(t);
    if (map != null) {
		    //맵에 자기 자신을 key로 전달하여 값을 반환받음
        ThreadLocalMap.Entry e = map.getEntry(this);
        if (e != null) {
            @SuppressWarnings("unchecked")
            T result = (T)e.value;
            return result;
        }
    }
    return setInitialValue();
}

ThreadLocalMap getMap(Thread t) {
    return t.threadLocals;
}
```


## ConcurrentHashMap 동기화

ConcurrentHashMap을 사용할 때 다음과 같이 하면 동기화가 제대로 되지 않을 수 있습니다.

```java
private final Map<Integer, Integer> map = new ConcurrentHashMap<>();

public void increaseValue(int key) {
      int value = map.get(key);
		  // 오래 걸리는 로직 수행
		  value = calculateValue(value);
      map.put(key, value);
}
```

A 스레드에서 `map`에서 키의 값을 가져간 뒤 `calculateValue()` 수행 중B 스레드에서 같은 key로 map에 접근해서 동일한 동작을 하게 되면 먼저 계산해서 저장한 데이터는 소실될 수 있습니다.

따라서 다음과 같이 `compute()` 메소드를 사용해야합니다.

```java
private final Map<Integer, Integer> map = new ConcurrentHashMap<>();

public void increaseValue(int key) {
      int value = map.get(key);
      // 오래 걸리는 로직 수행
      value = calculateValue(value);
      map.put(key, value);
}
```

## Servlet과 DispatcherServlet, ServletFilter와 SecurityFilterChain
### Servlet과 DispatcherServlet
톰캣에서는 Request와 Response를 처리할 수 있는 Servlet과 이를 관리하는 ServletContainer가 존재합니다. 
Servlet은 HttpRequest와 HttpResponse를 인자로 받아 적절한 처리를 합니다.

ServletContainer는 클라이언트의 요청을 읽어 HttpServletRequest와 HttpServletResponse 객체를 생성하며, 이를 처리할 수 있는 Servlet 구현체를 찾아 처리하도록 위임합니다.

스프링에서는 이러한 Servlet을 사용자가 직접 구현하지 않아도 편리하게 쓸 수 있도록 DispatcherServlet이라는 클래스를 구현하였습니다.
DispatcherServlet 클래스는 개발자가 컨트롤러를 구현해두기만 하면 요청을 읽고 판단하여 적절한 컨트롤러로 처리를 위임하도록 구현되었습니다.
DispatcherServlet는 구현된 컨트롤러가 있다면 해당 컨트롤러에서 응답을 만들어서 핸들링하도록 하고, 그것이 ModelAndView인지, String인지, ResponseEntity 인지 등을 판단합니다. 이처럼 서로 다른 응답을 조정하기 위해 Adapter가 중간에서 반환값을 적절히 읽어 HttpResponse에 작성해 줍니다.

### ServletFilter와 SecurityFilterChain
ServletFilter는 Servlet에서 `service()`를 호출하기 전 후에 처리를 하는 `doFilter()` 메소드를 가지고 있습니다.
```java
@Override
public void doFilter(ServletRequest request, ServletResponse response)
    throws IOException, ServletException {
    if (pos < filters.length) {
        Filter filter = filters[pos++];
        filter.doFilter(request, response, this);
    } else {
        servlet.service(request, response);
    }
}
```
위와 같이 요청을 수행하기 전에 필터가 등록된 순서대로 `doFilter()`를 수행합니다.
모든 필터를 수행한후에는 servlet에서 비즈니스로직을 처리하도록 합니다. 
비즈니스 로직을 수행한 후에는 스택을 하나씩 빠져나가며 요청을 할 때의 역순으로 필터를 수행하게 됩니다.

SpringSecurity의 SecurityFilterChain도 이러한 Filter의 구현체중 하나입니다.
톰켓의 ServletFilter를 구현해서 등록합니다.
하지만 톰캣의 ServletFilter에는 스프링의 Bean을 주입할 수 없기때문에 DelegatingFilterProxy라는 클래스를 미리 톰캣의 서블릿필터에 등록해놓고, 실제 필터의 행위는 내부에서 새로운 필터체인과 필터들을 구현하여 빈으로 등록하고 수행하도록 합니다.


## Java에서의 입출력
자바에서 입출력을 수행할 때는 Stream이라는 것을 이용해 데이터를 전송할 수 있는 통로를 마련합니다.
참고로, 이 스트림은 함수형으로 데이터를 처리하는 Stream과는 다른 개념입니다.

Stream에는 바이트기반 스트림과 문자 기반 스트림이 있습니다.
바이트 기반 스트림에는 InputStream, OutputStream (추상 클래스)이 기반이 되고, 이를 구현한 클래스는 다음과 같은 클래스들이 있습니다.
- FileInput/OutputStream
- ByteArrayInput/OutputStream
- PipedInput/OutputStream
- AudioInput/OutputStream

이러한 스트림의 기능을 보완하는 보조 스트림도 있습니다. 성능을 향상하거나 기능이 추가되는 등 좀 더 스트림을 다루기 편리하게 해줍니다.
보조 스트림은 실제로 데이터를 주고받지 않기 때문에 기반이 되는 스트림을 전달하여 생성할 수 있습니다.
보조 스트림들은 FilterInput/OutputStream을 기반으로 하며 다음과 같은 클래스들이 있습니다.
- BufferedInput/OutputStream
- DataInput/OutputStream
- ObjectInput/OutputStream

바이트 기반 스트림 이외에도 문자 기반 스트림이 있습니다. 문자 기반 스트림은 일반적인 문자를 읽을 때에는 바이트 기반 스트림보다 편리하지만, 바이트 혹은 바이너리 파일을 읽을 때 문자 기반 스트림을 사용하면 데이터가 손실될 수 있으니 주의해야 합니다.
문자 기반 스트림은 Reader/Writer 추상 클래스를 상속받아 구현되었습니다.
- FileReader/Writer
- CharArrayReader/Writer
- PipedReader/Writer
- StringReaderReader/Writer

마찬가지로 문자 기반 스트림의 기능을 보완하는 보조 스트림들이 있습니다.
- BufferedReader/Writer
- FilterReader/Writer
- LineNumberReader