# Оптимизация только после измерений

## Правило
Производительность оптимизируется только после измерения: профилирование (JDK Flight Recorder, async-profiler), микробенчмарки JMH и метрики Micrometer. Код пишется в первую очередь понятным и корректным; оптимизация без данных усложняет код и часто не даёт эффекта (Effective Java, Item 67; D. Knuth).

## ✅ Правильно
```java
@State(Scope.Benchmark)
public class TokenParsingBenchmark {
    private TokenParser parser;
    private String token;

    @Setup
    public void setUp() {
        parser = new TokenParser(TestKeys.publicKey());
        token = TestTokens.sampleIdToken();
    }

    @Benchmark
    public TokenClaims parse() {
        return parser.parse(token);
    }
}
// решение об оптимизации принимается по результатам JMH и профилю реальной нагрузки
```

## ❌ Неправильно
```java
// «чтобы было быстрее»: самописный пул объектов без измерений
class ClaimsPool {
    private final Deque<MutableClaims> pool = new ArrayDeque<>();

    MutableClaims borrow() { ... }       // риск утечки состояния между запросами
    void giveBack(MutableClaims c) { ... }
}
```
