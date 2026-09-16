# Единая обработка ошибок через ProblemDetail

## Правило
Ошибки REST API обрабатываются централизованно в `@RestControllerAdvice` и возвращаются в формате `ProblemDetail` (RFC 9457). Клиенту не отдаются stack trace, сообщения внутренних исключений и SQL. Для протокольных эндпоинтов OAuth 2.0 / OIDC (`/authorize`, `/token` и т. п.) формат ошибок задан спецификацией (`error`, `error_description` по RFC 6749), и ProblemDetail там не применяется.

## ✅ Правильно
```java
@RestControllerAdvice
class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(ClientNotFoundException.class)
    ProblemDetail handleClientNotFound(ClientNotFoundException ex) {
        var problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, "Клиент не найден");
        problem.setProperty("clientId", ex.clientId());
        return problem;
    }
}
```

## ❌ Неправильно
```java
@GetMapping("/clients/{id}")
ResponseEntity<?> get(@PathVariable String id) {
    try {
        return ResponseEntity.ok(service.get(id));
    } catch (Exception e) {
        return ResponseEntity.status(500).body(e.toString());   // внутренние детали наружу,
    }                                                           // свой формат в каждом контроллере
}
```
```yaml
server:
  error:
    include-stacktrace: always   # stack trace в ответе клиенту
```
