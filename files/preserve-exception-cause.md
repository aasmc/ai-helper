# Сохранение причины при оборачивании исключения

## Правило
Исключение нижнего уровня транслируется в исключение уровня абстракции вызывающего кода, а исходное передаётся как `cause`. Сообщение без причины теряет stack trace, а проброс `SQLException` или исключений HTTP-клиента из сервиса раскрывает детали реализации (Effective Java, Item 73).

## ✅ Правильно
```java
public class UserDirectoryUnavailableException extends RuntimeException {
    public UserDirectoryUnavailableException(String message, Throwable cause) {
        super(message, cause);
    }
}

public UserProfile loadProfile(UserId userId) {
    try {
        return profileClient.fetch(userId.value());
    } catch (RestClientException e) {
        throw new UserDirectoryUnavailableException("Профиль пользователя недоступен", e);
    }
}
```

## ❌ Неправильно
```java
public UserProfile loadProfile(UserId userId) {
    try {
        return profileClient.fetch(userId.value());
    } catch (RestClientException e) {
        throw new UserDirectoryUnavailableException(e.getMessage());   // причина и stack trace потеряны
    }
}

public UserProfile loadProfile(UserId userId) throws SQLException { ... }  // деталь реализации в API сервиса
```
