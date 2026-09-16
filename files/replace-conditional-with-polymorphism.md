# Полиморфизм вместо ветвления по типу

## Правило
Если поведение зависит от типа объекта и повторяется в нескольких местах, ветвление по полю-типу заменяется полиморфным методом, который реализует каждый тип. Если же операции внешние по отношению к закрытому набору данных, используется sealed-иерархия с исчерпывающим `switch` (M. Fowler, «Refactoring»: Replace Conditional with Polymorphism).

## ✅ Правильно
```java
public interface Credential {
    boolean verify(String input);
}

final class PasswordCredential implements Credential {
    @Override
    public boolean verify(String input) {
        return hasher.matches(input, passwordHash);
    }
}

final class OtpCredential implements Credential {
    @Override
    public boolean verify(String input) {
        return !isExpired() && codeHashMatches(input);
    }
}

boolean valid = credential.verify(input);   // вызывающему не важен тип
```

## ❌ Неправильно
```java
boolean verify(Credential credential, String input) {
    switch (credential.getType()) {
        case "PASSWORD": return hasher.matches(input, credential.getHash());
        case "OTP":      return !isExpired(credential) && otpMatches(credential, input);
        default:         throw new IllegalStateException();
    }
}
// такой же switch повторяется в блокировке, аудите и ротации учётных данных
```
