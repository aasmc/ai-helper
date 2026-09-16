# Правила для утилитных классов

## Правило
Утилитный класс объявляется `final`, имеет приватный конструктор, бросающий `AssertionError`, и содержит только статические методы без изменяемого состояния. Он не регистрируется как Spring-бин. Если логика естественно принадлежит доменному типу, она размещается в этом типе, а не в утилите (Effective Java, Item 4).

## ✅ Правильно
```java
public final class ScopeStrings {

    private ScopeStrings() {
        throw new AssertionError("Утилитный класс не инстанцируется");
    }

    // RFC 6749, п. 3.3: значения scope разделены пробелами
    public static Set<String> split(String raw) {
        return Arrays.stream(raw.split(" "))
                .filter(value -> !value.isEmpty())
                .collect(Collectors.toUnmodifiableSet());
    }
}
```

## ❌ Неправильно
```java
@Component
public class ScopeUtils {                                     // бин со статическими методами
    public static Map<String, Set<String>> cache = new HashMap<>();   // изменяемое общее состояние

    public ScopeUtils() { }                                   // можно создать экземпляр

    public static Set<String> split(String raw) {
        return cache.computeIfAbsent(raw, r -> Set.of(r.split(" ")));
        // HashMap не потокобезопасен; Set.of падает на повторяющихся значениях
    }
}
```
