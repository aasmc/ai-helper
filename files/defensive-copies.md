# Защитные копии

## Правило
Изменяемые входные данные копируются до проверки и сохранения, а наружу отдаются неизменяемые представления. Для коллекций используются `List.copyOf`, `Set.copyOf` и `Map.copyOf` (они отклоняют `null`-элементы), для массивов — `clone()`. Вместо `Date` используются неизменяемые типы `java.time` (Effective Java, Item 50).

## ✅ Правильно
```java
public final class ClientRegistration {
    private final List<URI> redirectUris;

    public ClientRegistration(List<URI> redirectUris) {
        this.redirectUris = List.copyOf(redirectUris);   // копия до проверки
        if (this.redirectUris.isEmpty()) {
            throw new IllegalArgumentException("at least one redirect_uri required");
        }
    }

    public List<URI> redirectUris() {
        return redirectUris;                             // уже неизменяемый список
    }
}
```

## ❌ Неправильно
```java
public final class ClientRegistration {
    private final List<URI> redirectUris;

    public ClientRegistration(List<URI> redirectUris) {
        if (redirectUris.isEmpty()) throw new IllegalArgumentException();
        this.redirectUris = redirectUris;   // вызывающий может очистить список после проверки
    }

    public List<URI> redirectUris() {
        return redirectUris;                // внутреннее состояние открыто для изменения
    }
}
```
