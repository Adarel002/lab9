# Документація проекту: REST API сервіс для бронювання квитків

Цей репозиторій містить документацію проекту у форматі Documentation as Code (DaC).

## Навігація

### Архітектура (ЛР-7/8)
- [System Specification (SSD)](architecture/SSD.md)
- [Software Design (SDD)](architecture/SDD.md)
- [Infrastructure (ISD)](architecture/ISD.md)

### Забезпечення якості (ЛР-8)
- [Test Strategy](quality/test-strategy.md)
- [Traceability Matrix](quality/traceability-matrix.md)

### API та UI документація (ЛР-9)
- [API as a Contract](api/api-contract.md)
- [OpenAPI Specification](api/openapi.yaml)
- [Swagger: валідація, UI, SDK](api/swagger.md)
- [UI-документація (Storybook)](ui/storybook.md)
- [CI/CD Pipeline документації](ci-cd-docs.md)
- [Definition of Done](definition-of-done.md)
- [Контрольні питання](control-questions.md)

## Single Source of Truth (SSOT)

- **Вимоги (Функціональні та нефункціональні):** Єдиним джерелом істини є `SSD.md`. Усі функціональні вимоги описуються виключно там. Матриця простежуваності посилається лише на ідентифікатори вимог (напр., FR-01).
- **Архітектура:** Єдиним джерелом істини для структури мікросервісів та описів API є `SDD.md`.
- **Контракт API:** Єдиним джерелом істини для ендпоінтів, схем запитів/відповідей та кодів помилок є `api/openapi.yaml`. Будь-яка зміна API повинна спершу відображатись там (підхід API-first).

## Правила версійності та актуалізації

- Версія документації `v1.0` відповідає поточному стабільному релізу системи.
- При зміні бізнес-вимог або додаванні нових ендпоінтів API, розробник зобов'язаний оновити відповідний Markdown-файл (або `openapi.yaml`) у тій самій гілці (Pull Request), що й код — це є частиною [Definition of Done](definition-of-done.md).
- Детальний опис автоматизації публікації документації та політики версіонування — у [ci-cd-docs.md](ci-cd-docs.md).
