# ДЗ №10. Сага «оформить заказ», статусная модель и выбор подхода

## 1. Таблица шагов саги

| № | Сервис | Локальная транзакция | Компенсация | Тип шага |
|---|--------|----------------------|-------------|----------|
| 1 | Order Service | Создать заказ в статусе created | Перевести в cancelled | компенсируемый |
| 2 | Customer Service | Валидировать `delivery_address` (зона доставки, формат) — gRPC, без изменения состояния | Не требуется | не компенсируемый |
| 3 | Catalog Service | Проверить цены и доступность товаров — gRPC, без изменения состояния | Не требуется | не компенсируемый |
| 4 | Delivery Service | Проверить доступность доставки — gRPC, без изменения состояния | Не требуется | не компенсируемый |
| 5 | Order Service | Зафиксировать `address_snapshot`, цены и перевести в `awaiting_payment` | Перевести в cancelled | компенсируемый |
| 6 | Payment Service | Списать деньги (captured) | — (pivot: компенсации саги дальше нет) | pivot — точка невозврата |
| 7 | Order Service | `awaiting_payment → paid`, запись `OrderPaid` в outbox | Не требуется | локальная, не компенсируется |
| 8 | Order Service | `paid → cooking` | Не требуется | локальная, не компенсируется |
| 9 | Delivery Service | Создать доставку по `OrderPaid` и назначить курьера (Courier gRPC) | Освободить курьера | повторяемый до успеха |
| 10 | Notification Service | Отправить уведомление «заказ оплачен» по `OrderPaid` | Не компенсируется | повторяемый |

Pivot — шаг 6 (Payment Service, списание денег). До него сага компенсируется без финансовых последствий. После pivot компенсации саги нет: шаги 7–9 повторяются до успеха.

Бизнес-отмена после pivot (например, клиент отменил уже готовящийся заказ) — отдельный сценарий, не компенсация саги: Order переводит заказ в cancelled и публикует `OrderCancelled` через outbox, Payment выполняет `refund` по правилам возврата.

## 2. Статусная модель агрегата Order

Диаграмма состояний:

        created ──► awaiting_payment ──► paid ──► cooking ──► delivering ──► done
           │               │  ▲            │         │            │
           │               │  │            └─────────┼────────────┘
           │               │  │                      │
           │               ▼  │ (reconciliation      ▼
           │          payment_failed  15 мин)    cancelled
           │               │                         ▲
           └───────────────┴─────────────────────────┘

Терминальные статусы: done, cancelled, payment_failed (после истечения окна reconciliation).

| Из | В | Условие |
|----|---|---------|
| created | awaiting_payment | Заказ оформлен, ждём платёж |
| awaiting_payment | paid | PaymentCaptured в окне reconciliation |
| awaiting_payment | payment_failed | Окончательный отказ платежа |
| awaiting_payment | cancelled | Отмена до оплаты |
| created | cancelled | Отмена до оплаты |
| paid | cooking | Кухня приняла заказ |
| cooking | delivering | Курьер забрал заказ |
| delivering | done | Заказ доставлен |
| paid / cooking / delivering | cancelled | Бизнес-отмена после pivot, запускает refund в Payment |
| payment_failed | paid | Платёж подтвердился в окне reconciliation (15 мин); после окна переход невозможен |

Окно reconciliation: 15 минут. В этот период `payment_failed` не терминальный — фоновый воркер может перевести заказ в `paid`, если платёж всё-таки подтвердился (переход `payment_failed → paid` в таблице выше). После окна `payment_failed` становится терминальным; переход в `paid` невозможен, если платёж всплыл позже — ручной разбор/refund.

## 3. Хореография или оркестрация

Оркестрация. Сценарий затрагивает деньги и несколько сервисов, нужен явный контроль pivot и компенсаций. До pivot шаги выполняются синхронно по gRPC в рамках HTTP-бюджета; состояние саги хранится в БД оркестратора (Order Service) в таблице `saga_state`, а асинхронные события после pivot (`OrderPaid`, `OrderCancelled`) и задачи фонового reconciliation пишутся в `outbox`, поэтому падение оркестратора не теряет состояние.

    CREATE TABLE saga_state (
      saga_id      uuid        PRIMARY KEY,
      order_id     uuid        NOT NULL UNIQUE,
      current_step int         NOT NULL,
      status       varchar(16) NOT NULL, -- running | completed | compensated | failed
      payload      jsonb       NOT NULL,
      last_error   text,
      updated_at   timestamptz NOT NULL DEFAULT now()
    );

Восстановление после падения: воркер читает `status = 'running'`, сверяет `current_step` с фактическим состоянием (Order/Payment/Delivery), дозапускает следующий шаг или компенсацию. Идемпотентность шагов — по `(saga_id, step)`.

## 4. Что произойдёт при отказе каждого шага

Отказ на шаге 1 (Order Service): заказ не создан, клиенту ошибка, компенсаций нет.

Отказ на шагах 2–4 (Customer / Catalog / Delivery availability): валидация не пройдена → 422 клиенту (или fallback на кэш каталога); компенсация шага 1 — заказ переведён в cancelled.

Отказ на шаге 5 (Order Service): компенсация — заказ в cancelled, клиенту ошибка.

Отказ на шаге 6 (Payment Service): компенсация шагов 5 и 1 — заказ переводится в cancelled (или остаётся в awaiting_payment при таймауте ответа с возвратом 202 Accepted). Reconciliation 15 минут может перевести заказ в paid, если платёж всё же прошёл.

Отказ на шаге 7 (Order Service, `awaiting_payment → paid`): локальный UPDATE + outbox; при ошибке БД — повтор транзакции; компенсации нет, pivot пройден.

Отказ на шаге 8 (Order Service, `paid → cooking`): локальный UPDATE; при ошибке БД — повтор транзакции; компенсации нет.

Отказ на шаге 9 (Delivery Service): шаг повторяется из Kafka / DLQ до успеха; при отсутствии свободных курьеров доставка переходит в `PENDING_ASSIGNMENT`.

Отказ на шаге 10 (Notification Service): шаг повторяется из Kafka / DLQ; уведомление не блокирует заказ и не компенсируется.

