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
       ├─ /v1/deliveries/**   ──► Delivery Service (только внутренние)
       └─ /v1/payments/**     ──► Payment Service (только внутренние)

Notification Service и Courier Service не публикуются наружу: они получают события и вызываются из внутренних сервисов.

## 2. Таблица маршрутов

| Путь | HTTP-метод | Сервис | Политика доступа |
|------|------------|--------|------------------|
| /v1/catalog/** | GET | Catalog Service | публичный |
| /v1/catalog/** | POST, PUT, DELETE | Catalog Service | роль admin |
| /v1/orders/** | GET, POST, PATCH, DELETE | Order Service | аутентифицированный клиент; admin для смены статуса |
| /v1/customers/** | GET, POST, PUT | Customer Service | аутентифицированный клиент (только свой профиль) |
| /v1/deliveries/** | GET, POST | Delivery Service | только внутренний вызов (mTLS / сервисный токен) |
| /v1/payments/** | GET, POST | Payment Service | только внутренний вызов (mTLS / сервисный токен) |

## 3. Конфигурация YARP

Файл task11-yarp.json:


## 4. Проверка

Обычный запрос: GET /v1/catalog/products → 200 OK, Gateway проксирует в Catalog Service.

Отказ одного сервиса: остановить Order Service → GET /v1/orders/42 → 502 Bad Gateway (или 503, если health check перевёл кластер в недоступное состояние). При этом GET /v1/catalog/products продолжает отвечать 200 OK: остальные маршруты работают.

Ограничения: таймауты на кластерах, ограниченные повторы безопасных методов (GET), метрики задержек и 5xx/429 по маршрутам, Trace ID пробрасывается через заголовок, секреты в логах не пишутся. Gateway не содержит бизнес-логику: маршрутизация, аутентификация и общие политики — в шлюзе, бизнес-правила — в сервисах.
