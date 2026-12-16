# ДЗ №7. Проектирование трёх событий системы

## Событие 1. `OrderPaid`

- **Имя:** `OrderPaid`
- **Публикует:** Order Service
- **Подписчики:** Delivery Service, Notification Service (минимум два подписчика)
- **Payload:**
  - `message_id` — UUID события
  - `occurred_at` — время события
  - `order_id`
  - `customer_id`
  - `pizzeria_id`
  - `address_id` — ссылка на адрес клиента в Customer; адрес не дублируется в событии
  - `address_snapshot` — снимок адреса на момент заказа (только для доставки, не является источником истины)
  - `items[]` (`product_id`, `quantity`, `price_cents`)
  - `total_cents`
  - `ready_at` — плановое время готовности
- **Гарантия доставки:** at-least-once.
- **Обработка дубликата:** подписчик хранит `processed_events(consumer_group, message_id)` с составным первичным ключом и пропускает уже обработанные `message_id` в своей группе, возвращая ack.
- **Ошибки обработки:** до 5 попыток; после — сообщение уходит в DLQ-топик подписчика: `delivery.order.paid.dlq` для Delivery Service, `notification.order.paid.dlq` для Notification Service; DLQ разбирает дежурный инженер.

## Событие 2. `CourierAssigned`

- **Имя:** `CourierAssigned`
- **Публикует:** Delivery Service
- **Подписчики:** Order Service, Notification Service
- **Зачем подписан Order Service:** при получении `CourierAssigned` Order сохраняет `delivery_id` и `courier_id` в агрегат заказа (и пишет запись в `order_status_history`), чтобы клиент видел назначенного курьера в карточке заказа. Статус заказа при этом остаётся `cooking` — переход в `delivering` происходит позже по факту передачи заказа курьеру.
- **Payload:**
  - `message_id`
  - `occurred_at`
  - `order_id`
  - `delivery_id`
  - `courier_id`
  - `courier_first_name` — имя курьера для текста уведомления (без телефона и других PII; Notification не обращается в Courier Service напрямую)
  - `estimated_delivery_at`
  - `customer_id` — для Notification
- **Гарантия доставки:** at-least-once.
- **Обработка дубликата:** Order и Notification проверяют `(consumer_group, message_id)` в `processed_events`; повтор игнорируется с ack.
- **Ошибки обработки:** до 5 попыток; после — DLQ-топик подписчика: `order.courier.assigned.dlq` для Order Service, `notification.courier.assigned.dlq` для Notification Service.

## Событие 3. `OrderCancelled`

- **Имя:** `OrderCancelled`
- **Публикует:** Order Service
- **Подписчики:** Payment Service, Delivery Service, Notification Service
- **Payload:**
  - `message_id`
  - `occurred_at`
  - `order_id`
  - `customer_id`
  - `reason` — enum: `CUSTOMER_REQUEST` | `PAYMENT_FAILED` | `PAYMENT_TIMEOUT` | `OUT_OF_STOCK` | `ADDRESS_UNAVAILABLE`
  - `payment_id` — опционально (`nullable`), если платёж существовал
- **Гарантия доставки:** at-least-once.
- **Обработка дубликата:** Payment проверяет `(consumer_group, message_id)` и `payment_id` в `processed_events`; повторный возврат не выполняется, возвращается ack. Delivery отменяет доставку идемпотентно по `order_id`.
- **Ошибки обработки:** до 5 попыток; после — DLQ-топик подписчика: `payment.order.cancelled.dlq`, `delivery.order.cancelled.dlq`, `notification.order.cancelled.dlq`.
- **Сумма возврата:** не передаётся в событии. Payment Service сам рассчитывает сумму возврата по своему платежу и правилам.

## Отдельно: внутреннее событие `PaymentCaptured`

`PaymentCaptured` публикует Payment Service через свой outbox в Kafka (топик `payment.captured`, ключ партиционирования `order_id`); подписчик — Order Service. Это внутреннее событие оплаты, в тройку основных событий системы не входит.

## Чек-лист проектирования

1. Имена — факты в прошедшем времени: `OrderPaid`, `CourierAssigned`, `OrderCancelled`.
2. Payload самодостаточен без передачи чужих PII: адрес — `address_id` + `address_snapshot`, контакт клиента — `customer_id`, сумма возврата считает Payment.
3. `message_id` есть у всех событий, подписчики дедуплицируют по `processed_events`.
4. Повторы: до 5 попыток, затем DLQ-топик; DLQ разбирает дежурный инженер.
5. Схема событий версионируется как контракт; поля только добавляются, номера не переиспользуются.

### Прогон каждого события по пяти вопросам

| Вопрос | `OrderPaid` | `CourierAssigned` | `OrderCancelled` |
|--------|-------------|-------------------|------------------|
| 1. Имя — факт в прошедшем времени? | да | да | да |
| 2. Payload самодостаточен без чужих PII? | да: адрес — `address_id` + snapshot, контакт — `customer_id` | да: `courier_first_name` — минимум для уведомления, без телефона | да: `payment_id` опционален, сумма возврата не передаётся |
| 3. Есть `message_id` и дедупликация? | да, `processed_events` | да, `processed_events` | да, `processed_events` + идемпотентность по `payment_id`/`order_id` |
| 4. Повторы и DLQ? | до 5 попыток, DLQ подписчика | до 5 попыток, DLQ подписчика | до 5 попыток, DLQ подписчика |
| 5. Схема версионируется? | да, поля только добавляются | да, поля только добавляются | да, поля только добавляются |

## Таблица `processed_events` (у каждого подписчика)

    CREATE TABLE processed_events (
      consumer_group varchar(64) NOT NULL,
      message_id     uuid        NOT NULL,
      processed_at   timestamptz NOT NULL DEFAULT now(),
      PRIMARY KEY (consumer_group, message_id)
    );

`consumer_group` входит в первичный ключ, потому что один сервис может иметь несколько подписчиков (Order слушает и `PaymentCaptured`, и `CourierAssigned`); дедупликация ведётся по группе, а не по сервису.
