## ClassLoader
특정 클래스를 활용해야하는 시점에 해당 클래스를 동적으로 로딩함

### 1. Loading
- Bootstrap Class Loader
  - JRE의 핵심 클래스 로딩 (예: `rt.jar`)
    - 기본적으로 JVM 자체에 포함되어 있으며, `rt.jar` 파일 등과 같은 핵심 java 클래스를 로드
    - 부트스트랩 클래스로더는 Native 코드로 작성되었기 때문에 자바 내에서는 null로 표기됨
  - 예. ArrayList.class.getClassLoader()
- Extension Class Loader
  - 확장 클래스 로딩 (예: `javax` 패키지)
    - 표준 핵심 Java 클래스의 확장 클래스를 로드
  - 예. DriverManager.class.getClassLoader()
- Application Class Loader
  - 애플리케이션 클래스 로딩
    - 어플리케이션 레벨의 클래스(예를 들어 우리가 작성한 클래스)를 JVM에 로드
  - 예. HttpRequest.class.getClassLoader()


### 2. Linking
- Verify
	- 파일 형식이 올바른지 확인 (예: Magic number `0xCAFEBABE` 확인)
	- 변수 및 메서드가 올바른 타입을 가지고 있는지
- Prepare
	- 클래스의 모든 정적 변수를 위한 메모리 할당
	- 해당 타입의 "기본값으로" 초기화
- Resolve
	- 심볼릭 레퍼런스(ex. 클래스 이름, 메서드 이름)를 실제 메모리 레퍼런스로 변환


### 3. Initialization
- static 변수 초기화
- static block 실행


<br/>

## Runtime Data Area
### Method Area

### Heap

### Stack

### PC register

### Native Method Stack


<br/>

## Execution Engine
### Interpreter

### JIT Compiler
- 자주 사용되는 코드에 대해 네이티브 코드로 최적화하고 해당 값을 캐싱하여 활용하게 도와주는 컴파일러
- JIT 컴파일러의 캐시 히트율은 90% 이상으로 성능 향상에 큰 도움
- '자주 사용되는'의 기준은 프로파일러가 프로파일링을 하며 최적화 여부를 판단 (얼마나 자주, 어디에서 호출되는지)


<br/>

## Garbage Collector(GC)
### GC Algorithm
1. mark & swip
2. copy
3. mark & compact

### Garbage Collector 종류
1. Serial : single-thread
2. parallel : multi-thread
3. CMS
4. G1
5. ZGC

*minor gc* vs *major gc*
minor gc : young generation 담당 gc
major gc : old generation 담당 gc

GC 동작 과정 : 
1. 새로운 객체들이 YG 의 eden 영역에 생성됨
2. eden 영역이 가득차게되면 stw가 실행되며 minor gc가 실행됨.
3. minor gc로 살아남은 객체들은 반대쪽 survival 영역으로 이동된 뒤 나머지 garbage는 해제됨
4. survival 영역을 넘나들며 age bit가 증가하게되는데, 일정 age bit를 초과한 객체들은 OG 영역으로 이동됨
5. stw가 해제됨
6. OG 영역이 가득차게되면 stw 와 major gc가 실행됨. 

*stw(stop the world)*
: 에덴동산이 꽉 차니 세상이 멈추더라.


[출처](https://inpa.tistory.com/entry/JAVA-%E2%98%95-JVM-%EB%82%B4%EB%B6%80-%EA%B5%AC%EC%A1%B0-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EC%98%81%EC%97%AD-%EC%8B%AC%ED%99%94%ED%8E%B8)