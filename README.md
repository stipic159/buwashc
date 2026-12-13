# buwashc

Adds short commands and message effects to regular Telegram accounts, built with TypeScript and [GramJS](https://gram.js.org/).

Telegram channel: [t.me/buwashc](https://t.me/buwashc)

---

## Features

- `/p <text>` — animates a message character-by-character with a customizable cursor symbol (`cursor_symbol`) and speed (`typing_speed`).
- Built-in RU/EN localization via `i18n-js` and structured logging with `pino`.
- Persistent MTProto session storage via `StoreSession`.

## Requirements

- Node.js 22+
- Yarn 4 (`corepack enable`)
- Telegram API credentials (`api_id` and `api_hash` from [my.telegram.org](https://my.telegram.org))

## Quick Start

1. Install dependencies:
   ```sh
   yarn install
   ```

2. Create a `.env` file in the project root:
   ```env
   TELEGRAM_ID_API=123456
   TELEGRAM_HASH_API=your_api_hash
   TELEGRAM_NUMBER_PHONE=+79990000000
   LOG_LEVEL=info
   LANGUAGE=en
   ```

3. Optionally adjust `config.json`:
   ```json
   {
     "cursor_symbol": "|",
     "typing_speed": "0.11"
   }
   ```
   > `cursor_symbol` must be a single character; `typing_speed` must be a number strictly between `0.1` and `1`.

4. Build and run:
   ```sh
   yarn start
   ```

---

## Русская версия

Расширение для обычных аккаунтов Telegram на TypeScript и GramJS, добавляющее короткие команды.

### Команды и возможности

- `/p <текст>` — анимирует вывод сообщения посимвольно с настраиваемым курсором (`cursor_symbol`) и скоростью печати (`typing_speed`).
- Локализация интерфейса (`en` / `ru`) через `i18n-js` и логирование на `pino`.
- Сохранение сессии в локальной директории `.sessions_<phone>`.

### Запуск

1. Установите зависимости: `yarn install`.
2. Создайте `.env` с переменными `TELEGRAM_ID_API`, `TELEGRAM_HASH_API`, `TELEGRAM_NUMBER_PHONE` (опционально `LOG_LEVEL` и `LANGUAGE=ru`).
3. При необходимости настройте `config.json` (`cursor_symbol` — 1 символ, `typing_speed` — число от `0.1` до `1`, не включая границы).
4. Запустите проект: `yarn start`.
