# ДЗ №11. API Gateway

## 1. Схема «клиент → Gateway → сервисы»

Публичный вход в систему один — API Gateway. Клиент не знает внутренних адресов сервисов.

    [Клиент (web / mobile)]
              │ HTTPS
              ▼
    [API Gateway (YARP)]
       ├─ /v1/catalog/**      ──► Catalog Service
       ├─ /v1/orders/**       ──► Order Service
       ├─ /v1/customers/**    ──► Customer Service
       ├─ /v1/deliveries/**   ──► Delivery Service (internal-only)
       └─ /v1/payments/**     ──► Payment Service (internal-only)

Courier Service не публикуется через Gateway: доступен только из Delivery Service по внутреннему gRPC. Notification Service получает события и наружу не публикуется.

## 2. Таблица маршрутов

| Путь | HTTP-метод | Сервис | Политика доступа |
|------|------------|--------|------------------|
| /v1/catalog/** | GET | Catalog Service | anonymous |
| /v1/catalog/** | POST, PUT, DELETE | Catalog Service | admin |
| /v1/orders/** | GET, POST | Order Service | authenticated |
| /v1/orders/** | PATCH | Order Service | admin |
| /v1/customers/** | GET, POST, PUT | Customer Service | authenticated |
| /v1/deliveries/** | GET, POST | Delivery Service | internal-only (mTLS / сервисный токен) |
| /v1/payments/** | GET, POST | Payment Service | internal-only (mTLS / сервисный токен) |

> **Примечание по авторизации:** политика `authenticated` в YARP проверяет только валидность JWT-токена пользователя. Проверка принадлежности ресурса конкретному клиенту (ownership: что `customer_id` из пути совпадает с `sub` из токена) относится к бизнес-логике и выполняется внутри `Customer Service`.

## 3. Конфигурация YARP

Файл task11-yarp.json:

### Политики и transform (фрагмент Program.cs)

    builder.Services
        .AddReverseProxy()
        .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
        .AddTransforms(ctx =>
        {
            if (ctx.HttpContext.Request.Headers.TryGetValue("X-Trace-Id", out var traceId))
                ctx.ProxyRequest.Headers.TryAddWithoutValidation("X-Trace-Id", traceId.ToString());
            else
                ctx.ProxyRequest.Headers.TryAddWithoutValidation("X-Trace-Id", ctx.HttpContext.TraceIdentifier);
        });

    builder.Services.AddAuthorization(options =>
    {
        options.AddPolicy("anonymous", p => p.RequireAssertion(_ => true));
        options.AddPolicy("authenticated", p => p.RequireAuthenticatedUser());
        options.AddPolicy("admin", p => p.RequireRole("admin"));
        options.AddPolicy("internal-only", p => p.RequireAssertion(ctx =>
            ctx.User.IsInRole("service") ||
            ctx.User.HasClaim("client_cert", "internal")));
    });

`internal-only` — сервисный JWT с ролью `service` или mTLS-claim `client_cert=internal`. В JSON — только ссылка на policy.

## 4. Проверка

Обычный запрос: GET /v1/catalog/products → 200 OK, Gateway проксирует в Catalog Service.

Отказ одного сервиса: остановить Order Service. До срабатывания active health check (интервал 10 с) запрос уходит в недоступный инстанс и Gateway возвращает `502 Bad Gateway` (Connection refused). После того как active health check пометит единственный destination `d1` как unhealthy, доступных инстансов в кластере `orders` не остаётся, и Gateway сразу возвращает `503 Service Unavailable` на `/v1/orders/550e8400-e29b-41d4-a716-446655440000`. Остальные маршруты (`/v1/catalog/products`) продолжают отвечать `200 OK`.

Ограничения: таймауты кластеров (`HttpClient.RequestTimeout`), health checks, ограниченные повторы только для GET, метрики задержек и 5xx/429 по маршрутам, X-Trace-Id пробрасывается, секреты в логах не пишутся, rate limiting и circuit breaker настраиваются на уровне кластера. Gateway не содержит бизнес-логику.
