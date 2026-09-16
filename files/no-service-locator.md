# Без Service Locator

## Правило
Прикладной код не получает бины через `ApplicationContext.getBean()` или статические «держатели» контекста: это скрывает зависимости и привязывает код к Spring. Зависимости внедряются через конструктор. Для необязательных, ленивых или prototype-зависимостей используется `ObjectProvider<T>`, для набора реализаций — `List<T>` или `Map<String, T>`.

## ✅ Правильно
```java
@Service
class TokenEndpointService {
    private final List<GrantHandler> grantHandlers;
    private final ObjectProvider<TokenAuditSink> auditSink;   // может отсутствовать

    TokenEndpointService(List<GrantHandler> grantHandlers, ObjectProvider<TokenAuditSink> auditSink) {
        this.grantHandlers = grantHandlers;
        this.auditSink = auditSink;
    }

    void audit(TokenIssued event) {
        auditSink.ifAvailable(sink -> sink.write(event));
    }
}
```

## ❌ Неправильно
```java
@Component
class SpringContext implements ApplicationContextAware {
    private static ApplicationContext context;

    public void setApplicationContext(ApplicationContext ctx) { context = ctx; }

    public static <T> T getBean(Class<T> type) { return context.getBean(type); }
}

class TokenEndpointService {
    TokenResponse handle(TokenRequest request) {
        var issuer = SpringContext.getBean(TokenIssuer.class);   // скрытая зависимость
        return issuer.issue(request);
    }
}
```
