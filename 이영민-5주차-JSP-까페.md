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

