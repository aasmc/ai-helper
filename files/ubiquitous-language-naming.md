# Имена из единого языка предметной области

## Правило
Классы, методы и переменные называются терминами предметной области, принятыми командой и спецификациями (RFC 6749, OpenID Connect Core): client, authorization code, redirect URI, scope, consent, grant, claims, ID token. Безликие имена (`Manager`, `Helper`, `Data`, `Info`, `process`, `handle` без уточнения) не используются (E. Evans, DDD).

## ✅ Правильно
```java
public final class AuthorizationCode { ... }
public record RedirectUri(URI value) { ... }
public final class ConsentGrant { ... }

interface TokenIssuer {
    IdToken issueIdToken(AuthenticatedUser user, ClientId audience, Nonce nonce);
}

void revokeRefreshToken(RefreshTokenHash hash) { ... }
```

## ❌ Неправильно
```java
public class DataManager { ... }
public class TokenHelper { ... }
public class UserInfoData2 { ... }

void processData(Map<String, Object> data) { ... }
void doWork(String s1, String s2) { ... }
```
