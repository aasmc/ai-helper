# DRY: правило трёх

## Правило
Общая абстракция выделяется, когда один и тот же код повторяется в третий раз и повторы действительно выражают одно знание. Код, похожий случайно (одинаковый сейчас, но меняющийся по разным причинам), не объединяется: дублирование дешевле неправильной абстракции (M. Fowler, «Refactoring»; S. Metz).

## ✅ Правильно
```java
// два похожих ограничения относятся к разным понятиям и развиваются независимо
public record ClientName(String value) {
    public ClientName {
        if (value.isBlank() || value.length() > 100) throw new IllegalArgumentException("client name");
    }
}

public record DisplayName(String value) {
    public DisplayName {
        if (value.isBlank() || value.length() > 100) throw new IllegalArgumentException("display name");
    }
}
```

## ❌ Неправильно
```java
// «универсальный» валидатор, объединивший случайно похожие правила
class NameValidator {
    void validate(String value, boolean isClient, boolean allowEmoji, boolean legacyMode) {
        // каждое новое требование к одному из имён добавляет флаг и ветку
    }
}
```
