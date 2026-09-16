# KISS: простейшее работающее решение

## Правило
Из решений, выполняющих требования, выбирается самое простое и понятное. Рефлексия, собственные DSL, движки правил и метапрограммирование применяются только тогда, когда простое решение действительно не справляется.

## ✅ Правильно
```java
public boolean isAllowed(Set<Scope> requested) {
    return allowedScopes.containsAll(requested);
}
```

## ❌ Неправильно
```java
public boolean isAllowed(Set<Scope> requested) {
    // собственный движок правил для проверки вхождения множеств
    var context = new RuleContext(Map.of("allowed", allowedScopes, "requested", requested));
    return ruleEngine
            .compile("FOR_ALL(requested, s -> CONTAINS(allowed, s))")
            .evaluate(context)
            .asBoolean();
}
```
