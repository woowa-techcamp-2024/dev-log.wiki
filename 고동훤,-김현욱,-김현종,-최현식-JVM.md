[https://inpa.tistory.com/entry/JAVA-%E2%98%95-JVM-%EB%82%B4%EB%B6%80-%EA%B5%AC%EC%A1%B0-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EC%98%81%EC%97%AD-%EC%8B%AC%ED%99%94%ED%8E%B8]

## 목차
- ClassLoader
- Execution
- Runtime Data Area
- Native Method Interface

## ClassLoader
### 1. Loading
- Bootstrap Class Loader : rt.jar 로딩
- Extension Class Loader : javax 로딩
- Application Class Loader : 내가 작성한 코드 로딩

### 2. Linking
- Verify
	- 파일 형식이 올바른지. ex) Magic number(`cafe babe`)가 일치하는지
	- 변수 및 메서드가 올바른 타입을 가지고 있는지
- Prepare
	- 클래스의 모든 정적 변수를 위한 메모리 할당.
		- 클래스는 생기지 않았지만 정적 변수를 위한 공간 미리 할당
	- 해당 타입의 "기본값으로" 초기화
- Resolve

### 3. Initialization
- static 변수 초기화
- static block 실행



## Runtime Data Area
### Method Area

### Heap

### Stack

### PC register

### Native Method Stack



## Execution Engine
### Interpreter

### JIT Compiler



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

*stw(stop the world)*
: 에덴동산이 꽉 차니 세상이 멈추더라.
