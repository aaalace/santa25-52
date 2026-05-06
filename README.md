# santa25-52

## Настройка окружения

Скопируй `.env.xmpl` в `.env` и заполни переменные:

```bash
cp .env.xmpl .env
```

| Переменная    | Описание                            |
|---------------|-------------------------------------|
| `BOT_TOKEN`   | Токен Telegram-бота (от @BotFather) |
| `START_ROUND` | Дата/время начала раунда            |
| `DB_HOST`     | Хост PostgreSQL                     |
| `DB_PORT`     | Порт PostgreSQL (обычно `5432`)     |
| `DB_USER`     | Пользователь БД                     |
| `DB_PASSWORD` | Пароль БД                           |
| `DB_NAME`     | Имя базы данных                     |

## Запуск

### Docker Compose (рекомендуется)

Запускает бота и PostgreSQL одной командой:

```bash
docker-compose up --build
```

### Локально

Требуется Go 1.23+ и запущенный PostgreSQL.

```bash
# Установить зависимости
go mod download

# Запустить
go run ./cmd

# Или собрать и запустить бинарник
go build -o santa25-52 ./cmd
./santa25-52
```
