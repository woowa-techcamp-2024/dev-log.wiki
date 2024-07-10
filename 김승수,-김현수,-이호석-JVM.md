## JVM 이란

`Java Virtual Machine` Java로 작성된 언어 혹은 JVM을 사용하는 언어를 실행시키기 위한 가상 머신 입니다.

## JVM 구성요소

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/1b3ad41b-b03e-4e27-9700-e21806a15e30/7fe1e999-8354-4d92-9706-14d8869d8f3c/Untitled.png)

https://medium.com/java-for-beginners/understanding-java-virtual-machine-jvm-architecture-e68d1c611026

- `ClassLoader`: `.java` 코드를 컴파일한 `.class` 파일인 바이트코드를 읽어 Runtime Data Area에 적재하는 과정을 진행합니다.
    - `Loading`
        - 클래스를 로딩하는 과정 3가지의 대표적인 클래스로더를 거쳐서 클래스를 로딩함 → 안되면 `ClassNotFoundException`
            - 조회 순서는 Application → Extension → Bootstrap
            - 반환 순서는 Bootstrap → Extension → Application
        - `로드 타임 동적 로딩`, `런타임 동적 로딩`이 존재함
            
            ![스크린샷 2024-07-10 오후 2.00.40.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/1b3ad41b-b03e-4e27-9700-e21806a15e30/8431c1d0-d8bd-46ae-92f5-0f0bf2e6937c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-10_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_2.00.40.png)
    - `Linking`
        - `검증` : 클래스가 자바 언어 명세 및 JVM 명세에 명시된데로 구성되어 있는지 검사함
        - `준비` : 클래스가 필요로 하는 메모리를 할당한다. 필드, 메소드, 인터페이스를 나타내는 데이터 구조를 준비함
        - `분석` : 심볼릭 레퍼런스(클래스 상수 풀 내 모든 심볼릭 레퍼런스 #10과 같은)를 실제 메모리 레퍼런스로 교체
        - 클래스 로딩 과정에서 제일 오래 소요되는 과정입니다.
    - `Initalization`

        - 링크 단계에서 확보된 메모리 영역에 클래스의 static 변수를 명시된 값으로 할당함
- `Runtime Data Area` : JVM의 메모리 영역으로 자바 애플리케이션을 실행할 때 사용되는 데이터들을 적재하는 영역이다.
    - Method Area
    - Heap Area
    - Stack Area
        - Operand Stack
        - PC Registers
        - Native Method Stack
- `Execution Engine` : 메모리에 적재된 바이트코드들을 기계어로 번역해 명령어 단위로 실행하는 역할을 한다.
    - `인터프리팅`을 기반으로 진행하는데, `JIT 컴파일러가 네이티브 코드로 컴파일`해주어(재사용할 수 있게) 최적화를 해줍니다.
    - `Garbage Collector`가 Heap 영역에서 참조가 사라진 객체들을 메모리를 회수해준다.
- `Native Method Interface(JNI)`: 자바 애플리케이션이 네이티브 코드를 호출할 수 있도록 하는 인터페이스이다. (네이티브 코드는 C, C++로 작성되어 있는 라이브러리 형태)
