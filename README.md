# DialogSpy — локальный архив сообщений Telegram Business

Локальный архив сообщений личных чатов Telegram Business. Python 3.11+, aiogram 3,
SQLite и systemd; архив остаётся на вашем сервере.

Бот на aiogram 3 подключается к вашему аккаунту как Business-бот (Secretary Mode) и
складывает копии сообщений из личных чатов в локальный SQLite. Всё работает на вашем
сервере: без вебхуков, облака и сторонних сервисов.

Что умеет:

- сохранять новые сообщения (`business_message`);
- хранить историю правок (`edited_business_message`) — старая и новая версии;
- помечать удалённые сообщения (`deleted_business_messages`) — Telegram присылает
  только ID, поэтому копия сохраняется заранее;
- присылать уведомления вам в личку с ботом (удаление, правка, подключение);
- скачивать медиа в `data/media/` по умолчанию (`DOWNLOAD_MEDIA=1`; можно отключить через `DOWNLOAD_MEDIA=0`);
- удалять старые записи по `RETENTION_DAYS`;
- игнорировать указанные чаты (`IGNORE_CHATS`).

Бот **ничего не отправляет в архивные чаты**: только читает и пишет вам.
Telegram Bot API позволяет скачивать файлы размером до 20 МБ; более крупные файлы
останутся в архиве как метаданные и `file_id`, но бот не сможет сохранить их локально.

---

## Что понадобится

- Telegram Premium (Business-аккаунт) и ваш аккаунт Telegram.
- Домашний сервер с Linux и Python **3.11+**.
- systemd (для автозапуска).

## 1. Создание бота

