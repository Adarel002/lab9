# Definition of Done (Documentation)

## 1. Типи змін, для яких DoD застосовується

- зміна існуючого API-ендпоінта (контракту запиту/відповіді);
- додавання нового API-ендпоінта;
- зміна UI-компонента;
- нефункціональні зміни (інфраструктура, продуктивність, безпека — впливають на ISD/SSD, але не на контракт API чи UI).

## 2. Обов'язкові дії та перевірки за типом змін

| Тип зміни | Обов'язкові дії | Автоматизована перевірка |
|---|---|---|
| Додано новий API-ендпоінт | Додати шлях у `docs/api/openapi.yaml` (paths, schemas, responses); оновити [api-contract.md](api/api-contract.md) | OpenAPI validation (`redocly lint`) у CI |
| Змінено існуючий response/request | Оновити відповідну схему в `openapi.yaml`; перегенерувати Swagger UI | OpenAPI validation + перегенерація Swagger UI в CI |
| Змінено UI-компонент | Додати або оновити відповідну `.stories.tsx`; описати новий стан у [storybook.md](ui/storybook.md) | Storybook build у CI |
| Додано новий UI-компонент | Створити Story з мінімум 2 станами (базовий + альтернативний: error/disabled/loading) | Storybook build у CI |
| Breaking change в API | Підвищити major-версію документації; оновити `info.version` в `openapi.yaml`; створити Git-тег `docs-vX.0.0` | Version tag check у CI |
| Нефункціональна зміна (інфраструктура/продуктивність) | Оновити [ISD.md](architecture/ISD.md) або відповідний розділ [SSD.md](architecture/SSD.md) | MkDocs build (lint посилань) у CI |

## 3. Перевірювані критерії готовності

- **Що має існувати:** для кожної зміни API — оновлений `openapi.yaml`,
  що проходить лінтер без помилок; для кожної зміни UI — Story-файл з
  щонайменше двома станами компонента.
- **У якому вигляді:** API-документація — YAML-файл за специфікацією
  OpenAPI 3.0; UI-документація — TSX-файл формату Storybook CSF; CI/CD та
  DoD — Markdown-документи в `docs/`.
- **Де це перевіряється:** автоматично в GitHub Actions
  ([ci-cd-docs.md](ci-cd-docs.md)) на кожен `pull_request` у `main`; pull
  request не може бути змерджено, якщо хоча б один з кроків (`Validate
  OpenAPI specification`, `Build Swagger UI`, `Build Storybook`, `Build
  static documentation site`) завершився з помилкою.

## Definition of Done (текстовий формат)

- Будь-яка зміна API повинна бути відображена в OpenAPI-специфікації.
- Swagger UI повинен успішно перегенеруватись без помилок валідації.
- Зміни UI вимагають оновленої або нової Storybook story.
- Збірка документації (MkDocs + Swagger UI + Storybook) повинна проходити
  без помилок.
- Breaking change в API не може бути змерджено без відповідного підвищення
  major-версії документації.
