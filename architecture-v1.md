# Architecture v1

- Версия: 1.1, после checkpoint 2
- Владелец: Участник 1 (Team Lead / Backend / DevOps)
- Reviewer: [apathyxdsxd](https://github.com/apathyxdsxd) — участник 2, системный аналитик.
- Схемы нарисованы на Mermaid прямо в тексте, GitHub показывает их как картинки. Старую схему из Excalidraw убрали, чтобы не было двух разных версий

## 1. Архитектурный стиль

Документ содержит текущую архитектуру MVP и предложения для v1.0. SMTP, web push и таблица push_subscriptions на схемах относятся к плану развития, а не к реализованной схеме БД. Их объём уточняется после защиты checkpoint 3; текущий этап описан в [roadmap.md](roadmap.md).

Мы делаем модульный монолит: одно backend-приложение на ASP.NET Core, а внутри него код разложен по модулям (пользователи, проекты, заявки и т. д.). Микросервисы нам не нужны — нас трое, база одна, нагрузка учебная. Но если когда-нибудь понадобится, например, вынести уведомления отдельно, это будет несложно, потому что модуль уже отделён.

Внутри модуля код разбит на слои: Controller → Service → сущности → EF Core. Контроллер принимает HTTP-запрос и вызывает сервис, а все проверки и правила лежат в сервисе. CQRS мы не используем: читаем и пишем через одну и ту же модель, отдельные модели для чтения при нашей нагрузке ничего не дадут.

## 2. Нотация

```mermaid
flowchart LR
    A[Компонент A] -->|зависит от| B[Компонент B]
    D[["«artifact»<br/>Документ / схема / сборка"]]
    C[Компонент] -.->|реализует / использует артефакт| D
    E[(Хранилище)]
    X{{Внешняя система}}
```

- Сплошная стрелка `A → B`: A зависит от B (вызывает его, без B не работает).
- Пунктирная стрелка к артефакту: компонент построен по артефакту или использует его.
- Двойная рамка — артефакт, то есть то, что мы производим в процессе разработки: контракт API, ERD, миграции, Docker-образ. Во время работы системы артефакт ничего не делает, от него зависят на этапе разработки.

## 3. Контекст системы (уровень 1)

```mermaid
flowchart TB
    U([Пользователь<br/>кандидат / владелец проекта])
    TF[TeamFinder]
    TG{{Telegram Bot API}}
    SMTP{{Почтовый сервис SMTP}}
    WP{{Web Push сервис браузера}}

    U -->|работает через браузер| TF
    U -.->|получает уведомления| TG
    U -.->|получает письма, v1.0| SMTP
    TF -->|отправляет сообщения| TG
    TF -->|отправляет письма, v1.0| SMTP
    TF -->|отправляет push, v1.0| WP
```

Основной сценарий: владелец публикует проект с ролями, кандидат находит подходящую роль и откликается, владелец принимает или отклоняет. Telegram, почта и push нужны, чтобы люди сразу узнавали о новой заявке или о решении по ней, а не заходили на сайт проверять. Без этого сервис мало отличается от доски объявлений.

## 4. Контейнеры и артефакты (уровень 2)

```mermaid
flowchart LR
    U([Пользователь])

    subgraph runtime[Во время работы]
        FE[Frontend SPA<br/>React + Vite<br/>nginx в Docker]
        API[Backend API<br/>ASP.NET Core 10]
        W[TelegramWorker<br/>BackgroundService<br/>в процессе API]
        DB[(PostgreSQL 16)]
    end

    subgraph artifacts[Артефакты разработки]
        CONTRACT[["«artifact»<br/>API Contract<br/>api-contracts-v1.md<br/>openapi.yaml"]]
        ERD[["«artifact»<br/>ERD v1"]]
        MIG[["«artifact»<br/>EF Core migrations"]]
        IMG[["«artifact»<br/>Docker images<br/>docker-compose.yml"]]
    end

    TG{{Telegram Bot API}}
    SMTP{{SMTP}}

    U -->|зависит от| FE
    FE -->|HTTP/JSON, Bearer JWT| API
    API -->|EF Core / Npgsql| DB
    W -->|читает outbox уведомлений| DB
    W --> TG
    W -.->|v1.0| SMTP

    FE -.->|вызывает API по| CONTRACT
    API -.->|реализует| CONTRACT
    MIG -.->|построены по| ERD
    DB -.->|схема создаётся из| MIG
    IMG -.->|собирают| FE
    IMG -.->|собирают| API
```

| Элемент | Тип | Ответственность |
|---|---|---|
| Frontend SPA | компонент | Экраны S-01…S-10, хранит access token в памяти и обновляет его по refresh-cookie |
| Backend API | компонент | HTTP API по контракту, аутентификация, бизнес-правила, транзакции |
| TelegramWorker | компонент | Фоновая задача в процессе API: читает сообщения боту (`/start`, `/stop`) и отправляет в Telegram уведомления, которые ещё не ушли, до 5 попыток. К v1.0 к ней добавятся почта и push |
| PostgreSQL | хранилище | Все данные, включая refresh-токены и очередь уведомлений |
| API Contract | артефакт | Соглашение frontend ↔ backend. Swagger UI backend показывает его рядом со сгенерированным из кода описанием |
| ERD, migrations | артефакты | Модель данных и версии схемы БД |
| Docker images | артефакт | Воспроизводимый запуск: `docker compose up` |

## 5. Модули backend и их зависимости (уровень 3)

```mermaid
flowchart TB
    subgraph API[Backend API — модульный монолит]
        AUTH[Auth<br/>регистрация, вход, JWT, refresh]
        PROF[Profiles<br/>профиль, навыки, интересы]
        DICT[Dictionaries<br/>Skill, RoleType]
        PROJ[Projects<br/>проект, роли, жизненный цикл]
        MATCH[Matching<br/>объяснимое сопоставление]
        APPS[Applications<br/>заявки, машина состояний]
        TEAM[Teams<br/>Membership, выход, исключение]
        NOTIF[Notifications<br/>уведомления и каналы]
    end
    DB[(PostgreSQL)]

    PROF --> DICT
    PROJ --> DICT
    MATCH --> PROF
    MATCH --> PROJ
    APPS --> PROJ
    APPS --> MATCH
    PROJ -->|ApplicationRules.Close| APPS
    APPS --> NOTIF
    TEAM --> PROJ
    TEAM --> NOTIF
    PROJ --> NOTIF
    AUTH --> PROF

    AUTH --> DB
    PROF --> DB
    DICT --> DB
    PROJ --> DB
    APPS --> DB
    TEAM --> DB
    NOTIF --> DB
```

Это схема связей предметных модулей MVP, а не последовательность вызовов сервисов. Модель данных общая: сервисы работают с сущностями через `TeamFinderDbContext`. `MatchingService` находится в папке `Projects/` и выделен на схеме для объяснения его задачи. Части Applications и Teams должны быть добавлены в общую ветку перед проверкой полного сценария.

- `ProjectService` зависит от `ApplicationRules.Close` из Applications: этот метод закрывает ожидающие заявки при завершении набора или отмене проекта.
- `ApplicationService` использует типы и matching из Projects. В модульном монолите есть взаимная зависимость на уровне типов; сервисы проектов и заявок не вызывают друг друга по кругу.
- Membership сохраняется через общий `DbContext`: принятие заявки не требует вызова `TeamService`.
- Сервисы добавляют записи через `NotificationService`. Отправка в Telegram выполняется отдельно, поэтому ошибка Telegram не должна откатывать действие пользователя.

## 6. Слои внутри модуля и путь запроса

```mermaid
flowchart LR
    C[Controller<br/>HTTP, DTO, валидация, коды ответов]
    S[Application Service<br/>сценарий, транзакция, права]
    E[Domain Entities<br/>состояния и правила]
    D[DbContext / EF Core]
    DB[(PostgreSQL)]
    C --> S --> E
    S --> D --> DB
```

Для примера — что происходит, когда владелец принимает заявку (`POST /api/applications/{id}/accept`):

1. `ApplicationsController` берёт `userId` из JWT и вызывает `ApplicationService.AcceptAsync`.
2. Сервис открывает транзакцию и блокирует строку проекта (`SELECT ... FOR UPDATE`). Ту же блокировку берут подача, отзыв, отклонение, смена состояния проекта, выход и исключение, поэтому операции одного проекта не пересекаются.
3. Проверяет правила: владелец, проект в `RECRUITING`, заявка `PENDING`, есть место.
4. Меняет статусы, создаёт `Membership`, закрывает лишние заявки, добавляет записи уведомлений.
5. Делает `COMMIT` и возвращает `200`. Во внешние каналы уведомления уйдут потом, фоновой задачей, пользователь этого не ждёт.

## 7. Уведомления

Уведомления — основная причина возвращаться в сервис: владелец должен сразу узнать о новой заявке, кандидат — о решении. Поэтому модуль сразу рассчитан на несколько каналов.

```mermaid
sequenceDiagram
    participant S as ApplicationService
    participant DB as PostgreSQL
    participant W as TelegramWorker
    participant TG as Telegram Bot API

    S->>DB: BEGIN
    S->>DB: UPDATE application, INSERT membership
    S->>DB: INSERT notifications (кому, тип, текст)
    S->>DB: COMMIT
    loop каждые несколько секунд
        W->>DB: уведомления с TelegramSentAt = null у тех, кто подключил бота
        W->>TG: sendMessage(chat_id, текст)
        W->>DB: TelegramSentAt = now (или TelegramAttempts + 1)
    end
```

Уведомление записывается в базу в той же транзакции, что и само событие (такой приём называют transactional outbox). Если транзакция откатилась — уведомления тоже нет. Если Telegram в этот момент недоступен — данные всё равно сохранены, а отправка повторится позже.

Каналы:

- в приложении — та же таблица `notifications`, её читает `GET /api/notifications`. Сделано;
- Telegram — сделано в MVP. В профиле кнопка «Подключить Telegram» даёт ссылку `t.me/<bot>?start=<одноразовый код>`, бот получает `/start <код>` и запоминает `chat_id`. Сообщения боту читаются long polling'ом (`getUpdates`), поэтому бот работает и на локальном компьютере, публичный адрес не нужен. Если `Telegram:BotToken` не задан, Telegram просто выключен;
- почта — к v1.0: обычный SMTP, письмо на email из учётной записи;
- web push — к v1.0: подписка браузера через Push API, хранится в таблице `push_subscriptions`.

## 8. MVP и v1.0

| Часть | MVP (checkpoint 3) | v1.0 (защита) |
|---|---|---|
| Регистрация, вход, JWT + refresh | ✅ | ✅ |
| Профиль, навыки, справочники | ✅ | ✅ |
| Проект с ролями одним запросом, жизненный цикл | ✅ | ✅ |
| Объяснимый matching | ✅ | ✅ |
| Заявки, машина состояний, атомарное принятие | ✅ | ✅ |
| Команда: выход, исключение, внешний контакт | ✅ | ✅ |
| Уведомления в приложении | ✅ | ✅ |
| Telegram-бот: привязка и уведомления | ✅ | ✅ |
| Email-уведомления | — | ✅ |
| Web push | — | ✅ |
| Docker Compose: frontend + API + PostgreSQL | ✅ | ✅ |

## 9. Развёртывание

```mermaid
flowchart LR
    B([Браузер]) -->|:8081| N[frontend<br/>nginx, статика SPA]
    N -->|/api → :8080| A[api<br/>ASP.NET Core]
    A -->|:5432| P[(postgres)]
```

`docker compose up -d --build` в папке backend поднимает три контейнера (папка `teamfinder-frontend` должна лежать рядом). nginx отдаёт собранный frontend и пересылает `/api` в контейнер backend, поэтому для браузера это один адрес: CORS не нужен и cookie с refresh token работает. nginx передаёт реальный IP пользователя в `X-Forwarded-For`, а backend доверяет этому заголовку только от прокси из частной сети (`ReverseProxy:TrustPrivateNetworks`). Иначе все пользователи выглядели бы для API одним адресом — адресом nginx — и делили бы один лимит попыток входа. У контейнеров стоят лимиты памяти: база и API по 512 МБ, nginx 128 МБ.

Если frontend открыт с другого адреса без прокси (например, Vite на `:5173` обращается прямо к `:5017`), backend разрешает это через CORS: список адресов задаётся в `Cors:AllowedOrigins`. Без этого браузер получает от сервера `200`, но не отдаёт ответ в JS — именно такую ошибку мы видели на checkpoint 2.

Секреты (`Jwt__SigningKey`, пароль БД, токен Telegram-бота) передаются переменными окружения из `.env`, а сам `.env` в репозиторий не попадает. Чтобы проект поднимался у преподавателя без настройки, в `docker-compose.yml` есть демо-ключ JWT по умолчанию. Он годится только для запуска на своём компьютере, для общего сервера свой ключ задаётся в `.env`.

## 10. Технологии

| Технология | Где | Зачем |
|---|---|---|
| C# / ASP.NET Core 10 | Backend | Web API, DI, аутентификация JWT Bearer |
| Entity Framework Core 10 + Npgsql | Backend | ORM, миграции, транзакции |
| PostgreSQL 16 | БД | Реляционная модель, `FOR UPDATE` для конкурентного принятия |
| React 18 + React Router + Vite | Frontend | SPA |
| Swagger UI / OpenAPI | Backend | Просмотр контракта и реализации, ручное тестирование |
| Docker / Docker Compose | Все | Одинаковое окружение |
| GitHub Actions | CI | Backend: сборка, миграции на чистой БД, тесты. Frontend: сборка и Docker-образ |
