## MySQL 에 300만 건의 데이터 넣기

### Procedure 로 넣기

auto commit insert를 300만 번을 반복하는 procedure 를 작성하고 돌렸습니다.
다만 5분 정도에 6천 개 정도밖에 들어가지 않았습니다.

### CSV 로 넣기

```sql
LOAD DATA INFILE '/path/to/data.csv'
INTO TABLE your_table
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
IGNORE 1 LINES;
```

미리 insert 할 데이터들을 파일로 만들어 놓고 해당 파일을 통째로 insert 로 했을 때 7분 정도에 300만 건의 데이터가 들어갔습니다.
어떤 차이가 있을까요?

### 차이점
데이터를 한 건 식 넣으면서 이를 반복하면, 하나 넣을 때마다 unique 조건을 체크하고 디스크에 기록해야 합니다.
하지만 csv 파일로 넣으면 데이터를 한 번에 읽고 MySQL 자체적인 최적화를 이용하여 데이터를 넣을 수 있습니다.
Unique 와 같은 제약 조건도 한 번에 한 건 만이 아니라 더 크게 체크할 수 있습니다.

그래서 사실 테이블에 제약 조건이 없으면 프로시저로만 사용한 경우에도 크게 차이가 나지 않을 수도 있습니다.
데이터를 insert 할 때 체크가 필요하지 않기 때문입니다.
