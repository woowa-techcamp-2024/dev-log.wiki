# 👻 들어가며


# 🥳 경험한 내용

### 페이지네이션

### 인덱스
```sql
| article | CREATE TABLE `article` (
  `article_id` bigint NOT NULL AUTO_INCREMENT,
  `writer_id` varchar(255) DEFAULT NULL,
  `title` varchar(255) DEFAULT NULL,
  `contents` text,
  `create_at` timestamp NULL DEFAULT NULL,
  `modified_at` timestamp NULL DEFAULT NULL,
  `is_deleted` tinyint NOT NULL DEFAULT '0',
  PRIMARY KEY (`article_id`)
) ENGINE=InnoDB AUTO_INCREMENT=500056 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci |
```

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

# 😎 마치며