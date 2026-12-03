# Changes

## ЛР 1. Dockerfile
- Приложение Habit Tracker (FastAPI): /health, /habits, /habits/{id}/check
- Хранение привычек в JSON-файле, путь задаётся через DATA_DIR
- Хороший Dockerfile и Dockerfile.bad с 4 плохими практиками
- .dockerignore, README с описанием практик

## ЛР 2. Docker Compose
- Файлы ЛР 1 перенесены в lab1/, compose-проект лежит в lab2/
- Сервисы: init (схема БД), app (FastAPI), db (PostgreSQL)
- docker-compose.yml: сборка образа habit-tracker:2.0, container_name, depends_on, volume, порт, command, healthcheck, сеть habit-net
- Переменные в lab2/.env, ответы на вопросы в README

## ЛР 3. Kubernetes
- minikube на macOS, манифесты Nextcloud + PostgreSQL в lab3/
- POSTGRES_USER и POSTGRES_PASSWORD перенесены из ConfigMap в Secret (pg_secret.yml)
- Переменные Nextcloud перенесены из Deployment в ConfigMap (nextcloud_configmap.yml)
- Для Nextcloud добавлены startup, liveness и readiness пробы
- Лимит памяти Nextcloud поднят с 256Mi до 512Mi: с 256Mi контейнер получал OOMKilled при первом запуске
- README: ход работы, скриншоты, ответы на вопросы
- По замечанию: Nextcloud берёт имя БД, логин и пароль из своих nextcloud-configmap и nextcloud-secret, а не из ConfigMap и Secret Postgres

## ЛР 4. Habit Tracker в Kubernetes
- Habit Tracker и PostgreSQL развёрнуты в namespace `lab4` в Minikube. Для приложения и `initContainer` используется образ `habit-tracker:lab4`, собранный из `lab2/Dockerfile`.
- Добавлены два Deployment и два внутренних Service. `initContainer` запускает скрипт из ЛР 2 и создаёт таблицу `habits` перед запуском API.
- У PostgreSQL и Habit Tracker отдельные ConfigMap, Secret и Service. Добавлены метки компонентов, liveness и readiness пробы API и readiness проба PostgreSQL.
- PostgreSQL использует постоянный том `postgres-data`. Через Swagger проверили создание привычки и отметки, после пересоздания пода базы подтвердили сохранность данных.
- В [lab4/README.md](lab4/README.md) описаны сборка, развёртывание и проверки со скриншотами.
