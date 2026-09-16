# Программирование через интерфейсы

## Правило
Переменные, поля, параметры и возвращаемые значения объявляются через интерфейсы (`List`, `Set`, `Map`, `SequencedMap`), а не через классы реализации. Конкретный класс упоминается только при создании объекта. Если важен порядок элементов, используется интерфейс, выражающий это свойство (`SequencedCollection`, `SequencedMap`, Java 21) (Effective Java, Item 64).

## ✅ Правильно
```java
private final Map<ClientId, Client> cache = new ConcurrentHashMap<>();

public List<Scope> requestedScopes() {
    List<Scope> result = new ArrayList<>();
    ...
    return result;
}

public SequencedMap<String, String> orderedClaims() {   // порядок — часть контракта
    return new LinkedHashMap<>(claims);
}
```

## ❌ Неправильно
```java
private final ConcurrentHashMap<ClientId, Client> cache = new ConcurrentHashMap<>();

public ArrayList<Scope> requestedScopes() { ... }       // смена реализации ломает вызывающих

public void register(HashSet<RedirectUri> uris) { ... } // не принимает Set.of(...) и другие реализации
```
