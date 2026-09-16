# SOLID: принцип разделения интерфейсов (ISP)

## Правило
Клиенты не должны зависеть от методов, которые не используют. Вместо одного «толстого» интерфейса объявляются узкие интерфейсы под роль каждого клиента; одна реализация может реализовать несколько из них (R. Martin).

## ✅ Правильно
```java
interface TokenLookup {
    Optional<TokenInfo> findActive(TokenHash hash);
}

interface TokenRevocation {
    void revoke(TokenHash hash);
    void revokeAllForUser(UserId userId);
}

class JdbcTokenStore implements TokenLookup, TokenRevocation { ... }

@Service
class IntrospectionService {
    private final TokenLookup tokens;           // зависит только от чтения
}
```

## ❌ Неправильно
```java
interface TokenStore {
    Optional<TokenInfo> findActive(TokenHash hash);
    void save(Token token);
    void revoke(TokenHash hash);
    void revokeAllForUser(UserId userId);
    void purgeExpired();
    Statistics statistics();
    void exportToArchive(Path target);
}

@Service
class IntrospectionService {
    private final TokenStore tokens;            // получает доступ к удалению и архивированию
}
```
