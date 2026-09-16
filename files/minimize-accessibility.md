# Минимальная видимость

## Правило
Каждому классу и члену назначается минимально возможный уровень доступа. Публичными делаются только контракты, реализации (в том числе Spring-бины) остаются package-private. Поля не бывают публичными, кроме констант (Effective Java, Item 15).

## ✅ Правильно
```java
public interface TokenRevocation {
    void revoke(TokenId tokenId);
}

@Service
class DefaultTokenRevocation implements TokenRevocation {   // видна только внутри пакета
    private final TokenRepository tokens;

    DefaultTokenRevocation(TokenRepository tokens) {
        this.tokens = tokens;
    }

    @Override
    public void revoke(TokenId tokenId) {
        tokens.markRevoked(tokenId);
    }
}
```

## ❌ Неправильно
```java
@Service
public class DefaultTokenRevocation {
    public TokenRepository tokens;                 // публичное изменяемое поле

    public void revoke(TokenId tokenId) { markRevoked(tokenId); }

    public void markRevoked(TokenId tokenId) { ... } // внутренняя деталь стала частью API
}
```
