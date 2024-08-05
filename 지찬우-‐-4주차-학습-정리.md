# JDBC 정의

Java에서 데이터베이스와 상호 작용하는 데 사용되는 API

## JDBC 아키텍처
<img width="60%" src="https://github.com/user-attachments/assets/6205ea25-316e-4b4f-8c21-cc0aaa588699" />

- JDBC API: Java 프로그램이 SQL 문을 실행하고 결과를 조회할 수 있게 해줌
- DriverManager: 데이터베이스 드라이버를 사용해 애플리케이션을 데이터베이스에 효과적으로 연결
- JDBC Drivers: 특정 데이터 소스와 통신하는 JDBC 드라이버

## JDBC 유형

1. JDBC-ODBC 드라이버 - 다른 data access API에 대한 매핑 포함
2. native-API 드라이버 - 대상 데이터베이스의 클라이언트 측 라이브러리를 사용하는 구현
3. 네트워크 프로토콜 드라이버 - 미들웨어를 사용해 JDBC 호출을 각 데이터베이스에 특화된 호출로 변환
4. 데이터베이스 프로토콜 드라이버(또는 씬 드라이버) - JDBC 호출을 각 데이터베이스에 특화된 호출로 변환해 데이터베이스에 직접 연결

데이터베이스 프로토콜 드라이버 유형이 가장 많이 사용! ⇒ 직접 데이터베이스 서버에 연결하면 더 나은 성능을 보이기 때문

# 데이터베이스 연결

### 1. DBMS 벤더에 맞는 드라이버 의존성 추가하기

> JDBC 4.0 이전에는 Class.forName()을 사용해 JDBC 드라이버를 초기화해야 했지만, 4.0 부터는 클래스 경로에 있는 모든 드라이버가 자동으로 로드된다.
> 

### 2. 연결 생성하기

`java.sql.DriverManager`를 사용해 connection 생성

```java
Connection connection = DriverManager.getConnection("jdbc:mysql://localhost:3306/test", "username", "password");
```

`java.sql.Connection`은 `AutoClosable` 구현체이기 때문에 try-with-resources 블록을 사용할 수 있당

# SQL 실행

`Connection` 객체를 사용해 얻을 수 있는 `Statement`, `PreparedStatement`, `CallableStatement`의 인스턴스를 사용해 데이터베이스에 SQL 문 실행 명령

## `Statement`

```java
Statement statement = connection.createStatement();
```

### SQL 명령 실행

- `executeQuery()`: `SELECT` 명령어
    - `ResultSet` 객체 반환
    - 반환된 `ResultSet` 인스턴스도 `close()` 해주어야 함
- `executeUpdate()`: 데이터나 데이터베이스 구조 변경
    - row 업데이트 시 - 영향을 받은 row 개수 반환
    - 데이터베이스 구조 변경 시 - 0 반환
- `execute()`: 위 두가지 경우에 모두 사용 가능
    - `execute()`를 사용해 데이터를 업데이트하는 경우 `getUpdateCount()`는 영향을 받은 row 개수 반환
        
        -1인 경우 SELECT
        
    - `getResultSet()`을 사용해 결과 조회 가능

## `PreparedStatement`

물음표를 사용해 매개변수를 표현할 수 있다.

```java
String updateQuery = "UPDATE employees SET position = ? WHERE emp_id = ?";
PreparedStatement preparedStatement = connection.preapreStatement(updateQuery);

preparedStatement.setString(1, "developer");
preparedStatement.setInt(2, 1);
```

매개변수는 `setX()`를 사용(X는 매개변수 타입)

`setX(int parameterIndex, X x)`

> `Statement`와 나머지 메서드 동일
> 

## `CallableStatement`

저장된 프로시저 호출 가능

```java
String preparedQuery = "{call insertEmployee(?,?,?,?)}";
CallableStatement callableStatement = connection.prepareCall(preparedQuery);
```

매개변수 설정은 `PreparedStatement`와 동일

출력 매개변수가 있는 경우에는 `registerOutParameter()` 메서드 사용

```java
callableStatment.registerOutParameter(1, Types.INTEGER);
```

이후 `getX()`를 호출해 반환된 값 조회(X는 타입)

# 쿼리 결과

쿼리 실행 결과는 행과 열이 포함된 테이블과 유사한 구조의 `ResultSet` 객체

## `ResultSet` 인터페이스

- `next()`: 커서를 다음 줄로 이동
- `getX()`: 테이블 셀 값 반환(X는 데이터 타입)

## 업데이트 가능한 `ResultSet`

`ResultSet` 객체는 앞으로만 이동 가능하고 수정이 불가능

만약 업데이트와 양방향 탐색이 가능하게 하려면 추가 매개변수를 사용해 Statement 객체를 생성해야 함

```java
Statement statement = connection.createStatement(
  ResultSet.TYPE_SCROLL_INSENSITIVE, 
  ResultSet.CONCUR_UPDATABLE
);
```

- `first()`, `last()`, `beforeFirst()`, `beforeLast()`: `ResultSet`의 첫 번째 또는 마지막 줄 또는 이 줄들의 앞의 줄로 이동
- `next()`, `previous()`: 앞•뒤로 탐색
- `getRow()`: 현재 행 번호
- `moveToInsertRow()`, `moveToCurrentRow()`: 삽입할 새로운 비어있는 행으로 이동하거나 새로운 행에 있는 경우 현재 행으로 돌아감
- `absolute(int row)`: 지정된 행으로 이동
- `relative(int nrRows)`: 주어진 행 수만큼 커서 이동

# 트랜잭션 처리

만약 프로그래밍 방식으로 트랜잭션을 제어해야 할 때 사용

1. `Connection`의 `autoCommit` 속성을 `false`로 설정
2. `commit()` 또는 `rollback()`으로 트랜잭션 제어

```java
Statement statement1 = connection.createStatement(...);
Statement statement2 = connection.createStatement(...);

boolean autoCommit = connection.getAutoCommit();
try {
		connection.setAutoCommit(false);
		statement1.executeUpdate();
		statement2.executeUpdate();
		connection.commit();
} catch (SQLException e) {
		connection.rollback();
} finally {
		connection.setAutoCommit(autoCommit);
}
```