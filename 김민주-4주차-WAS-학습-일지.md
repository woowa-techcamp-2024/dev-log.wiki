VO는 값 객체, DAO에서 말하는 건 View Object??? 라고 칭하는 듯,, 데이터 전달용 단순 객체임

그럼 VO로 만들어서 응답하면, 그 VO를 통해 도메인 객체로 변환하는 로직이 필요

---

기존 Database 인터페이스를 뚫어두었으면, 그 인터페이스를 구현하여 DAO를 사용하여 CRUD 연산을 수행하도록 만드는게 맞는듯 

---

repository는 보통 application 내에 있다는 걸 생각헀을 때, database도 application패키지 내에 있으면 될 거 같음

DAO에서 내부에 DatabaseConfig를 관리해도 갠찮나?

그것보다 DAO의 목적을 보다 더 이해해봐야할 것 같음

비즈니스 로직을 숨기고, DB와의 소통을 캡슐화하기 위해서임

그렇다면 Database<T>를 상속하여 DAO로 만들어도 크게 문제가 없겠네?

---

Data JPA처럼 고수준의 추상화가 가능하다면 Repository패턴도 유효한 것 같지만, 만약 그정도의 추상화가 안 된다면 DAO 인터페이스를 뚫어두고 DAO를 구현하여 사용하는게 더 적절하지 않을까?

어차피 추상화가 다 돼있다면 repository에 vendor별로 configuration을 주입해주면 되겠지만, 그게 아니라 dao를 사용한다면 dao별로 또 특화된 구현 로직을 작성해야하기 때문에 효과가 없음

---

# 

---

# JDBC 드라이버 구현하기

## JDBC가 어떻게 동작하는지?

- Python code
    
    import matplotlib.pyplot as plt
    import matplotlib.patches as patches
    
    fig, ax = plt.subplots(figsize=(10, 7))
    
    ### Add JDBC layers
    
    ax.add_patch(patches.Rectangle((0.1, 0.8), 0.8, 0.1, edgecolor='black', facecolor='#f0f0f0'))
    ax.text(0.5, 0.85, 'JDBC API', horizontalalignment='center', verticalalignment='center', fontsize=12)
    
    ax.add_patch(patches.Rectangle((0.1, 0.6), 0.8, 0.15, edgecolor='black', facecolor='#e0e0e0'))
    ax.text(0.5, 0.675, 'JDBC Driver', horizontalalignment='center', verticalalignment='center', fontsize=12)
    ax.text(0.5, 0.625, '(MySQL, Oracle, PostgreSQL, etc.)', horizontalalignment='center', verticalalignment='center', fontsize=10)
    
    ax.add_patch(patches.Rectangle((0.1, 0.3), 0.8, 0.25, edgecolor='black', facecolor='#d0d0d0'))
    ax.text(0.5, 0.425, 'Database', horizontalalignment='center', verticalalignment='center', fontsize=12)
    ax.text(0.5, 0.375, '(MySQL, Oracle, PostgreSQL, etc.)', horizontalalignment='center', verticalalignment='center', fontsize=10)
    
    ### Add arrows
    
    ax.annotate('', xy=(0.5, 0.8), xytext=(0.5, 0.75), arrowprops=dict(facecolor='black', arrowstyle='->'))
    ax.annotate('', xy=(0.5, 0.6), xytext=(0.5, 0.55), arrowprops=dict(facecolor='black', arrowstyle='->'))
    ax.annotate('', xy=(0.5, 0.3), xytext=(0.5, 0.2), arrowprops=dict(facecolor='black', arrowstyle='->'))
    
    ### Add application layer
    
    ax.add_patch(patches.Rectangle((0.1, 0.9), 0.8, 0.1, edgecolor='black', facecolor='#c0c0c0'))
    ax.text(0.5, 0.95, 'Java Application', horizontalalignment='center', verticalalignment='center', fontsize=12)
    
    ### Hide axes
    
    ax.axis('off')
    
    plt.title('JDBC Architecture')
    plt.show()
    

