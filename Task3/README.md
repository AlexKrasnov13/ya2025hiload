# Task 3 — Переход на Event-Driven архитектуру

## Файлы

- `issues.md` — анализ проблем и рисков текущей архитектуры + обоснование решений
- `InsureTech_C4_сontainer-diagram.drawio` — обновлённая C4 container-диаграмма

## Что поменялось в архитектуре

### Удалены синхронные REST-интеграции

| Было (REST) | Частота | Проблема |
|---|---|---|
| `core-app → ins-product-aggregator` | каждые 15 мин | окно неактуальности каталога; pull всех СК по таймауту блокирует core-app |
| `ins-comp-settlement → ins-product-aggregator` | раз в сутки | расхождение каталога с core-app; то же fan-out по СК |
| `ins-comp-settlement → core-app` | раз в сутки (REST-ETL полисов) | разовый батч без идемпотентности — теряется суточный объём при сбое |

### Добавлены event-streaming-связи через брокер

Новый контейнер **`event-broker`** (Apache Kafka / Yandex Managed Kafka) с двумя топиками:

- `product.catalog.updated` — изменения каталога продуктов и тарифов
- `policy.issued` — факт оформления страховки

Связи (purple, пунктир):

| Сервис | Роль | Топик |
|---|---|---|
| `ins-product-aggregator` | publisher (Outbox) | `product.catalog.updated` |
| `core-app` | subscriber | `product.catalog.updated` |
| `core-app` | publisher (Outbox) | `policy.issued` |
| `ins-comp-settlement` | subscriber | `product.catalog.updated`, `policy.issued` |

### Добавлен `ins-product-aggregator-db`

Сервису `ins-product-aggregator` потребовалась собственная БД (PostgreSQL) для:
- кэша каталога продуктов от страховых компаний (diff-публикации);
- **outbox-таблицы** — изменения каталога и события публикуются в одной транзакции.

### Transactional Outbox

Применён в двух publisher-ах: `ins-product-aggregator` и `core-app`. Бизнес-данные и событие пишутся в БД и `outbox`-таблицу в одной транзакции; relay-воркер читает outbox и публикует в брокер. Гарантия **at-least-once** без потери событий при крэше publisher-а. На диаграмме отмечено как пометка `[Outbox]` на исходящих publish-связях + текстовая заметка внизу границы.

### Что осталось синхронным

- Веб-приложение ↔ `core-app` (REST) — путь пользовательского запроса
- `core-app` ↔ `client-info` (REST) — данные клиента нужны при оформлении
- `ins-product-aggregator` → СК (REST/SOAP/GraphQL) — но теперь по независимому воркеру на каждую СК (изоляция отказов)
- `ins-comp-settlement` → СК — передача реестров для взаиморасчётов
- Платёжный сервис, B2B-партнёры → `core-app` — без изменений

## Layout-решения

- **Брокер** размещён как широкая горизонтальная «шина» (`evt-broker`) между рядом сервисов и рядом БД — визуально подчёркивает роль event-bus.
- **`ins-product-aggregator-db`** — справа от `ins-product-aggregator`, в одной строке.
- **Стиль event-связей**: пунктир + purple (`#7F50A4`) — отличие от sync REST/HTTP/TCP (solid grey).
- **Заметка про Transactional Outbox** вынесена в нижнюю часть границы.

## Какие проблемы из `issues.md` это закрывает

| Проблема | Решение |
|---|---|
| Каскадные таймауты при sync fan-out | независимые воркеры на СК, асинхронная публикация diff-ов |
| `ins-product-aggregator` как SPOF для оформления | подписчики читают локальную реплику из своей БД |
| Окно неактуальности 15 минут | обновление по событию, в реальном времени |
| Дублирование «обновления каталога» в двух сервисах | единый источник событий, оба сервиса подписаны |
| Потеря данных в ночном REST-ETL | инкрементальная публикация `policy.issued` через Outbox |
| Нет инкрементальности | публикуются только diff-изменения |
| Слабая наблюдаемость sync fan-out | каждый воркер на СК — отдельные метрики и логи |
