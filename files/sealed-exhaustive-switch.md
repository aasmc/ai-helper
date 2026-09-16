# Sealed-иерархии и исчерпывающий switch

## Правило
Закрытое множество вариантов моделируется `sealed`-иерархией, а обработка выполняется `switch` с pattern matching без `default`. Тогда компилятор проверяет полноту, и добавление нового варианта даёт ошибку компиляции во всех местах обработки.

## ✅ Правильно
```java
public sealed interface AuthResult {
    record Success(String userId) implements AuthResult {}
    record Failure(String reason) implements AuthResult {}
    record MfaRequired(String challengeId) implements AuthResult {}
}

String nextStep = switch (result) {
    case AuthResult.Success(var userId)          -> startSession(userId);
    case AuthResult.Failure(var reason)          -> rejectLogin(reason);
    case AuthResult.MfaRequired(var challengeId) -> requestOtp(challengeId);
};   // default не нужен: полноту проверяет компилятор
```

## ❌ Неправильно
```java
public interface AuthResult {}                     // открытая иерархия

String nextStep;
if (result instanceof Success s) {
    nextStep = startSession(s.userId());
} else if (result instanceof Failure f) {
    nextStep = rejectLogin(f.reason());
} else {
    nextStep = "unknown";                          // новый вариант молча попадёт сюда
}

// то же самое делает `default ->` в switch по sealed-типу
```
