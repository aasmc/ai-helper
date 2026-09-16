# Типизированные @ConfigurationProperties

## Правило
Настройки приложения группируются в типизированные `@ConfigurationProperties` (предпочтительно `record`) с валидацией через `@Validated` (нужен `spring-boot-starter-validation`). Некорректная конфигурация должна ронять приложение при старте. Разрозненные `@Value` со строковыми ключами не используются. Длительности задаются типом `Duration` (`10m`, `30d`).

## ✅ Правильно
```java
@Validated
@ConfigurationProperties(prefix = "auth.token")
public record TokenProperties(
        @NotNull Duration accessTokenTtl,
        @NotNull Duration refreshTokenTtl,
        @NotBlank String issuer) {
}

@SpringBootApplication
@ConfigurationPropertiesScan
class AuthApplication { }
```
```yaml
auth:
  token:
    access-token-ttl: 10m
    refresh-token-ttl: 30d
    issuer: https://id.example.com
```

## ❌ Неправильно
```java
@Service
class TokenIssuer {
    @Value("${auth.token.access-ttl-seconds:600}")
    private long accessTtl;            // единицы измерения неявные, нет валидации

    @Value("${auth.token.issuer}")
    private String issuer;             // тот же ключ продублирован в других классах
}
```