<img width="805" alt="image" src="https://github.com/user-attachments/assets/02c96fdb-89aa-46d2-9fb5-b3cc026f3fa2">

DriverManager에서 getConnection을 하면

> Attempt to establish a connection to the given database URL.
> 
> 
> The DriverManager attempts to select an appropriate driver from the set of registered JDBC drivers.
> 
> Note: If a property is specified as part of the url and is also specified in the Properties object, it is implementation-defined as to which value will take precedence. For maximum portability, an application should only specify a property once.
> 
> Params:
> url – a database url of the form jdbc:subprotocol:subname info – a list of arbitrary string tag/ value pairs as connection arguments; normally at least a "user" and "password" property should be included
> Returns:
> a Connection to the URL
> Throws:
> SQLException – if a database access error occurs or the url is null
> SQLTimeoutException – when the driver has determined that the timeout value specified by the setLoginTimeout method has been exceeded and has at least tried to cancel the current database connection attempt
> 

그러면 
<img width="872" alt="image" src="https://github.com/user-attachments/assets/a7407469-d173-4f7f-a017-b002a49dfd33">
jdbc:subprotocol:subname 을 이용하여 DB vendor를 로드한다는건데

1. 그럼 getConnection할 떄 url따라 다른 vendor의 Driver를 로드한다는건지
2. 그럼 커스텀 Driver를 어떻게 등록한다는건지

`Driver`인터페이스를 구현하면 acceptsURL이 있는데, 이걸 Override하면 됨

### MariaDB Driver

<img width="885" alt="image" src="https://github.com/user-attachments/assets/ab77236e-f5af-4951-8db1-c660752dcd7d">

### H2 Driver
<img width="883" alt="image" src="https://github.com/user-attachments/assets/7a40448b-e36d-4634-9c91-8c944eb45bc5">

위와 같이 각각 vendor 별로 Driver 구현체가 있음

<img width="842" alt="image" src="https://github.com/user-attachments/assets/8826db70-7272-4217-a006-ce957a7a8496">

위는 mariadb

내부적으로 둘 다 static block에서 registerDriver를 통해 `DriverInfo`라는 `Driver`를 wrapping하고 있는 인스턴스를 넣어줌
<img width="834" alt="image" src="https://github.com/user-attachments/assets/dd23996b-08a2-4494-90b7-2d7ece037d20">

위는 H2

이후 driver load할 떄 acceptUrl 메서드를 통해 가능한 url이면 등록함

**H2 acceptUrl**

<img width="868" alt="image" src="https://github.com/user-attachments/assets/87d0e149-2368-415b-8501-3b584900fb74">

**MariaDB acceptURL**
<img width="843" alt="image" src="https://github.com/user-attachments/assets/fb3c365f-f010-4c2a-9ceb-f8df686e7099">
이제 getConnection하면

매번 getConnection 호출할 때마다 순회하면서 connect 가능한 driver를 찾아서 등록함

<img width="876" alt="image" src="https://github.com/user-attachments/assets/00f23b73-12f1-4594-81d5-bde90f2d48b1">
DriverInfo의 driver에 있는 connect를 통해 Connection을 가져옴

<img width="864" alt="image" src="https://github.com/user-attachments/assets/0dc97761-bebc-436c-9238-a7b0498f3485">


위는 MariaDB의 connect인데, 특이하게 내부적으로 connection Pool이 구현돼있는듯, hikariCP를 사용하지 않는 것 같음 + MariaDB Connector/J라는 걸 사용한다고 함

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/527266c4-fc0e-441c-b5d4-4dfffee7ed57/9487dd05-711d-41d2-8247-7a33a184a90c/Untitled.png)

H2에서는 기본 연결, 특정 연결을 사용하는 경우 차이가 있는 것 같음

**기본 연결 (`DEFAULT_URL`)**은 간단한 개발 및 테스트 작업을 위한 DB 연결임

## Connection

