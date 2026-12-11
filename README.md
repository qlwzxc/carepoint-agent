# CarePoint - веб-приложение для управления записями на приём.

## 1. Исходный код проекта
GitHub-репозиторий: https://github.com/qlwzxc/carepoint-agent

## 2. Развёрнутое приложение
Публичная ссылка: https://carepoint-agent.onrender.com/

## 3. Проверка работоспособности
Health-check: https://carepoint-agent.onrender.com/health

## 4. Метрики приложения
Метрики в формате Prometheus: https://carepoint-agent.onrender.com/metrics

## 5. Воспроизводимый деплой и CI/CD
Конфигурация бесплатного Docker Web Service описана в `render.yaml` (Blueprint).
Управление и деплой также выполняются через Render REST API (`POST /v1/services`, `POST /v1/services/<SERVICE_ID>/deploys`, `POST /v1/services/<SERVICE_ID>/restart`) с ключом в переменной окружения `$env:RENDER_API_KEY` (в репозиторий и чат не записывается).

## Лог работы агента и переиспользуемые запросы: 
`history_chat.md` : https://github.com/qlwzxc/carepoint-agent/blob/main/history_chat.md
## CI/CD и сборка образа: 
`.github/workflows/ci-cd.yml` и вкладка Actions репозитория https://github.com/qlwzxc/carepoint-agent/actions 

## 6. Используемые технологии
- Python и Flask
- SQLite
- Docker
- GitHub Actions
- Render
- Метрики Prometheus

## 7. Текущий деплой

- Service ID: `srv-dcdschnlot8c739jaetg`
- Dashboard: https://dashboard.render.com/web/srv-dcdschnlot8c739jaetg
- URL: https://carepoint-agent.onrender.com
