# Композиция вместо наследования

## Правило
Расширение поведения выполняется через композицию и делегирование, а не наследование реализации. Наследование допустимо только от классов, спроектированных и задокументированных для него, и только при настоящем отношении «является» (Effective Java, Item 18).

## ✅ Правильно
```java
public final class AuditedTokenStore implements TokenStore {
    private final TokenStore delegate;
    private final AuditLog audit;

    public AuditedTokenStore(TokenStore delegate, AuditLog audit) {
        this.delegate = delegate;
        this.audit = audit;
    }

    @Override
    public void save(Token token) {
        delegate.save(token);
        audit.record("token.saved", token.id());
    }
}
```

## ❌ Неправильно
```java
public class CountingSet<E> extends HashSet<E> {
    private int addCount;

    @Override
    public boolean add(E e) {
        addCount++;
        return super.add(e);
    }

    @Override
    public boolean addAll(Collection<? extends E> c) {
        addCount += c.size();
        return super.addAll(c);   // в текущей реализации addAll вызывает add() — двойной подсчёт
    }
}
```
