# Доменная модель без фреймворков

## Правило
Классы доменной модели не зависят от Spring, Spring Data, Kafka, Jackson и Servlet/HTTP API: в них нет `@Component`, `@Table`, `@JsonProperty`, `KafkaTemplate`, `HttpServletRequest`. Отображение на таблицы и форматы выполняется в адаптерах. Аннотации вроде `@Transactional` допустимы в прикладном слое, но не в домене.

## ✅ Правильно
```java
// domain
public final class AuthorizationCode {
    private final CodeHash hash;
    private final ClientId clientId;
    private final Instant expiresAt;
    // чистая Java: конструктор, инварианты, поведение
}

// adapter.persistence
@Table("authorization_code")
record AuthorizationCodeRow(@Id String hash, String clientId, Instant expiresAt) {
    AuthorizationCode toDomain() { ... }
    static AuthorizationCodeRow fromDomain(AuthorizationCode code) { ... }
}
```

## ❌ Неправильно
```java
@Table("authorization_code")
@JsonIgnoreProperties(ignoreUnknown = true)
public class AuthorizationCode {
    @Id private String hash;
    @JsonProperty("client_id") private String clientId;
    @Autowired private transient KafkaTemplate<String, Object> kafka;   // инфраструктура в домене

    public void redeem(HttpServletRequest request) { ... }             // HTTP в домене
}
```
