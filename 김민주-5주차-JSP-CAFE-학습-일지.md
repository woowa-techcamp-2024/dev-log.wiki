# 리뷰 때 배운 것
jsp는 로딩할 때 동적으로 컴파일됨
컴파일 결과된 결과로

output에 직접 하드코딩된 out.write html이 들어가고

기본 객체들이 jsp 컴파일돼서 들어가있는데, 이 부분이 신기함

아마 request response에 따라 재활용될 거 같음, 그 때 컴파일돼서 클래스로딩되는 거 같음

(추가) request, response 상위 패키지 명 payload로 나중에 써먹어도 좋을듯?

tomcat에서 sql 실행 이런 게 있다??? 댓글 링크 찾아보기

jsp파일은 WEB-INF 아래에 두는 게 맞는듯, 의도한 페이지만 서블릿 등록하고 forwarding할 수 있게 하는 게 맞을듯?

## DB관련 키워드
- idx_user_money 인덱스
explain 쿼리
explain format=tree 쿼리
explain format=json 쿼리
explain analyze 쿼리

- selectivity 전체 데이터의 대부분이 조건에 포함되면 인덱스를 타는게, Full Table Scan에 비해 비효율적일 수 있음
100만개 money에서 
money >100이면 90만개니깐 그냥 Full Scan
moeny < 100이면 Index 타는게 더 빠름

## Context
톰캣에서 웹 어플리케이션의 루트 경로를 설정할 수 있는 거임

setPath /myapp을 하면 

[`[localhost:8080/myapp](http://localhost:8080/myapp)`](http://localhost:8080/myapp) 경로 ~~

톰캣 내 어플리케이션을 관리할 수 있는거임

**도큐먼트 베이스 설정**

`Document`는 애플리케이션의 도큐먼트 베이스(웹 콘텐츠의 루트 디렉토리)를 설정

위 디렉토리는 JSP 파일, HTML 파일, CSS, js 등 정적 파일을 포함