### H2
<img width="894" alt="image" src="https://github.com/user-attachments/assets/90914e21-aa0f-42a3-9bac-49aa287bd9f4">

JdbcConnection이라는 구현체를 사용하고 있는데, TraceObject라는추상클래스를 구현하고 있음

### MariaDB
<img width="873" alt="image" src="https://github.com/user-attachments/assets/ed401c41-3161-4781-876c-d74808f7cf39">

<img width="834" alt="image" src="https://github.com/user-attachments/assets/ae1cb70d-7115-4c66-a988-51943d3b682a">

특이하게 MariaDbPoolConnection을 사용 중, (hicariCP 쓰는 거 아니었나..?)

이제 Connection에서 prepareStatement를 통해 쿼리를 실행함

**사용 예시**

<img width="860" alt="image" src="https://github.com/user-attachments/assets/577cbf8f-40a4-4a65-9ffe-b15d087f3ab3">
이렇게 사용할텐데, 

<img width="884" alt="image" src="https://github.com/user-attachments/assets/288b0129-9584-48bd-9c9a-0bd655317088">
prepareStatement에서는 어떤 일을 하냐면

뭐 대충 PreParedStatement에 id를 만들어서

**`JdbcPreparedStatement`**를 만들어서 반환함

**`PreparedStatement`**는 각 DB vendor별로 구현체가 있는데, 

H2에서는 **`JdbcPreparedStatement`**를 사용하는 듯

### PreparedStatement는?

다시 dao만들어둔 걸 살펴보면

<img width="866" alt="image" src="https://github.com/user-attachments/assets/57425100-f136-45ee-88c9-e0fafd15946e">

<img width="855" alt="image" src="https://github.com/user-attachments/assets/76298948-f8ae-432d-82ed-5cbc4e01e109">
pstmt에서 set을 막 하고, pstmt에서 executeQuery나 getGeneratedKeys를 통해 쿼리를 실행하는 것 같음

<img width="854" alt="image" src="https://github.com/user-attachments/assets/763d1479-cc2f-4cce-a262-ca7310336b00">
<img width="859" alt="image" src="https://github.com/user-attachments/assets/b6c4b6ca-7bf0-4098-a02d-71ebb9ed89f7">
`setLong`

의 command.getParameter가 나오는데

setLong에서

ValueBigint.get(x)에서 뭔가를 진행하면 long 타입에 해당하는 Value라는 게 나오는 듯

매개변수 목록에서 해당 인덱스에 있는 **`ParameterInterface`** 객체를 뱉는데, 

ParameterInterface 배열에, 파라미터를 하나씩 setting하는 방식으로 수행되는 듯

### H2의 ParameterInterface의 구현체는?

### CommandContainer

를 보기 전에

JdbcConnection에서 **`prepareCommand`**

주어진 쿼리를 검색하고, 해당 쿼리를 실행하기 위한 **`Command`** 객체를 만듦

---

Connection

conn.prepareStatement(sql)

PreparedStatement 생성자

command = conn.prepareCommand(sql)

SessionLocal(sql)

prepareLocal(sql) - (로컬 세션에서 실행하기 위한 Command 객체 생성)

캐시 확인

new Parser(this) - SQL쿼리 파싱 및 Command 생성

parser.prepareCommand(sql)

parse(sql, null) 로 Prepared 객체 생성

파싱 후 문법 체크

p.prepare();

반환

PreparedStatement (JdbcPreparedStatement)

pstmt.setLong

`*ValueBigint*`(long 타입을 나타내는 무언가)

setParameter(parameterIndex, Value)

`*ParameterInterface*`

pstmt.executeQuery

command.executeQuery를 통해 result받아옴

내부의 query(maxrows) 호출

prepared.query 호출

특정 구현체의 query가 호출됨

ResultInterface 반환

원격 h2일 경우에는 ResultRemote에서 transfer에 쓰고, sesion.done(transfer)내부에서 transfer.flush하는 과정으로 쿼리가 실행됨