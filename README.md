# mini-web-app-devops

Проект разворачивает простое веб-приложение в Docker.
Nginx используется как reverse proxy для backend-сервиса.

## Архитектура

Клиент → Nginx (port 80) → Backend (port 8080)

Backend доступен только внутри docker-сети.

## Запуск проекта

Перед запуском необходимо создать файл .env в корне проекта

```bash
# Внешний порт для nginx
NGINX_PORT=80

# Внутренний порт backend
BACKEND_PORT=8080
```

Запуск контейнера

```bash
docker compose up --build
```

## Проверка

```bash
curl http://localhost
```

Ожидаемый ответ:

Hello from Effective Mobile!

## Компоненты

Backend: Python HTTP server (http.server)

Reverse proxy: Nginx

Оркестрация: Docker Compose

---