1. Откройте [@BotFather](https://t.me/BotFather), отправьте `/newbot`, задайте имя и
   username. Сохраните токен — он пойдёт в `BOT_TOKEN`.
2. В BotFather: `/mybots` → выберите бота → **Bot Settings** → включите
   **Business Mode** (в интерфейсе может называться Secretary Mode).
3. Укажите числовой `OWNER_ID` при установке. Он ограничивает использование ботом
   только вашего аккаунта; чужие подключения и события игнорируются. `OWNER_USERNAME`
   можно не задавать: имя бот получает из `business_connection`.

## 2. Подключение к аккаунту

В Telegram: **Настройки → Бизнес → Автоматизация чатов** (Chat Automation) → выберите
бота → разрешите ему доступ и отметьте чаты, которые он может видеть (нужны личные).

После подключения бот пришлёт вам «✅ Бот подключён». В этом же событии Telegram передаёт
id владельца и id личного чата с ботом — бот сохраняет их в SQLite и дальше шлёт
уведомления туда, в том числе после перезапуска.

## 3. Установка на Linux

### Автоматическая установка (рекомендуется)

1. Подготовьте сервер с Ubuntu/Debian, Python 3.11+ и systemd.
2. Установите Git и Python, затем клонируйте исходники в отдельный каталог и запустите установщик:

```bash
sudo apt update
sudo apt install -y git python3 python3-venv
mkdir -p ~/src
git clone https://github.com/plaphase/telegram-business-archive.git ~/src/telegram-business-archive
cd ~/src/telegram-business-archive
sudo bash deploy/install.sh
```

Команду установщика запускайте из каталога клона `~/src/telegram-business-archive`:
скрипт берёт исходники относительно своего расположения и копирует приложение в
`/opt/dialogspy`, где создаёт виртуальное окружение и systemd-сервис. Клон остаётся
каталогом исходников; сервис работает из `/opt/dialogspy`. Для обновления сначала
обновите клон, затем снова запустите установщик из него:

```bash
cd ~/src/telegram-business-archive
git pull
sudo bash deploy/install.sh
```

Команды обслуживания и просмотра файлов приложения выполняйте в `/opt/dialogspy`;
например, логи доступны в `/opt/dialogspy/data/bot.log`.
При первой установке установщик по шагам запросит `BOT_TOKEN` (ввод скрыт) и числовой
`OWNER_ID`. Получите токен у @BotFather командой `/newbot`, а свой Telegram ID — через
надёжный способ просмотра user ID. Токен и ID хранятся только в серверном `.env` и не
попадают в GitHub; файл `/opt/dialogspy/.env` закрыт правами доступа.

Можно задать другой каталог и имя системного пользователя перед запуском, например:

```bash
sudo INSTALL_DIR=/srv/dialogspy SERVICE_USER=dialogspy bash deploy/install.sh
```

При повторном запуске установщик обновляет файлы и перезапускает сервис, сохраняя
существующий `.env` и архив данных в выбранном `INSTALL_DIR`. Локальный `.env` из
каталога клона не копируется. Если используется нестандартный `INSTALL_DIR`, путь в
systemd-командах и логах тоже будет нестандартным.
### Ручная установка

```bash
git clone https://github.com/plaphase/telegram-business-archive.git
cd telegram-business-archive
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
nano .env                 # заполните BOT_TOKEN и числовой OWNER_ID
python main.py            # проверка запуска; остановка — Ctrl+C
```

Не публикуйте `.env` и не вставляйте токен в Issues, обсуждения или логи. Для
автозапуска вручную настройте systemd по следующему разделу.

## 4. Автозапуск (systemd)

```bash
sudo cp deploy/dialogspy.service /etc/systemd/system/dialogspy.service
sudo nano /etc/systemd/system/dialogspy.service   # User, WorkingDirectory, ExecStart
sudo systemctl daemon-reload
sudo systemctl enable --now dialogspy
```

Проверка и логи:

```bash
systemctl status dialogspy
journalctl -u dialogspy -f
tail -f /opt/dialogspy/data/bot.log
```

Перезапуск после изменения `.env`: `sudo systemctl restart dialogspy`.

## 5. Где архив и как смотреть

База: `data/archive.db`. Удобно через `sqlite3`:

```bash
sqlite3 data/archive.db
```

Таблицы:

- `msgs` — сообщения: `chat_id, chat_title, msg_id, sender_id, sender_name, date, kind,
  text, caption, reply_to_msg_id, edited_at, deleted_at` (+ служебные `sender_username`,
  `file_id`, `file_name`, `file_size`, `sticker_emoji`, `media_path`);
- `edits` — история правок: `chat_id, msg_id, old_text, new_text, edited_at`;
- `connections` — история подключений бота к аккаунту.

`kind` может быть: `text`, `photo`, `video`, `voice`, `video_note`, `document`,
`sticker`, `audio`, `location`, `contact`, `other`. Дата хранится в ISO (UTC).

### Примеры SQL

Удалённые за последнюю неделю:

```sql
SELECT chat_title, sender_name, text, caption, date
  FROM msgs
 WHERE deleted_at IS NOT NULL
   AND date(date) >= date('now', '-7 days')
 ORDER BY date DESC;
```

История правок конкретного сообщения:

```sql
SELECT old_text, new_text, edited_at
  FROM edits
 WHERE chat_id = 123456789 AND msg_id = 42
 ORDER BY edited_at;
```

Топ-10 чатов по числу сообщений:

```sql
SELECT chat_title, COUNT(*) AS cnt
  FROM msgs
 GROUP BY chat_id
 ORDER BY cnt DESC
 LIMIT 10;
```

Поиск по тексту и подписям:

```sql
SELECT chat_title, sender_name, date, COALESCE(text, caption) AS body
  FROM msgs
 WHERE text LIKE '%договор%' OR caption LIKE '%договор%'
 ORDER BY date DESC;
```

Все сообщения одного чата:

```sql
SELECT msg_id, sender_name, date, kind, text, caption, deleted_at
  FROM msgs
 WHERE chat_id = 123456789
 ORDER BY msg_id;
```

Последнее подключение бота:

```sql
SELECT user_name, is_enabled, connected_at
  FROM connections
 ORDER BY connected_at DESC
 LIMIT 5;
```

## 6. Как выглядят уведомления

HTML-сообщение в личку с ботом, без превью ссылок. Удаление:

> 🗑 **Сообщение удалено**
> 👤 Отправитель: Иван Петров @ivan_p
> 💼 Владельцу: @my_account
> 📎 Тип: ✉️ Текст
> 🕐 23.11.2026 14:05:11 (МСК, UTC+3)
>
> Привет, встретимся в 19:00?

Правка:

> ✏️ **Сообщение изменено**
> 👤 Отправитель: Иван Петров @ivan_p
> 💼 Владельцу: @my_account
> 📎 Тип: ✉️ Текст
> 🕐 23.11.2026 14:07:02 (МСК, UTC+3)
>
> Было: ~~встретимся в 19:00?~~
> Стало: встретимся в 20:00?

Подключение:

> ✅ **Бот подключён**
> 👤 Отправитель: Вы @my_account
> 💼 Владельцу: @my_account
> 🕐 23.11.2026 13:59:40 (МСК, UTC+3)
>
> Бизнес-бот подключён к аккаунту и готов сохранять сообщения.

## 7. Резервная копия

База в режиме WAL, поэтому копируйте её при остановленном сервисе:

```bash
sudo systemctl stop dialogspy
cp data/archive.db data/archive-$(date +%F).db
sudo systemctl start dialogspy
```

Можно просто периодически копировать весь каталог `data/` — при остановленном сервисе
это безопасно.

## 8. Важные ограничения и безопасность

- Бот видит **только личные чаты**, которые вы разрешили при подключении, и **только
  сообщения, отправленные/полученные после подключения**. Историю до подключения
  Telegram не отдаёт — обойти это нельзя.
- В архиве лежат чужие персональные данные. Не держите `data/` в публичной папке или
  в синхронизируемом облачном каталоге, ограничьте доступ:
  `chmod 700 data && chmod 600 data/archive.db`.
- `.env`, `.cloud-attachments/`, `.freebuff/`, `data/`, журналы и базы исключены через `.gitignore` и не публикуются в репозитории.
- Бот не отвечает в чатах и не меняет их содержимое.

## 9. Проверка Browserless (Playwright)

Необязательный пример: Playwright подключается к управляемому браузеру Browserless по CDP.
Боту он не нужен — это отдельный скрипт, который проверяет, что Browserless отвечает.

1. Зарегистрируйтесь на [browserless.io](https://browserless.io/) и скопируйте API-токен
   со страницы [account](https://browserless.io/account/).
2. Впишите его в `.env` рядом с `BOT_TOKEN`:

   ```
   BROWSERLESS_TOKEN=ваш_токен
   ```

3. Запустите скрипт (Playwright ставится один раз вместе с зависимостями):

   ```bash
   pip install -r requirements.txt
   python browserless_check.py
   ```

   При автоматической установке зависимости уже стоят в venv сервиса:
   `sudo /opt/dialogspy/.venv/bin/python /opt/dialogspy/browserless_check.py`.
   Файл `.env` скрипт ищет рядом с собой, поэтому запускать можно из любого каталога.

Скрипт открывает `https://example.com/` в браузере Browserless и печатает заголовок:
`Browserless ответил, заголовок страницы: Example Domain`. При ошибке он печатает причину
(токен в выводе скрыт) и завершается с кодом 1. Локальный Chromium не нужен: браузер
работает на стороне Browserless. Адрес по умолчанию —
`wss://production-sfo.browserless.io`; для европейского региона поменяйте константу
`BROWSERLESS_URL` в `browserless_check.py`.

## Структура проекта

```
main.py                 запуск, логирование, long polling, retention
config.py               чтение .env и проверка настроек
db.py                   SQLite (aiosqlite, WAL, схема)
handlers.py             бизнес-события Telegram
notifications.py        HTML-уведомления в личку
browserless_check.py     пример подключения Playwright к Browserless
requirements.txt        aiogram, aiosqlite, python-dotenv, playwright
.env.example            шаблон настроек
deploy/dialogspy.service  systemd-юнит
```
