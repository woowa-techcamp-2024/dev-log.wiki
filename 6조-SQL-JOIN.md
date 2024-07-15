# [4주차] 07/15 월 - MySQL 설치 & SQL JOIN 학습

# Ubunut에 MySQL 설치

```bash
$ sudo apt update # 서버 패키지 인덱스 업데이트
$ sudo apt install mysql-server # mysql 8.0.37 설치
$ sudo systemctl start mysql.service # 실행
```

![image](https://github.com/user-attachments/assets/839d3457-971c-4949-9dd4-37187ac527b4)

## Ubunut MySQL 기본 계정

`/etc/mysql/debian.cnf` 파일에 Debian 기반 Linux의 MySQL 기본 자격 증명이 저장

```bash
$ sudo cat /etc/mysql/debian.cnf
```

![image](https://github.com/user-attachments/assets/2dc6856d-cc4e-491a-928e-d3548626d59e)


아래 커맨드를 사용해 해당 자격 증명으로 접속

```bash
$ sudo mysql --defaults-file=/etc/mysql/debian.cnf
```

root 계정의 암호를 설정하거나 새로운 계정 생성하기

```sql
mysql> ALTER user 'root'@'localhost' IDENTIFIED BY 'password';
mysql> FLUSH PRIVILEGES;
```

아래 커맨드로 접속!

```bash
$ mysql -u root -p # Enter 입력 후 password 입력 및 Enter
```

## Join

> **두 릴레이션(테이블)의 공통 속성을 기준으로 속성 값이 같은 튜플(레코드)를 결합하는 연산**
> 

**[ JOIN 종류 ]**

1. inner join
    1. 교집합
2. outer join
    1. 합집합
3. left outer join
    1. 왼쪽 기준 outer join
4. right outer join
    1. 오른쪽 기준 outer join

## 조인 수행 구현 방식(InnoDB 기준)

### nested loop join

> **중첩  반복문을 수행하는 알고리즘**
> 
- 기준이 되는 테이블을 driving table이라고 하는데, 이걸 기준으로 다른 테이블(driven table)에 대해 조건이 맞는지 확인한다.
- 두 테이블의 레코드 수의 곱(A*B) 만큼 연산이 발생하니 이를 줄이기 위해 driving table의 레코드 수가 작아야 하고 driven table의 비교하는 컬럼에는 인덱스가 있어야 효율적이다.
    - 옵티마이저가 이를 판단하여 처리함
- 반복문을 도는 것과 같기 때문에 임시 테이블은 생성되지 않지만 레코드의 수가 크면 당연히 수행 시간이 오래 걸린다.
    - 하지만 임시 테이블이 생성되지 않고, pk를 기준으로 조인한다면 캐시 효과도 볼 수 있어 오히려 더 빠를 수도 있다.
    - 인덱스 기준으로 조회하게 된다면 random access가 발생하여 생각보다 느릴 수 있다.

```java
for each row in t1 matching range {
  for each row in t2 matching reference key {
    for each row in t3 {
      if row satisfies join conditions, send to client
    }
  }
}
```

### sort merge join

![image](https://github.com/user-attachments/assets/905f6615-641c-4a20-9fd7-2adc0631bc83)


https://ohksj77.tistory.com/245

> **먼저 정렬하여 병합하는 알고리즘으로 조인 컬럼을 기준으로 정렬 후 조인을 수행**
> 
1. driving table에서 조건에 만족하는 레코드를 찾아서 정렬한다.
2. driving table의 조인 키를 기준으로 정렬한다
3. 1~2의 작업을 driving table의 조건을 만족하는 모든 행에 대해 반복 수행한다
4. driven table에서 주어진 조건을 만족하는 행을 찾는다
5. driven table의 조인 키를 기준으로 정렬 작업을 수행한다
6. 4~5번의 작업을 driven table의 조건을 만족하는 모든 행에 대해 반복 수행한다.
- 정리하자면 테이블 A를 조건에 따라 정렬, 테이블 B도 조건에 따라 정렬 후 이를 합쳐서 가져오는 연산이다.
- 정렬을 한 후에 비교를 진행하기 때문에 임시테이블이 생성된다. 주의가 필요하다.

### hash join

![image](https://github.com/user-attachments/assets/f951dbe3-98d6-450f-907b-4131ff878ca3)


https://ohksj77.tistory.com/245

> **해시 함수로 조인하는 방법**
> 
- 해시 함수를 수행해서 동일한 해시 값을 가지는 레코드 중 실제 값이 같은지를 비교하며 조인을 수행한다.
1. driving table에서 주어진 조건을 만족하는 행을 찾는다
2. driving table의 조인 키를 기준으로 해시 함수를 적용하여 해시 테이블을 생성한다. 이때 조인 컬럼과 select 절에서 필요로 하는 컬럼도 함께 저장된다.
3. 1~2번 작업을 driving table의 조건을 만족하는 모든 행에 대해 반복 수행한다
4. driven table에서 주어진 조건을 만족하는 행을 찾는다
5. driven table의 조인키를 기준으로 해시 함수를 적용하여 해당 버킷을 찾는다.
6. 조인에 성공하면 추출 버퍼에 넣고, 4~5번 작업을 driven table의 조건을 만족하는 모든 레코드에 대해 반복한다.
- 요약하자면 driving table로 해시 테이블을 생성하고, driven table에도 같은 조건을 사용하니 해시 테이블에 값이 있는지 확인 후 추출 버퍼에 추가하는 방식
- 동작 방식을 보면 알겠지만 임시 테이블이 필요하므로 주의가 필요하다. 보다 나은 성능을 위해서는 Driving table의 레코드 수가 적어야 임시 테이블의 크기도 작아진다.
- https://vladmihalcea.com/hash-join-algorithm/ ← 한번씩 읽어보세용 ^^

## 조인 수행 방식 힌트

- https://dev.mysql.com/doc/refman/8.4/en/optimizer-hints.html
- 정확하게 어떤 수행 방식을 사용하라고 정할 수는 없지만, 인덱스 힌트처럼 조인도 힌트를 줄 수 있다.
    - optimizer hint
- join fixed order 힌트 생성

```sql
hint_name([@query_block_name])
```

- 다른 join order 힌트 생성

```sql
hint_name([@query_block_name] tbl_name [, tbl_name] ...)
hint_name(tbl_name[@query_block_name] [, tbl_name[@query_block_name]] ...)
```

- 힌트 사용

```sql
SELECT
/*+ JOIN_PREFIX(t2, t5@subq2, t4@subq1)
    JOIN_ORDER(t4@subq1, t3)
    JOIN_SUFFIX(t1) */
COUNT(*) FROM t1 JOIN t2 JOIN t3
           WHERE t1.f1 IN (SELECT /*+ QB_NAME(subq1) */ f1 FROM t4)
             AND t2.f1 IN (SELECT /*+ QB_NAME(subq2) */ f1 FROM t5);
```

## JOIN 최적화

- 인덱스 활용
- pk를 조건으로 활용
- subquery 사용 자제
- left, right outer 조인을 할 때 레코드 수가 적은 것을 기준으로 잡도록 활용

### JOIN 컬럼의 데이터 타입

`JOIN` 컬럼 간의 비교에서 컬럼 주의

- 데이터 타입이 다른 경우(`VARCHAR`와 `CHAR`, `INT`와 `BIGINT` 등은 상관 무)
- 문자 집합이나 콜레이션이 다른 경우
- 부호 존재 여부 (signed와 unsigned)

### OUTER JOIN 주의 사항

MySQL 옵티마이저는 아우터로 조인되는 테이블을 드라이빙 테이블로 절대 선택하지 못 하기 때문에 **풀 스캔이 필요한 테이블을 드라이빙 테이블로 선택하는 문제가 발생할 수 있다.** ⇒ 필요한 데이터와 조인되는 테이블 간 관계를 정확히 파악해 필요한 경우가 아니라면 아우터 조인보다 이너 조인을 사용하자!

아우터로 조인되는 테이블에 대한 조건을 `WHERE` 절에 명시하면 옵티마이저는 `LEFT (OUTER) JOIN`을 `INNER JOIN`으로 변환하여 실행한다. ⇒ 정상적인 `LEFT (OUTER) JOIN`이 수행되도록 하기 위해 `WHERE` 절이 아닌 `ON` 절에 조건을 명시해야 한다.