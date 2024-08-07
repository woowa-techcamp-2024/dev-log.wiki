# 정리
적당한 서블릿 프로젝트를 만들었습니다!

<img width="1401" alt="image" src="https://github.com/user-attachments/assets/5f0a6279-aa75-4ce7-973e-bdc5cd8924f0">

# 경험한 것들




### JDBC 의존될 때 테스트 하기 (H2 이용)
- 데이터베이스 클린업

### Soft Deletion 구현

### 사용자 스크립트 실행 방지

### 인가를 어디서 확인하는 것이 좋을까? (각 Servlet vs Filter)

현재 외부에서 확인한 Session의 User 정보를 Service.update로 넘긴다.
이후 Service에서 권한이 있는 유저인지 확인하는  방법을 따르고 있다.

넓은 의미에 인가(Role 같은)라면 Filter에서 처리해 줄 수 있을 것 같지만, 현재의 인가는 사용자 개개인 검증이라는 작은 의미를 가진다. 

```java
// 인증 확인  
final HttpSession session = request.getSession(false);  
final User sessionUser = (User) session.getAttribute("user");  
if (sessionUser == null) {  
    throw new LoginRequiredException("로그인이 필요한 작업입니다.");  
}  
  
// 동작  
Article article = new Article(articleId, sessionUser.getUserId(), title, contents);  
articleService.update(article, sessionUser.getUserId());
```

현재의 경우 아래 메서드를 보고 파라미터로 오는 userId를 무엇이라고 추측할 수 있을까?
```java
// Service
public void update(Article article, String userId) {  
    Optional<Article> foundArticle = articleDao.findByArticleId(article.getId());  
    if (!foundArticle.isPresent()) {  
        throw new IllegalArgumentException("존재하지 않는 게시글입니다.");  
    }  
    if (!foundArticle.get().getWriter().equals(userId)) {  
        throw new AuthorizationException("유저 정보가 일치하지 않습니다.");  
    }  
  
    articleDao.update(article);  
}
```

### Servlet을 처음에 모두 생성해도 괜찮을까?



# 마무리

