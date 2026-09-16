# Enum вместо int- и String-констант

## Правило
Фиксированные наборы значений объявляются через `enum`, а связанное поведение и внешнее представление хранятся в самом `enum`. В БД и сообщениях сохраняется имя или явное значение, но не `ordinal()`. Для наборов и отображений используются `EnumSet` и `EnumMap` (Effective Java, Items 34–37).

## ✅ Правильно
```java
public enum GrantType {
    AUTHORIZATION_CODE("authorization_code"),
    REFRESH_TOKEN("refresh_token"),
    CLIENT_CREDENTIALS("client_credentials");

    private final String value;

    GrantType(String value) {
        this.value = value;
    }

    public String value() {
        return value;
    }

    public static GrantType fromValue(String value) {
        for (GrantType type : values()) {
            if (type.value.equals(value)) {
                return type;
            }
        }
        throw new UnsupportedGrantTypeException(value);
    }
}

Set<GrantType> allowed = EnumSet.of(GrantType.AUTHORIZATION_CODE, GrantType.REFRESH_TOKEN);
```

## ❌ Неправильно
```java
public static final int GRANT_AUTHORIZATION_CODE = 1;
public static final int GRANT_REFRESH_TOKEN = 2;

void issue(int grantType) { ... }          // допускает issue(42)

jdbcClient.sql("INSERT INTO client_grant (grant_type) VALUES (:type)")
        .param("type", grantType.ordinal())   // порядок констант изменится — данные испортятся
        .update();
```
