## 서비스

- 도서관 관리 시스템. 
  - 도서, 회원, 대출 기록, 반납 기록 등을 관리

### 주요 기능

- 회원 관리
- 도서 관리
- 대출 관리
- 반납 관리
- 검색 기능

## ERD

### 1차 ERD
```mermaid
erDiagram
    MEMBERS {
        int MemberID PK
        string Name
        string Address
        string PhoneNumber
        string Email
        date createdAt
        date updatedAt
        data deletedAt
    }

    BOOKS {
        int BookID PK
        string Title
        string Author
        string Publisher
        date PublishDate
        string ISBN
        string Category
    }

    LOANS {
        int LoanID PK
        int MemberID FK
        int BookID FK 
        date LoanDate
        date DueDate
        date ReturnDate
    }

    RETURNS {
        int ReturnID PK
        int LoanID FK
        date ReturnDate
        boolean Overdue
        float Fine
    }

    MEMBERS ||--o{ LOANS : "has"
    BOOKS ||--o{ LOANS : "has"
    LOANS ||--o{ RETURNS : "has"
```

- `MEMBERS`: 사용자 정보를 저장하는 ERD
- `BOOKS`: 책 정보를 저장하는 ERD
- `LOANS`: 대출 정보를 저장하는 ERD
- `RETURNS`: 반납 정보를 저장하는 ERD

### 정규화 적용하기
```mermaid
erDiagram
    MEMBERS {
        int MemberID PK
        string Name
        string Address
        string PhoneNumber
        string Email
        date createdAt
        date updatedAt
        data deletedAt
    }

    BOOKS_INFO {
        string ISBN PK
        string Title
        string Author
        string Publisher
        date PublishDate
    }

    BOOKS {
        int BookID PK
        string ISBN FK
        string Category
    }

    LOANS {
        int LoanID PK
        int MemberID FK
        int BookID FK
        date LoanDate
        date DueDate
        date ReturnDate
    }

    RETURNS {
        int ReturnID PK
        int LoanID FK
        date ReturnDate
        boolean Overdue
        float Fine
    }

    MEMBERS ||--o{ LOANS : "has"
    BOOKS ||--o{ LOANS : "has"
    LOANS ||--o{ RETURNS : "has"
    BOOKS_INFO ||--o{ BOOKS : "has"
```

- `BOOKS`에서 ISBN 기반 책 정보만을 저장하는 `BOOKS_INFO` 분리