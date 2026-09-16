# SOLID: принцип инверсии зависимостей (DIP)

## Правило
Модули верхнего уровня (бизнес-логика) не зависят от модулей нижнего уровня (конкретные библиотеки, клиенты, хранилища): оба зависят от абстракций. Абстракция принадлежит бизнес-логике и формулируется в её терминах (R. Martin).

## ✅ Правильно
```java
// абстракция в терминах домена
public interface TokenSigner {
    SignedToken sign(TokenClaims claims);
}

@Service
class IdTokenIssuer {
    private final TokenSigner signer;           // не знает, какая библиотека и какой ключ используются

    IdTokenIssuer(TokenSigner signer) {
        this.signer = signer;
    }
}

// реализация в инфраструктуре
@Component
class JwsTokenSigner implements TokenSigner { ... }
```

## ❌ Неправильно
```java
@Service
class IdTokenIssuer {
    private final RSAPrivateKey key;

    SignedToken issue(User user) {
        // бизнес-логика напрямую зависит от конкретной JWT-библиотеки,
        // формата ключа и алгоритма подписи
        var jws = new ConcreteJwtLibraryBuilder().rsa256(key).claim("sub", user.id()).build();
        return new SignedToken(jws);
    }
}
```
