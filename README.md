# CarePoint — веб-приложение для управления записями на приём

Flask-приложение для записи пациентов к врачам: создание, редактирование и удаление
записей, фильтры по дате/статусу/поиску, статистика загрузки врачей, health-check и
метрики Prometheus. Разворачивается в Docker-контейнере на Render (free plan).

- Репозиторий: https://github.com/qlwzxc/carepoint-agent
- Публичный URL: https://carepoint-agent.onrender.com

## Возможности

- Запись на приём с серверной валидацией (ФИО, телефон, дата, время, врач)
- Защита от двойной записи к одному врачу на одно время
- Управление статусами записей (Запланирована / Состоялась / Отменена)
- Поиск и фильтрация, сводная статистика
- `GET /health` — проверка приложения и БД
- `GET /metrics` — метрики в формате Prometheus

## Стек

- Python 3.12, Flask, gunicorn
- SQLite
- Prometheus client
- Docker
- Render (Web Service, free plan)
- GitHub Actions (`.github/workflows/ci-cd.yml`)

## Структура проекта

```
carepoint-agent/
├── app.py                      # Flask-приложение, маршруты, валидация, /health, /metrics
├── templates/index.html        # интерфейс
├── static/style.css            # стили
├── requirements.txt            # зависимости Python
├── Dockerfile                  # образ приложения (gunicorn, порт из $PORT)
├── render.yaml                 # Blueprint для Render (free Docker Web Service)
├── .github/workflows/ci-cd.yml # CI/CD
├── .gitignore
└── README.md
```

## Требования

- Аккаунт GitHub с репозиторием проекта
- Аккаунт Render (free plan)
- Render API key — только для управления через API (Dashboard → Account Settings → API Keys)
- Локально: Python 3.12+ или Docker

## Переменные окружения

| Переменная | Назначение | Где задаётся |
|---|---|---|
| `SECRET_KEY` | Ключ подписи сессий Flask | Render: `generateValue: true` в `render.yaml` |
| `DB_PATH` | Путь к файлу SQLite | `carepoint.db` по умолчанию |
| `PORT` | Порт приложения | Render задаёт автоматически, Dockerfile читает `${PORT:-10000}` |
| `RENDER_API_KEY` | Доступ к Render REST API | Только в локальной сессии терминала или в секретах CI. В репозиторий не коммитится |

Задать ключ в текущей сессии PowerShell (значение не печатать и не коммитить):

```powershell
$env:RENDER_API_KEY = "<YOUR_RENDER_API_KEY>"
```

Приложение само по себе не требует `RENDER_API_KEY` — он нужен только для
развёртывания и управления сервисом через API.

## Локальный запуск

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:PORT = "8000"
python app.py
```

Или через Docker:

```powershell
docker build -t carepoint-agent .
docker run --rm -p 8000:8000 -e PORT=8000 carepoint-agent
```

Проверка: http://localhost:8000/health и http://localhost:8000/metrics

## Деплой на Render

### Вариант A — Blueprint (`render.yaml`), рекомендуется

1. Убедись, что `render.yaml` находится в корне ветки `main` и запушен на GitHub.
2. В Render Dashboard: **New → Blueprint**.
3. Выбери репозиторий `carepoint-agent` и ветку `main`, нажми **Apply**.
4. Render создаст бесплатный Docker Web Service `carepoint-agent`:
   - runtime: docker, Dockerfile: `./Dockerfile`
   - health check path: `/health`
   - autoDeploy: включён (каждый push в `main` запускает новый деплой)
   - `SECRET_KEY` генерируется автоматически, в репозитории секретов нет.

Текущий сервис создан вручную через API из публичного repo URL (без GitHub App),
поэтому после push деплой запускается через API или кнопкой Deploy — см. раздел
«Автодеплой».

### Вариант B — Render REST API

Все примеры — PowerShell, ключ берётся из переменной окружения и не выводится.

```powershell
$headers = @{
  Authorization  = "Bearer $env:RENDER_API_KEY"
  "Content-Type" = "application/json"
}
```

1. Получить `ownerId`:

```powershell
Invoke-RestMethod -Uri "https://api.render.com/v1/owners" -Headers $headers |
  ForEach-Object { $_.owner.id }
