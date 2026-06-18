# Swagger: валідація, інтерактивна документація, SDK

## 1. Валідація специфікації у Swagger Editor

Файл [`openapi.yaml`](openapi.yaml) перевіряється у [Swagger Editor](https://editor.swagger.io/)
перед кожним merge у `main`. Валідація виконується у двох режимах:

- **локально** — розробник вставляє вміст файлу в Swagger Editor або
  запускає Docker-образ `swaggerapi/swagger-editor`;
- **автоматизовано в CI** — за допомогою CLI-інструменту
  `@redocly/cli` (`redocly lint docs/api/openapi.yaml`), що реалізує ту
  саму схему валідації, що і Swagger Editor (детальніше — у
  [ci-cd-docs.md](../ci-cd-docs.md)).

Приклад команди локальної валідації:

```bash
npx @redocly/cli lint docs/api/openapi.yaml
```

## 2. Генерація Swagger UI

Swagger UI генерується з `openapi.yaml` за допомогою Docker-образу
`swaggerapi/swagger-ui` та інтегрується в загальний сайт документації поряд
з MkDocs-сторінками.

```bash
docker run -p 8081:8080 \
  -e SWAGGER_JSON=/spec/openapi.yaml \
  -v $(pwd)/docs/api:/spec \
  swaggerapi/swagger-ui
```

Swagger UI дозволяє виконувати тестові запити до API без використання
сторонніх клієнтів: розробник або тестувальник може відкрити, наприклад,
ендпоінт `POST /bookings`, передати JWT у заголовку `Authorization`,
заповнити тіло запиту за схемою `CreateBookingRequest` і одразу отримати
реальну відповідь сервісу — включно з кодами `201`, `400`, `401`, `409`,
описаними в специфікації.

У CI/CD статична збірка Swagger UI публікується разом з іншою
документацією (див. [ci-cd-docs.md](../ci-cd-docs.md), крок "Build Swagger
UI").

## 3. Генерація клієнтського SDK (опційно)

Для типобезпечної інтеграції з frontend SPA передбачена генерація
TypeScript-клієнта за допомогою `openapi-generator-cli`:

```bash
npx @openapitools/openapi-generator-cli generate \
  -i docs/api/openapi.yaml \
  -g typescript-fetch \
  -o sdk/ts-client
```

Згенерований SDK не публікується автоматично в CI цього проєкту (це
винесено в backlog), однак команда стандартизована й описана тут, щоб
будь-який розробник міг локально отримати актуальний клієнт одразу після
зміни специфікації.

## 4. Альтернатива: генерація документації з коду

Оскільки backend реалізовано на **FastAPI** (див. [SDD](../architecture/SDD.md)),
фреймворк дозволяє автоматично генерувати OpenAPI-схему безпосередньо з
коду (`/openapi.json`, вбудований Swagger UI на `/docs`). У цьому проєкті
обрано протилежний підхід — **API-first**: специфікація `openapi.yaml`
є первинним джерелом істини, а контракти FastAPI-роутів повинні відповідати
їй. Це дозволяє узгоджувати контракт API з frontend-командою ще до
реалізації бекенд-логіки.
