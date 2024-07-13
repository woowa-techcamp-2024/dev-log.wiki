## 내용

[1. `ClassLoader`의 `getResource()`](#1-classgetresource와-classloadergetresource)   
[2. 멀티스레드 환경에서 Java singleton 문제](#2-멀티-스레드-환경에서의-Java-singleton)

---

# 1. `Class.getResource()`와 `ClassLoader.getResource()`

## `getResource()` 메서드

> `Class` 또는 `ClassLoader` 인스턴스에서 지정된 이름의 리소스를 찾는 메서드
>

리소스를 읽기 위한 `URL` 객체를 반환

리소스를 찾을 수 없거나 호출자에게 리소스를 검색할 수 있는 권한이 없는 경우 `null`을 반환

## `Class.getResource()`

`Class` 객체로 리소스를 찾을 때 **절대 경로** 또는 **상대 경로**를 전달 가능

지정된 class와 관련된 리소스를 검색하는 규칙은 class loader에 의해 구현

리소스를 찾는 과정은 class 객체의 클래스 로더에 위임 → `Class` 인스턴스에 정의된 `getResource()` 메서드는 결국 `ClassLoader`의 `getResource()` 메서드를 호출

위임 전에 주어진 리소스 이름에서 절대 리소스 이름이 파생

### derive absolute resource name algorithms

- 리소스 이름이 `/`로 시작하면 리소스 이름이 절대 리소스임을 나타냄
  절대 리소스 이름은 선행 슬래시가 제거되고 리소스를 찾기 위해 적절한 `ClassLoader` 메서드에 수정 없이 전달
- 리소스 이름이 `/`로 시작하지 않으면 클래스의 패키지에 대한 상대적인 이름으로 취급
  상대 이름은 먼저 절대 이름으로 변환된 후 `ClassLoader` 메서드에 전달

## `ClassLoader.getResource()`

`ClassLoader`는 클래스 로드를 담당하는 클래스로, 모든 `Class` 인스턴스에는 해당 `ClassLoader`에 대한 참조가 포함

`ClassLoader` 클래스는 위임 모델을 사용해 클래스와 리소스를 검색, 또한 `ClassLoader` 클래스의 각 인스턴스에는 연결된 부모 `ClassLoader`가 존재

### `ClassLoader`가 리소스를 찾는 과정

1. 리소스 찾기 요청을 받으면 `ClassLoader` 인스턴스는 먼저 부모 `ClassLoader`에 검색을 위임한 후 리소스 자체를 찾으려고 시도
2. 부모 `ClassLoader`가 존재하지 않는 경우, 부트스트랩 클래스 로더라고 하는 virtual machine의 내장 `ClassLoader` 경로가 검색
3. 또는, 이전 검색이 실패한 경우 `findResource()` 메서드를 호출

입력으로 지정된 리소스 이름은 항상 절대적인 것으로 간주

`ClassLoader.getResource()`를 호출하여 절대 경로를 정의할 때 선행 슬래시를 생략해야 함

상대 경로는 사용 불가(`null` 반환)

## 정리

`Class` 인스턴스를 사용해 `getResource()` 메서드를 호출하면 상대 또는 절대 리소스 경로를 전달할 수 있지만, `ClassLoader` 인스턴스의 `getResource()` 메서드를 호출할 때는
절대 경로만 사용 가능

# JAR로 빌드 시, `File` 인스턴스 대신 `getResource()`를 사용해야 하는 이유

> JAR 파일 내의 리소스 접근 방식과 파일 시스템의 구조적 차이 때문
>

## 로컬 파일 시스템

`src/main/resources/static/index.html` 경로는 실제 디렉토리와 파일 구조를 참조
→ `new File(src/main/resources/static/index.html)`는 해당 파일을 로컬 파일 시스템에서 직접 접근 가능

## JAR 파일 시스템

JAR로 빌드되면 모든 리소스 파일은 JAR 파일 내부의 압축된 형식으로 포함

내부 파일들은 로컬 파일 시스템의 경로로 직접 접근 불가
→ `new File(src/main/resources/static/index.html)`는 JAR 파일 내부의 리소스에 접근 불가

## 리소스 접근 방식 차이

### `File` 객체

파일 시스템 경로를 기반으로 파일을 읽고 쓰기 위한 클래스

JAR 파일과 같이 압축 상태 리소스에 직접 접근 불가

### `ClassLoader.getResource()`

`ClassLoader`는 클래스와 리소스 로드 시 사용되는 클래스

- `getResource(String name)`: 클래스패스에서 지정된 리소스를 찾고 URL 객체 반환
- `getResourceAsStream(String name)`: 클래스패스에서 지정된 리소스를 찾고 이를 읽을 수 있는 `InputStream` 객체 반환

## ClassLoader 사용 이유

1. 플랫폼 독립성
2. 압축된 파일 접근
3. 클래스패스 관리

---

# 2. 멀티 스레드 환경에서의 Java singleton

WAS 미션을 하며 오랜만에 Java로 싱글톤 패턴을 구현

가장 처음에 아무생각 없이 작성한 코드. 하지만 JVM에 의해 메모리에 로드될 때 인스턴스가 생성 → 자원 낭비

```java
public final class StaticResourceHandler extends RequestHandler {

  private static StaticResourceHandler instance = new StaticResourceHandler();

  private StaticResourceHandler() {
  }

  public static StaticResourceHandler getInstance() {
    return instance;
  }
}
```

<br/>

`getInstance()`가 호출되는 시점에 인스턴스 생성(만약 null인 경우에)

하지만 멀티 스레드 환경에서 동시에 여러 스레드가 `getInstance()`에 접근한다면, 싱글톤 속성이 깨질 수 있다.

```java
public final class StaticResourceHandler extends RequestHandler {

    private static StaticResourceHandler instance;

    ...

    public static StaticResourceHandler getInstance() {
				**if (instance == null)**{
            instance = new StaticResourceHandler();
        }
        return instance;
    }
}
```

<br/>
`getInstance()` 메서드에 `synchronized` 키워드를 추가해 thread safe하게 변경

하지만 성능이 저하될 수 있다.

```java
public final class StaticResourceHandler extends RequestHandler {

    private static StaticResourceHandler instance;
    
    ...

    public static **synchronized**

    StaticResourceHandler getInstance() {
        if (instance == null) {
            instance = new StaticResourceHandler();
        }
        return instance;
    }
}
```

<br/>
double checked locking을 사용해 이전 코드의 오버헤드 해결

```java
public final class StaticResourceHandler extends RequestHandler {

    private static **volatile**
    StaticResourceHandler instance;

		...

    public static StaticResourceHandler getInstance() {
        if (instance == null) {
            **synchronized (StaticResourceHandler.class)**{
                if (instance == null) {
                    instance = new StaticResourceHandler();
                }
            }
        }
        return instance;
    }
}
```

# `volatile` keyword

`volatile` 키워드를 이해하기 위해 기본적인 컴퓨터 아키텍처의 동작 방식과 Java 메모리 순서를 이해해야 함.

멀티 프로세서 공유 아키텍처의 동시성 문제와 `volatile` 키워드가 이 문제를 해결하는 방법을 알아 보았다.

## Shared Multiprocessor Architecture

프로세서는 RAM에서 프로그램 명령어와 데이터를 가져와 처리. 하지만 성능을 위해 RAM에서 바로 가져오지 않고 비순차적 명령어 처리(Out-of-order execution), 분기 예측(Branch
predictor), 캐싱 등의 기법을 사용

아래와 같은 메모리 계층 구조가 사용됨

![CPU Architecture](https://github.com/user-attachments/assets/f65ec257-31be-4362-ac0f-c4cdd921206f)

메모리 계층 구조

각 코어의 캐시에 더 많은 데이터와 명령어로 채워지면 전반적인 성능은 향상되지만 **캐시 일관성 문제**가 발생할 수 있음.

## 캐시 일관성 문제 **Cache Coherence Challenges**

```java
public class Main {

    private static int number;
    private static boolean ready;

    public static void main(String[] args) {
        new Reader().start();
        number = 42;
        ready = true;
    }

    static class Reader extends Thread {

        @Override
        public void run() {
            while (!ready) {
                Thread.yield();
            }
            System.out.println(number);
        }
    }
}
```

짧은 지연 후에 42가 출력될 것이라고 예상하겠지만, 다음과 같은 상황이 발생 가능

- 예상대로 짧은 지연 후 42 출력
- 지연 시간이 길어지거나 영원히 멈춤
- 0이 출력

이유는 적절한 메모리 가시성과 재정렬(Reordering)이 부족하기 때문!

### 메모리 가시성 Memory Visibility

위 예시에는 main 스레드와 Reader 스레드 두 개의 애플리케이션 스레드가 존재. OS가 두 개의 서로 다른 CPU 코어에서 각각의 스레드를 스케줄링 하는 경우를 고려

- main 스레드의 코어 캐시에 `ready` 및 `number` 변수의 복사본을 가짐
- Reader 스레드의 코어 캐시에도 동일하게 복사본을 가짐
- main 스레드는 캐시된 값을 업데이트

요즘 프로세서는 쓰기 작업을 특수 쓰기 버퍼에 대기시킨 후에 메인 메모리에 쓰기를 한꺼번에 적용하는 경향이 있음
→ Reader 스레드는 업데이트된 값을 즉시 볼 수도 있지만, 약간의 지연이 있거나 전혀 볼 수 없을 수도 있다!

### 재정렬 Reordering

재정렬은 성능 향상을 위한 최적화 기법으로 여러 컴포넌트가 적용할 수 있음

- 프로세서가 프로그램 순서가 아닌 다른 순서로 쓰기 버퍼를 플러시할 수 있음
- 프로세서가 순서를 벗어난 실행 기술을 적용할 수 있음
- JIT 컴파일러가 재정렬로 최적화할 수 있음

## `volatile` 메모리 순서

캐시 일관성 문제를 해결하기 위해 `volatile` 키워드 사용

runtime 및 프로세서와 통신해 volatile 키워드가 선언된 변수에 대한 명령어를 재정렬하지 않도록 할 수 있음

또한 프로세서는 해당 변수에 대한 업데이트를 즉시 플러시

## `volatile` 키워드와 스레드 동기화

멀티스레드 애플리케이션에서 준수해야 할 사항 2가지

- 상호 배제Mutual Exclusion - 한 번에 하나의 스레드만 임계 구역critical section을 실행
- 가시성Visibility - 한 스레드가 공유 자원에 대해 변경한 내용을 다른 스레드가 읽을 수 있게 하여 데이터 일관성을 유지

`synchronized` 메서드 및 블록은 성능 오버헤드가 발생하지만 위의 두 가지 속성을 제공

`volatile` 키워드는 여러 스레드가 코드를 병렬로 실행해도 괜찮지만 데이터에 대한 가시성을 보장해야 할 때 사용하기 좋음

## Ordering 전에 발생하는 일 Happens-Before Ordering

> 이 부분이 조금 어려워 아직 이해되지 않는다 ㅠ
>

스레드 A가 `volatile` 변수에 데이터를 쓰고 스레드 B가 `volatile` 변수를 읽는다고 가정

이 경우, `volatile` 변수에 쓰기 전 스레드 A에게 표시되던 값이 `volatile` 변수를 읽은 후 스레드 B에게 표시됨

![happens-before](https://github.com/user-attachments/assets/fbfbb678-5c06-4558-9dec-e2db1f47cf19)

[Happens-before Order](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.4.5)

기술적으로 `volatile` 필드에 대한 모든 쓰기는 동일한 필드의 모든 후속 읽기 전에 발생

### 피기백 Piggybacking

종종 일반 변수가 `volatile` 변수의 가시성 속성에 편승(piggyback)할 수 있음

```java
public class Main {

  private static int number;
  private volatile static boolean ready;
		
		...
}
```

> 앞에서 사용했던 예시 코드에서 위와같이 `ready` 변수에만 `volatile` 키워드를 추가
>

`ready` 변수에 `true`를 쓰기 전에 발생한 작업(`number = 42`)은 `ready` 변수를 읽은 후의 모든 작업에서 볼 수 있음 ⇒ `number` 변수는 `ready` 변수에 의해 강제되는 메모리
가시성에 편승

`volatile` 변수가 아니지만 `volatile` 변수 동작을 보이는 것!

잘 이용하면 몇 가지 변수만 `volatile` 키워드를 추가해 가시성을 보장할 수 있음