```

2. Создать бесплатный Docker Web Service:

```powershell
$body = @{
  type         = "web_service"
  name         = "carepoint-agent"
  ownerId      = "<YOUR_OWNER_ID>"
  repo         = "https://github.com/<YOUR_GITHUB_USER>/carepoint-agent"
  branch       = "main"
  autoDeploy   = "yes"
  serviceDetails = @{
    runtime             = "docker"
    env                 = "docker"
    plan                = "free"
    region              = "oregon"
    healthCheckPath     = "/health"
    envSpecificDetails  = @{
      dockerfilePath = "./Dockerfile"
      dockerContext  = "."
    }
  }
} | ConvertTo-Json -Depth 6

$service = Invoke-RestMethod -Method Post -Uri "https://api.render.com/v1/services" `
  -Headers $headers -Body $body
$service.service.id
```

`<YOUR_OWNER_ID>` и `<YOUR_GITHUB_USER>` — плейсхолдеры. Реальный ключ в команды и
файлы не записывается.

3. Дождаться деплоя (статус `live`):

```powershell
Invoke-RestMethod -Uri "https://api.render.com/v1/services/<SERVICE_ID>/deploys?limit=1" `
  -Headers $headers |
  ForEach-Object { $_.deploy.status }
```

4. Проверить приложение:

```powershell
curl.exe -s -w "`nHTTP %{http_code}`n" https://<SERVICE_SLUG>.onrender.com/health
curl.exe -s -w "`nHTTP %{http_code}`n" https://<SERVICE_SLUG>.onrender.com/metrics
```

### Автодеплой

- Если репозиторий подключён к Render через GitHub App (Blueprint или ручное
  подключение в Dashboard), `autoDeploy` запускает деплой при каждом push в `main`:

```powershell
git add .
git commit -m "Update app"
git push origin main
```

- Если сервис создан из **публичного репозитория по URL** без Git-подключения
  (GitHub webhook отсутствует), push сам по себе деплой не запускает. В этом случае
  используй кнопку **Deploy** в Dashboard или API:

```powershell
Invoke-RestMethod -Method Post `
  -Uri "https://api.render.com/v1/services/<SERVICE_ID>/deploys" `
  -Headers $headers -Body '{"clearCache":"do_not_clear"}'
```

## Проверка работоспособности

Ожидаемый ответ `/health` (HTTP 200):

```json
{"application":"CarePoint","database":"ok","status":"healthy","uptime_seconds":42}
```

`/metrics` возвращает метрики Prometheus, включая:

- `carepoint_http_requests_total`
- `carepoint_app_up 1.0`
- `process_start_time_seconds`, `python_info` и стандартные метрики процесса

## Перезапуск и повторный деплой через API

```powershell
# Рестарт без пересборки
Invoke-RestMethod -Method Post `
  -Uri "https://api.render.com/v1/services/<SERVICE_ID>/restart" -Headers $headers

# Новый деплой текущего коммита
Invoke-RestMethod -Method Post `
  -Uri "https://api.render.com/v1/services/<SERVICE_ID>/deploys" `
  -Headers $headers -Body '{"clearCache":"do_not_clear"}'
```

## Ограничения free plan

- Сервис засыпает после ~15 минут простоя; первый запрос после сна отвечает 30–60 секунд.
- Нет постоянного диска: файл SQLite (`carepoint.db`) эфемерный и обнуляется при
  редеплое/рестарте. Для продакшена используй Render PostgreSQL или платный persistent disk.
- Бесплатный лимит — 750 часов инстанса в месяц на аккаунт.

## Диагностика

- Статус и логи деплоя: Dashboard → сервис → **Logs**, либо API
  `GET /v1/services/<SERVICE_ID>/deploys`.
- Если из твоей сети `api.render.com` недоступен (обрыв TLS), используй VPN или
  другую разрешённую сеть. Не отправляй `RENDER_API_KEY` через сторонние
  CORS-прокси и не публикуй его в открытых сервисах.

## Текущий деплой

- Service ID: `srv-dcdschnlot8c739jaetg`
- Dashboard: https://dashboard.render.com/web/srv-dcdschnlot8c739jaetg
- URL: https://carepoint-agent.onrender.com
