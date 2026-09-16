# Не игнорировать исключения

## Правило
Пустой `catch` запрещён. Исключение обрабатывается, оборачивается и пробрасывается или (если игнорирование действительно оправдано) явно документируется комментарием с безымянной переменной `_` (Java 22+). `e.printStackTrace()` и возврат `null` вместо ошибки не допускаются (Effective Java, Item 77).

## ✅ Правильно
```java
try {
    consentRepository.save(consent);
} catch (OptimisticLockingFailureException e) {
    throw new ConcurrentConsentUpdateException(consent.id(), e);
}

Duration parseTtlHint(String header) {
    try {
        return Duration.parse(header);
    } catch (DateTimeParseException _) {
        // необязательная подсказка клиента: некорректное значение заменяется значением по умолчанию
        return DEFAULT_TTL;
    }
}
```

## ❌ Неправильно
```java
try {
    consentRepository.save(consent);
} catch (Exception e) {
    // ничего — согласие молча не сохранено
}

try {
    return tokenParser.parse(raw);
} catch (Exception e) {
    e.printStackTrace();   // мимо системы логирования
    return null;           // ошибка превращается в NPE в другом месте
}
```
