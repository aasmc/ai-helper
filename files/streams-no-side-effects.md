# Стримы без побочных эффектов

## Правило
Функции, передаваемые в операции стрима, чистые: они не изменяют внешнее состояние. Результат собирается коллектором (`toList()`, `groupingBy`, `toMap`), а `forEach` используется только для вывода результата, но не для вычислений. `Stream.toList()` возвращает неизменяемый список (Effective Java, Items 45–46).

## ✅ Правильно
```java
Map<String, Long> activeTokensByClient = tokens.stream()
        .filter(token -> token.isActiveAt(now))
        .collect(Collectors.groupingBy(Token::clientId, Collectors.counting()));

List<String> clientIds = clients.stream()
        .map(Client::id)
        .toList();
```

## ❌ Неправильно
```java
Map<String, Long> activeTokensByClient = new HashMap<>();
tokens.stream()
        .filter(token -> token.isActiveAt(now))
        .forEach(token -> activeTokensByClient.merge(token.clientId(), 1L, Long::sum));

List<String> clientIds = new ArrayList<>();
clients.parallelStream()
        .forEach(client -> clientIds.add(client.id()));   // гонка данных: ArrayList не потокобезопасен
```
