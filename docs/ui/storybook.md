# UI-документація (Storybook)

Цей розділ описує візуальну документацію двох UI-компонентів frontend SPA,
що споживає API, описаний у [openapi.yaml](../api/openapi.yaml).

## Обрані компоненти

1. **BookingButton** — кнопка підтвердження бронювання, що відображає
   стан запиту `POST /bookings`.
2. **SeatStatusBadge** — індикатор статусу місця/бронювання, що відображає
   значення поля `status` зі схеми `Booking` (`pending`, `confirmed`,
   `cancelled`, `expired`).

## 1. BookingButton

Story-файл: `src/components/BookingButton/BookingButton.stories.tsx`

| Story | Опис стану |
|---|---|
| `Default` | Кнопка активна, готова до натискання, відповідає очікуванню вільного відгуку `201 Created` |
| `Loading` | Кнопка в стані очікування відповіді від `POST /bookings` |
| `Disabled` | Кнопка неактивна — немає вільних місць (`available_seats = 0`) |
| `Error` | Відображає помилку після відповіді `409 Conflict` (місце вже заброньовано) |

```tsx
// BookingButton.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { BookingButton } from './BookingButton';

const meta: Meta<typeof BookingButton> = {
  title: 'Booking/BookingButton',
  component: BookingButton,
};
export default meta;

type Story = StoryObj<typeof BookingButton>;

export const Default: Story = {
  args: { label: 'Забронювати', state: 'idle' },
};

export const Loading: Story = {
  args: { label: 'Забронювати', state: 'loading' },
};

export const Disabled: Story = {
  args: { label: 'Немає місць', state: 'disabled' },
};

export const Error: Story = {
  args: { label: 'Забронювати', state: 'error', errorMessage: 'Місце вже заброньовано' },
};
```

## 2. SeatStatusBadge

Story-файл: `src/components/SeatStatusBadge/SeatStatusBadge.stories.tsx`

| Story | Опис стану | Відповідний `status` з API |
|---|---|---|
| `Pending` | Жовтий індикатор, бронювання дійсне 15 хв | `pending` |
| `Confirmed` | Зелений індикатор, оплата пройшла | `confirmed` |
| `Expired` | Сірий індикатор, час вийшов (FR-03, обмеження SSD) | `expired` |
| `Cancelled` | Червоний індикатор, скасовано користувачем (FR-05) | `cancelled` |

```tsx
// SeatStatusBadge.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { SeatStatusBadge } from './SeatStatusBadge';

const meta: Meta<typeof SeatStatusBadge> = {
  title: 'Booking/SeatStatusBadge',
  component: SeatStatusBadge,
};
export default meta;

type Story = StoryObj<typeof SeatStatusBadge>;

export const Pending: Story = { args: { status: 'pending' } };
export const Confirmed: Story = { args: { status: 'confirmed' } };
export const Expired: Story = { args: { status: 'expired' } };
export const Cancelled: Story = { args: { status: 'cancelled' } };
```

## Навіщо потрібен Storybook

Storybook ізолює UI-компонент від бізнес-логіки застосунку та дозволяє
переглядати всі його стани (включно з error/loading/disabled) без
розгортання повного фронтенду чи виклику реального API. Це дозволяє
дизайнерам та QA перевіряти відповідність UI контракту API (наприклад,
переконатись, що всі значення enum `status` зі схеми `Booking` мають
візуальне відображення) ще до інтеграційного тестування.

Статична збірка Storybook (`storybook build`) публікується в CI/CD поряд
зі Swagger UI — див. [ci-cd-docs.md](../ci-cd-docs.md).
