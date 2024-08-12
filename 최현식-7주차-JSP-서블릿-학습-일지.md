# 👻 들어가며


# 🥳 경험한 내용

### 페이지네이션 (offset기반 vs cursor기반)

### 50만건 데이터 넣기

### 인덱스 추가를 통한 조회 성능 개선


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

### 정규화 수업

# 😎 마치며