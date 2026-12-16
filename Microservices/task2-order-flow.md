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

| Шаг | Кто → Кому | Что передаётся | Что происходит |
|-----|------------|----------------|----------------|
| 0 | Order → Profile | `GET /customers/{id}/addresses`, `GET /customers/{id}/preferences` | Получаем адрес и предпочтения (если профиль недоступен — берём адрес из тела запроса, fallback) |
| 1 | Клиент → API Gateway → Order | `POST /orders`: `customer_id`, `pizzeria_id`, `items[]`, `Idempotency-Key` | Order принимает запрос |
| 2 | Order → Catalog | `GET /products?ids=...&pizzeria_id=...` | Проверка цен и доступности товаров |
| 3 | Catalog → Order | `products[]`: `id`, `price_cents`, `available` | Order пересчитывает сумму |
| 4 | Order (локально) | — | Создаёт заказ в статусе `CREATED`, сохраняет `order_items` с зафиксированными ценами |
| 5 | Order → Payment | `POST /payments`: `order_id`, `amount_cents`, `currency`, `Idempotency-Key` | Попытка списания |
| 6 | Payment → Order | `payment_id`, `status = AUTHORIZED/CAPTURED` | Order фиксирует платёж, заказ → `PAID` |
| 7 | Order (локально) | — | Заказ → `COOKING` (кухня внутри Order) |
| 8 | Order → Delivery | `POST /deliveries`: `order_id`, `address`, `ready_at` | Создаётся доставка |
| 9 | Delivery → Profile | `GET /couriers?on_shift=true` | Выбор свободного курьера (у курьера профиль в Profile) |
| 10 | Order → (событие) Notification | `OrderPlaced`: `order_id`, `customer_id`, `items[]`, `total_cents` | Push/SMS клиенту — асинхронно |
| 11 | Order → Клиент | `201 Created`: `order_id`, `status`, `total_cents` | Ответ клиенту |

## Что произойдёт, если сервис оплаты не ответит

1. **Таймаут.** Order ждёт ответ Payment ограниченное время (например, 3 с). По истечении — считает вызов неуспешным.
2. **Ретраи.** Order повторяет `POST /payments` с тем же `Idempotency-Key` (2 попытки, пауза с экспонентой). Payment по ключу понимает, что это повтор, и не списывает дважды.
3. **Если ответа нет и после ретраев:**
   - заказ **не переводится в `PAID`**, остаётся в `PAYMENT_PENDING` (или `PAYMENT_FAILED`);
   - **Delivery не вызывается** — доставка не запускается;
   - клиенту возвращается ошибка (`503 Service Unavailable` или `402 Payment Required`);
   - Order публикует событие `PaymentFailed` → Notification уведомляет клиента.
4. **Фоновое примирение (reconciliation).** Воркер периодически сверяет `PAYMENT_PENDING` заказы со статусом в Payment:
   - если платёж всё-таки прошёл — заказ → `PAID` → `COOKING`, запускается Delivery;
   - если платёж не прошёл — заказ `PAYMENT_FAILED`/`CANCELLED`, клиенту уведомление.
5. **Идемпотентность.** Ключ `order_id` + попытка защищает от двойного списания при ретраях и при повторном примирении.

## Примечание

Задание выполнено до пересмотра границ в ДЗ №3: профиль клиента и курьера тогда был одним сервисом Profile. В ДЗ №3 он разделён на Customer и Courier; путь шага 0 идёт в Customer, шаг 9 — в Courier. Остальные шаги не меняются.
