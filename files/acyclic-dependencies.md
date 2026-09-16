# Отсутствие циклических зависимостей

## Правило
Граф зависимостей между пакетами и модулями ацикличен. Цикл разрывается выделением абстракции (DIP) или переходом на события. Правило проверяется автоматически тестом ArchUnit или `ApplicationModules.verify()` из Spring Modulith (R. Martin, Acyclic Dependencies Principle).

## ✅ Правильно
```java
import static com.tngtech.archunit.library.dependencies.SlicesRuleDefinition.slices;

@AnalyzeClasses(packages = "com.example.auth")
class ArchitectureTest {

    @ArchTest
    static final ArchRule noCyclesBetweenFeatures =
            slices().matching("com.example.auth.(*)..").should().beFreeOfCycles();
}
```

## ❌ Неправильно
```java
// token → consent
package com.example.auth.token;
import com.example.auth.consent.ConsentService;

// consent → token: цикл, модули нельзя изменять и тестировать независимо
package com.example.auth.consent;
import com.example.auth.token.TokenRevocationService;
```
