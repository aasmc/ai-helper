# Высокая связность и слабая связанность

## Правило
Внутри модуля собираются элементы, которые меняются вместе (высокая связность). Модули взаимодействуют только через небольшой публичный API и не обращаются к внутренним классам друг друга (слабая связанность) (L. Constantine, E. Yourdon; C. Larman).

## ✅ Правильно
```java
// модуль user: публичный API
public interface UserDirectory {
    Optional<UserSummary> findSummary(UserId userId);
}

// модуль consent зависит только от API
@Service
class ConsentScreenService {
    private final UserDirectory users;

    ConsentScreen build(UserId userId, ClientId clientId) {
        var user = users.findSummary(userId).orElseThrow();
        ...
    }
}
```

## ❌ Неправильно
```java
// модуль consent напрямую использует внутренности модуля user
import com.example.auth.user.internal.UserJdbcRepository;
import com.example.auth.user.internal.UserRow;

@Service
class ConsentScreenService {
    private final UserJdbcRepository userRepository;   // изменение таблицы user ломает consent

    ConsentScreen build(UserId userId, ClientId clientId) {
        UserRow row = userRepository.findRawById(userId.value());
        ...
    }
}
```
