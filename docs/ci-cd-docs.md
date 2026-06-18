# Documentation CI/CD Pipeline

## 1. Артефакти документації, що підлягають автоматичній генерації

| Артефакт | Джерело | Інструмент генерації |
|---|---|---|
| API-документація | [`docs/api/openapi.yaml`](api/openapi.yaml) | Swagger UI (Docker-образ `swaggerapi/swagger-ui`) |
| UI-документація | `src/components/**/*.stories.tsx` | Storybook (`storybook build`) |
| Загальний сайт документації | `docs/**/*.md` (ЛР-8: SSD, SDD, ISD, test-strategy, traceability-matrix + нові розділи ЛР-9) | MkDocs Material (`mkdocs build`) |

## 2. Тригери генерації

| Тригер | Дія |
|---|---|
| `push` у будь-яку `feature/*` гілку | Збірка + валідація (без публікації) — швидкий feedback розробнику |
| `merge` (pull request) у `main` | Збірка + валідація + публікація на GitHub Pages |

## 3. Послідовність кроків pipeline

```yaml
# .github/workflows/docs.yml
name: Documentation CI/CD

on:
  push:
    branches: ["feature/**"]
  pull_request:
    branches: ["main"]
  merge_group:
    branches: ["main"]

jobs:
  build-and-validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate OpenAPI specification
        run: npx @redocly/cli lint docs/api/openapi.yaml

      - name: Build Swagger UI
        run: |
          docker run --rm \
            -v ${{ github.workspace }}/docs/api:/spec \
            -v ${{ github.workspace }}/site/api:/out \
            swaggerapi/swagger-ui-watcher-export \
            --spec /spec/openapi.yaml --out /out

      - name: Build Storybook
        run: |
          npm ci
          npm run build-storybook -- --output-dir site/ui

      - name: Build static documentation site (MkDocs)
        run: |
          pip install mkdocs-material
          mkdocs build --site-dir site

      - name: Publish to GitHub Pages
        if: github.ref == 'refs/heads/main' && github.event_name != 'pull_request'
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./site
```

Кроки виконуються послідовно в одному job, оскільки кожен наступний крок
залежить від артефактів попереднього (наприклад, build Swagger UI має
завершитись без помилок lint, перш ніж сайт буде зібрано в єдину структуру
`site/`). На `push` у `feature/*` та на `pull_request` етап **Publish**
пропускається (`if`-умова) — виконується лише збірка та валідація, що дає
розробнику швидкий feedback без впливу на production-документацію.

## 4. Місце публікації та структура URL

Документація публікується на **GitHub Pages** з гілки, що генерується дією
`peaceiris/actions-gh-pages` (`gh-pages`).

| Розділ сайту | URL |
|---|---|
| Головна сторінка (MkDocs) | `https://<org>.github.io/ticket-booking-docs/` |
| Архітектура / якість (ЛР-8) | `https://<org>.github.io/ticket-booking-docs/architecture/...` |
| Swagger UI (API) | `https://<org>.github.io/ticket-booking-docs/api/` |
| Storybook (UI) | `https://<org>.github.io/ticket-booking-docs/ui/` |

Структура каталогу `site/` після збірки:

```
site/
├── index.html              # MkDocs (README, SSD, SDD, ISD, ...)
├── architecture/
├── quality/
├── api/                     # зібраний Swagger UI
└── ui/                      # зібраний Storybook
```

## 5. Політика версіонування документації

- Версія документації **відповідає версії продукту** (semver, наприклад
  `v1.0.0` документації публікується разом із релізом `v1.0.0` API).
  Версія прописана в `info.version` файлу [`openapi.yaml`](api/openapi.yaml)
  та в releases репозиторію.
- **Breaking change** в API (видалення/перейменування поля, зміна типу
  даних, зміна обов'язковості параметра) вимагає підвищення **major**-версії
  документації (`v1.x.x → v2.0.0`) одночасно зі сторінкою/тегом у Git.
- **Non-breaking** зміни (новий ендпоінт, нове опціональне поле) підвищують
  **minor**-версію (`v1.0.0 → v1.1.0`).
- Виправлення помилок у тексті документації без зміни контракту підвищують
  **patch**-версію (`v1.0.0 → v1.0.1`).
- Кожна published-версія документації позначається Git-тегом
  (`docs-v1.1.0`), що дозволяє за потреби розгорнути архівну версію сайту
  для застарілих клієнтів API.
