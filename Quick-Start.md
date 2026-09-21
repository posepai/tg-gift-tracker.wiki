# Быстрый старт

Есть два режима: **демо** (без юзербота, на выдуманных данных) и **полный запуск** (с настоящим маркетом).

## 1. Демо: посмотреть, как выглядит бот

Нужны файлы `demo_bot.py`, `bot.py` и `schema.py` и токен **тестового** бота (создай нового у @BotFather командой `/newbot`; токен боевого бота не используй, два процесса на одном токене конфликтуют).

```
pip install aiogram aiosqlite
export BOT_TOKEN=токен_тестового_бота
python demo_bot.py
```

Открой бота и нажми `/start`. Команда `/alerts` присылает примеры алертов. Данные выдуманные и живут в памяти, при перезапуске сбрасываются.

### Если ты на телефоне (Termux)

В Termux `aiogram` не ставится: ему нужен `pydantic-core`, который собирается на Rust, а под Android он не собирается. Обходной путь, Ubuntu внутри Termux:

```
pkg install proot-distro
proot-distro install ubuntu
proot-distro login ubuntu --bind $HOME:/mnt/h
```

Дальше команды выполняются уже внутри Ubuntu:

```
apt update && apt install -y python3 python3-venv
python3 -m venv /root/venv
source /root/venv/bin/activate
pip install aiogram aiosqlite
cd /mnt/h
export BOT_TOKEN=токен_тестового_бота
python demo_bot.py
```

Файлы бота должны лежать в домашней папке Termux, внутри Ubuntu она видна как `/mnt/h`. Остановить бота: Ctrl+C.

## 2. Полный запуск

**Ключи.**
- `API_ID` и `API_HASH`: https://my.telegram.org (лучше на **отдельном** аккаунте).
- `BOT_TOKEN`: у @BotFather.

**Сессия юзербота (один раз).**

```
pip install -U telethon aiosqlite
export TG_API_ID=... TG_API_HASH=...
python gift_watcher.py login
```

Команда спросит телефон, код и пароль 2FA и напечатает `TG_STRING_SESSION`. Это ключ от аккаунта: никому не показывай и в репозиторий не клади.

**Проверка воркера.**

```
export TG_STRING_SESSION=...
python gift_watcher.py once
```

Первый запуск делает только снимок маркета и занимает несколько минут (пауза между запросами 1,5 секунды). В конце печатаются нижние цены по коллекциям и самые дешёвые лоты.

**Постоянная работа (Railway).**

1. New Project → Deploy from GitHub repo.
2. Variables: `TG_API_ID`, `TG_API_HASH`, `TG_STRING_SESSION`, `BOT_TOKEN`, `ADMIN_IDS` (твой Telegram id), `DB_PATH=/data/gifts.db`.
3. Add Volume с путём монтирования `/data`. Без него база (подписки и история владельцев) пропадёт при каждом деплое.
4. Start command: `python bot.py` (в репозитории есть `Procfile`).
5. Открой бота и нажми `/start`.

Воркер и бот работают в одном процессе и делят одну SQLite-базу.

## Переменные окружения

| Переменная | По умолчанию | Смысл |
|---|---|---|
| `TG_API_ID`, `TG_API_HASH` | нет | ключи с my.telegram.org |
| `TG_STRING_SESSION` | нет | строка сессии из `login` |
| `BOT_TOKEN` | нет | токен бота |
| `ADMIN_IDS` | пусто | id через запятую: получают все события |
| `DB_PATH` | `gifts.db` | путь к базе |
| `POLL_SECONDS` | 60 | пауза между циклами воркера |
| `TOP_N` | 20 | сколько дешёвых лотов брать по коллекции |
| `MIN_DROP_PCT` | 5 | порог падения цены для события, % |
| `REQUEST_DELAY` | 1.5 | пауза между запросами к Telegram, лучше не уменьшать |
| `DEEP_EVERY` | 10 | раз в N циклов перечитывать все коллекции с лотами |
| `WATCH_GIFT_IDS` | пусто | id коллекций (через запятую), которые опрашивать каждый цикл |
| `ALERT_POLL` | 5 | как часто бот проверяет новые события, сек |
| `ICONS` | пусто | премиум-иконки: `роль:ID` через запятую (нужен Premium у владельца бота) |
