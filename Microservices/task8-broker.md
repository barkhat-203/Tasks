# ДЗ №8. Выбор брокера и схема пути события

Все три события системы — бизнес-события. Для них выбран Kafka.

| Событие | Брокер | Ключ партиционирования | Обоснование |
|---------|--------|------------------------|-------------|
| OrderPaid | Kafka | order_id | Поток бизнес-событий для нескольких независимых подписчиков; нужен порядок событий одного заказа |
| CourierAssigned | Kafka | order_id | Событие статуса доставки для Order и Notification; порядок по заказу |
| OrderCancelled | Kafka | order_id | Событие отмены для Payment, Delivery и Notification; порядок относительно других событий заказа |

Ключ партиционирования = id агрегата (order_id). События одного заказа всегда попадают в одну партицию, поэтому в пределах партиции сохраняется строгий порядок: OrderPaid, CourierAssigned, OrderCancelled для одного order_id не могут обогнать друг друга. Порядок между разными заказами не гарантируется.

Почему не RabbitMQ: RabbitMQ сохраняет порядок только внутри одной очереди при одном консьюмере, удаляет сообщения сразу после подтверждения (нет replay) и требует сложных плагинов (`consistent-hash-exchange`) для масштабирования консьюмеров с сохранением порядка по `order_id`. Kafka с партиционированием по ключу `order_id` даёт строгий порядок в рамках заказа при горизонтальном масштабировании и хранение лога для replay из коробки.

На схеме: у каждого подписчика своя consumer group; offset коммитится после обработки (at-least-once). Для повторных ошибок предусмотрен DLQ-топик на consumer group: `delivery.order.paid.dlq` и `notification.order.paid.dlq` — партиционированы по `order_id`, читаются отдельной consumer group `dlq-inspector`, replay — ручной после исправления причины, с тем же `message_id` (дедупликация у подписчика защищает от повторов).

## Схема пути события OrderPaid (издатель → два подписчика)

    [Order Service]
            │  publish(key = order_id)
            ▼
        Kafka topic "order.paid" (partitions 0..2, order_id → hash % 3)
            ├── consumer group "delivery" ──► Delivery Service
            │       │  (processed_events по message_id; offset после обработки)
            │       └─ (после 5 неудачных попыток) ──► DLQ topic "delivery.order.paid.dlq" ◄── consumer group "dlq-inspector"
            │
            └── consumer group "notification" ──► Notification Service
                    │  (processed_events по message_id; offset после обработки)
                    └─ (после 5 неудачных попыток) ──► DLQ topic "notification.order.paid.dlq" ◄── consumer group "dlq-inspector"

## Обработка дубликата

Каждый подписчик хранит processed_events(consumer_group, message_id, processed_at) с составным первичным ключом (consumer_group, message_id). При повторной доставке OrderPaid с уже известным message_id в своей группе действие не выполняется, offset коммитится, дубликат игнорируется.
