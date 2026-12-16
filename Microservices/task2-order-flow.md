# ДЗ №2. Путь запроса «оформить заказ»

## Участники

- **API Gateway** — точка входа клиента.
- **Order Service** — оркестратор оформления заказа.
- **Profile Service** — адреса и предпочтения клиента.
- **Catalog Service** — проверка цен и доступности.
- **Payment Service** — списание денег.
- **Delivery Service** — создание доставки и назначение курьера.
- **Notification Service** — уведомление клиента (асинхронно).

## Путь запроса

### Синхронная часть (до ответа клиенту)

| Шаг | Кто → Кому | Что передаётся | Что происходит |
|-----|------------|----------------|----------------|
| 1 | Клиент → API Gateway → Order | POST /orders: customer_id, pizzeria_id, items[], delivery_address, Idempotency-Key | Order принимает запрос |
| 2 | Order → Customer | GET /customers/{id}/addresses | Валидация адреса (зона доставки, формат); адрес также приходит в теле POST /orders |
| 3 | Order → Catalog | GET /products?ids=...&pizzeria_id=... | Проверка цен и доступности |
| 4 | Catalog → Order | products[]: id, price_cents, available | Order пересчитывает сумму |
| 5 | Order (локально) | — | Создаёт заказ в статусе created, затем awaiting_payment |
| 6 | Order → Delivery | GET /deliveries/availability: order_id, address_id | Проверка доступности доставки до списания денег |
| 7 | Delivery → Courier | GET /couriers?on_shift=true | Проверка наличия свободного курьера на смене |
| 8 | Order → Payment | POST /payments: order_id, amount_cents, currency, Idempotency-Key | Попытка списания (синхронно, таймаут 1,2 с) |
| 9 | Order (локально) | — | При успешном ответе Payment: заказ → paid → cooking, запись OrderPaid в outbox |
| 10 | Order → Клиент | 201 Created: order_id, status, total_cents | Ответ клиенту (или 202 Accepted при таймауте оплаты) |

### Асинхронная часть (фоновая обработка через события)

| Шаг | Кто → Кому | Событие / данные | Что происходит |
|-----|------------|------------------|----------------|
| 11 | Payment → Order | PaymentCaptured (payment_id, order_id, amount_cents, currency) | Резервное подтверждение оплаты через outbox (на случай таймаута на шаге 8 в окне reconciliation) |
| 12 | Order → Delivery | OrderPaid (order_id, customer_id, address_id, address_snapshot, items[], total_cents, ready_at) | Delivery создаёт доставку и назначает курьера (публикует CourierAssigned) |
| 13 | Order → Notification | OrderPaid | Notification отправляет клиенту push/SMS об успешной оплате |



## Что произойдёт, если сервис оплаты не ответит

1. Таймаут ответа 1,2 с, повтор 1 раз с паузой 0,3 с + джиттер, тот же Idempotency-Key.
2. Если ответа нет после ретраев — заказ остаётся в awaiting_payment, клиенту 202 Accepted «оплата подтвердится позже».
3. Delivery не вызывается, кухня не стартует.
4. Reconciliation 15 минут: если платёж подтвердился — заказ → paid → cooking; если окончательный отказ — payment_failed.
5. После окна reconciliation payment_failed становится терминальным.

## Примечание

Задание выполнено до пересмотра границ в ДЗ №3: профиль клиента и курьера тогда был одним сервисом Profile. В ДЗ №3 он разделён на Customer и Courier; путь шага 2 идёт в Customer, шаг 7 — в Courier. Остальные шаги не меняются.
