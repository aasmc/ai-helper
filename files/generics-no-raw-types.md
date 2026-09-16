# Generics без raw types, принцип PECS

## Правило
Raw types (`List`, `Map` без параметров) не используются: они отключают проверку типов компилятором. Для гибких API применяются ограниченные wildcard по правилу PECS: `? extends T` для источника данных (producer), `? super T` для приёмника (consumer) (Effective Java, Items 26, 31).

## ✅ Правильно
```java
List<String> scopes = new ArrayList<>();

public void addAll(Collection<? extends Scope> source) {    // источник: можно передать List<OidcScope>
    for (Scope scope : source) {
        this.scopes.add(scope.value());
    }
}

public void drainTo(Collection<? super Token> target) {     // приёмник: можно передать List<Object>
    target.addAll(pending);
    pending.clear();
}
```

## ❌ Неправильно
```java
List scopes = new ArrayList();          // raw type
scopes.add(42);                         // компилятор не возражает
String first = (String) scopes.get(0);  // ClassCastException во время выполнения

public void addAll(Collection<Scope> source) { ... }   // не принимает Collection<OidcScope>
```
