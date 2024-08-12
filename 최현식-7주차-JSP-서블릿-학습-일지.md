# 👻 들어가며
3주간 진행한 JSP 서블릿 미션을 완료했습니다. 사용자 관리, 질문 게시판, 댓글 작성 기능을 제공하는 간단한 웹 애플리케이션이였지만 많은 것을 경험해 볼 수 있었습니다.


<br/>

# 🥳 경험한 내용

### Tomcat Servlet 프로젝트 구조 잡기

![image](https://github.com/user-attachments/assets/e9341914-2af4-437f-a4bb-9184c417b68e)

- 고민점: 서블릿의 의존성 관리를 어떻게 할 것인가 (Servlet Init 메서드를 통해 관리가 가능하나 실수할 여지가 있음) 
- 해결 방법: ApplicationContextListener를 활용해 데이터베이스 연결과 서비스 객체들을 서블릿 초기화 시점에 주입하여, 의존성 문제를 해결했습니다.
- 결과: Servlet에 Final Field를 두고 생성자를 통해 주입 받을 수 있게 되었습니다. 
- 추가 고민점: 컨텍스트 리스너가 동작하는 시점에 모든 Servlet 및 연관객체들이 생성되어 초기화 시간이 길어지지만, 현재 규모에서 고민할 사항은 아니라고 생각했습니다.

![image](https://github.com/user-attachments/assets/46c0c37b-6bce-4b4c-b019-81e03967d2e7)


<br/>

### 서비스 레이어 분리
- 고민점: 시스템의 확장성과 유지보수성을 어떻게 보장할 것인가에 대한 고민이 있었습니다. 
- 해결 방법: 서비스 레이어를 도입하고, 각 서블릿 간에 중복된 로직을 제거하여 코드의 재사용성을 높였습니다. 또한, 서비스 객체를 주입받아 처리함으로써 기능 확장 시 최소한의 수정만으로 시스템을 확장할 수 있도록 설계했습니다.
- 서비스 레이어를 생성하고 이를 호출하게 함으로써 코드의 재사용성과 유지보수성을 향상시켰습니다. 
- 비즈니스 로직은 Servlet과 분리된 서비스 레이어에 위치하며, 테스트가 용이해졌습니다.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/15f5640a-3051-40a9-a270-52947efa9080">


![image](https://github.com/user-attachments/assets/051057d1-cec9-4671-88a9-b2fa1d3a9487)


<br/>

### 인덱스 추가를 통한 조회 성능 개선

- 고민점: 게시글 목록 및 상세페이지를 조회할 때 데이터베이스의 성능이 병목이 될 가능성이 있었습니다. 특히, 50만건의 더미 게시글을 생성한 이후 눈에 띄게 조회 속도가 느려졌습니다. 
- 해결 방법: ArticleId에 인덱스를 적용하여, 데이터베이스에서 게시글을 조회하는 쿼리의 성능을 크게 향상시켰습니다. 
- 조회 성능 향상: 인덱스를 적용함으로써, 50만개의 게시글 중에서 특정 범위의 게시글을 빠르게 가져올 수 있고, 상세페이지 조회 시에도 해당 게시글과 댓글을 빠르게 검색할 수 있었습니다.

```sql
| comment | CREATE TABLE `comment` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `article_id` bigint NOT NULL,
  `writer_id` varchar(255) DEFAULT NULL,
  `contents` varchar(255) DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `is_deleted` tinyint NOT NULL DEFAULT '0',
  PRIMARY KEY (`id`),
  KEY `comment_article_id_index` (`article_id` DESC)
) ENGINE=InnoDB AUTO_INCREMENT=2499921 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
```

<br/>

### 페이지네이션 (offset기반 vs cursor기반)


<br/>

# 😎 마치며
처음에는 뭐하러 이런 옛날 기술을 경험해야하는지에 대한 의문이 많았는데 직접 겪어보고 나니 많은 것을 배울 수 있었습니다. 특히 스프링MVC에서 기본적으로 Tomcat Servlet을 사용하기 때문에 이후에 스프링을 사용할 때 많은 도움이 될 것 같습니다.


