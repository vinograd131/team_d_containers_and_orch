# Habit Tracker

Учебный проект команды D по курсу «Контейнеризация и оркестрация».

```
.
├── lab1/                  # ЛР 1. Dockerfile
│   ├── app/
│   ├── Dockerfile
│   ├── Dockerfile.bad
│   ├── requirements.txt
│   └── .dockerignore
├── lab2/                  # ЛР 2. Docker Compose
│   ├── app/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── .env
│   ├── requirements.txt
│   └── .dockerignore
├── lab3/                  # ЛР 3. Kubernetes
│   ├── pg_configmap.yml
│   ├── pg_secret.yml
│   ├── pg_service.yml
│   ├── pg_deployment.yml
│   ├── nextcloud_configmap.yml
│   ├── nextcloud.yml
│   └── screenshots/
└── lab4/                  # ЛР 4. Habit Tracker в Kubernetes
    ├── config.yml
    ├── postgres.yml
    ├── habit-tracker.yml
    ├── README.md
    └── screenshots/
```

## ЛР 1. Dockerfile

### Приложение

Небольшой REST API на **FastAPI** для отслеживания привычек.

| Метод | Путь | Описание |
|---|---|---|
| `GET` | `/health` | проверка работоспособности, возвращает `{"status": "ok"}` |
| `GET` | `/habits` | список привычек |
| `POST` | `/habits` | создать привычку, тело запроса: `{"name": "пить воду"}` |
| `POST` | `/habits/{habit_id}/check` | отметить выполнение привычки за сегодня |

Интерактивная документация Swagger доступна по адресу `http://localhost:8000/docs`.

**Хранение данных.** Привычки хранятся в JSON-файле `habits.json` в папке, путь к которой задаётся переменной окружения `DATA_DIR` (по умолчанию `data`, в контейнере `/data`). Вся работа с хранилищем вынесена в `lab1/app/storage.py`. В ЛР 2 тот же API пишет в PostgreSQL.

### Структура `lab1/`

```
lab1/
├── app/
│   ├── __init__.py
│   ├── main.py          # эндпоинты FastAPI
│   └── storage.py       # чтение/запись habits.json
├── requirements.txt
├── Dockerfile           # хороший Dockerfile
├── Dockerfile.bad       # плохой Dockerfile
└── .dockerignore
```

### Сборка и запуск в Docker

#### Хороший образ

```powershell
docker build -t habit-tracker:1.0 lab1
docker volume create habits-data
docker run -d --name habit-tracker -p 8000:8000 -v habits-data:/data habit-tracker:1.0
```

#### Плохой образ

```powershell
docker build -f lab1/Dockerfile.bad -t habit-tracker:bad lab1
docker run -d --name habit-tracker-bad -p 8001:8000 -v habits-data-bad:/data habit-tracker:bad
```

- `-p 8000:8000`: проброс порта `хост:контейнер`;
- `-v habits-data:/data`: монтирование именованного volume в папку `/data`, куда приложение пишет `habits.json`.

#### Проверка volume

```powershell
# создать привычку через http://localhost:8000/docs, затем:
docker rm -f habit-tracker
docker run -d --name habit-tracker -p 8000:8000 -v habits-data:/data habit-tracker:1.0
# http://localhost:8000/habits: привычка на месте
```

### Плохие практики в `Dockerfile.bad` и их исправление

Оба образа собираются и работают! Приложение отвечает на запросы, healthcheck проходит, данные сохраняются в volume. Отличаются они тем, *как* собраны.

#### 1. Базовый образ `python:latest`

```dockerfile
# Dockerfile.bad
FROM python:latest
```

**Почему плохо:**
- **Невоспроизводимая сборка.** Тег `latest` непостоянен: со временем он указывает на новые версии. Проект разрабатывался на Python 3.13, а плохой образ, собранный по тому же Dockerfile, уже получил **Python 3.15.2**. Обновление версии может сломать зависимости, и узнаем мы об этом только при очередной сборке.
- **Огромный размер.** `python:latest` — полный образ на базе Debian с компиляторами, заголовочными файлами и множеством утилит, которые приложению не нужны. Это основная причина, почему плохой образ весит **1.7 GB**. Больше размер — дольше скачивание и деплой, и больше программ, в которых могут найтись уязвимости.

**Как исправлено:**
```dockerfile
# Dockerfile
FROM python:3.13-slim
```
Версия зафиксирована (внутри Python 3.13.18), а вариант `slim` содержит только минимально необходимое.

#### 2. Код копируется до установки зависимостей

```dockerfile
# Dockerfile.bad
COPY requirements.txt .
COPY app/ ./app/
RUN pip install -r requirements.txt
```

**Почему плохо:** Docker кэширует слои и при изменении любого слоя пересобирает все слои ниже него. Код в `app/` меняется постоянно, а зависимости редко. Здесь `COPY app/` стоит **выше** `pip install`, поэтому любая правка в `main.py` сбрасывает кэш, и при каждой сборке зависимости заново скачиваются и устанавливаются, а вслед за ними заново выполняются и `apt-get`. Сборка становится медленной, и каждый раз нужен доступ в интернет.

Дополнительно `pip install` выполняется без `--no-cache-dir`, и кэш pip остаётся в образе: слой с зависимостями весит **25.1 MB** против **17.3 MB** в хорошем образе.

**Как исправлено:**
```dockerfile
# Dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/
```
Сначала копируется только `requirements.txt` и ставятся зависимости, а код копируется последним. При правке кода слой с `pip install` берётся из кэша (`CACHED`), и пересобирается только `COPY app/`.

#### 3. `apt-get update` и `apt-get install` в разных слоях, лишние пакеты

```dockerfile
# Dockerfile.bad
RUN apt-get update
RUN apt-get install -y curl
```

**Почему плохо:**
- **Устаревший кэш.** Docker сравнивает текст инструкции, а не её результат. Слой `RUN apt-get update` никогда не меняется, поэтому со временем берётся из кэша с устаревшим списком пакетов. Если позже изменить строку `install`, она выполнится по старому каталогу, что приведёт к ошибкам `404 Not Found` или установке неожиданных версий.
- **Мусор в образе.** Список пакетов (`/var/lib/apt/lists`) после установки не удаляется и остаётся в отдельном слое: **+21.7 MB** впустую.
- **Ненужный пакет.** Приложению `curl` не нужен: healthcheck выполняется через Python.

**Как исправлено:** в хорошем Dockerfile `apt-get` не используется вообще, потому что приложению не нужны системные пакеты. Если бы пакет был необходим, правильная форма такая:
```dockerfile
RUN apt-get update \
    && apt-get install -y --no-install-recommends <пакет> \
    && rm -rf /var/lib/apt/lists/*
```
Здесь всё в одном слое, без рекомендуемых пакетов и с удалением списков в том же `RUN`.

#### 4. Приложение работает от root

В `Dockerfile.bad` нет инструкции `USER`, поэтому процесс запускается от суперпользователя:

```powershell
docker exec habit-tracker-bad whoami   # root
```

**Почему плохо:** если в приложении или его зависимостях найдётся уязвимость, атакующий сразу получит права root внутри контейнера. При неудачной конфигурации запуска это открывает путь к хосту. Приложение должно работать с минимально нужными правами.

**Как исправлено:**
```dockerfile
# Dockerfile
RUN useradd --create-home --uid 1000 appuser \
    && mkdir -p /data \
    && chown appuser:appuser /data
...
USER appuser
```
Создаётся обычный пользователь, ему передаются права на папку с данными, и приложение запускается от него:

```powershell
docker exec habit-tracker whoami   # appuser
```

#### Остальные хорошие практики в `Dockerfile`

- `.dockerignore` исключает из контекста сборки `.venv`, `.git`, `.idea`, локальные данные и `.env`: сборка быстрее, и в образ не попадают лишние файлы и секреты;
- `PYTHONUNBUFFERED=1`: логи сразу видны в `docker logs`; `PYTHONDONTWRITEBYTECODE=1`: в образе не создаются `.pyc`;
- `HEALTHCHECK` через эндпоинт `/health`: Docker сам отслеживает состояние приложения (`healthy` / `unhealthy`);
- `CMD` в exec-форме (`["uvicorn", ...]`): uvicorn является главным процессом (PID 1) и корректно получает сигнал завершения при `docker stop`;
- uvicorn запускается без `--reload` (он нужен только при разработке) и с `--host 0.0.0.0`, иначе приложение недоступно извне контейнера.

### Сравнение образов

```powershell
docker images habit-tracker
```

| Образ | Python | Пользователь | Размер на диске | Сжатый размер |
|---|---|---|---|---|
| `habit-tracker:1.0` (`Dockerfile`) | 3.13.18 | `appuser` | **199 MB** | 48.3 MB |
| `habit-tracker:bad` (`Dockerfile.bad`) | 3.15.2 | `root` | **1.7 GB** | 447 MB |

Плохой образ примерно **в 8.5 раз больше** при одинаковой функциональности. Размер отдельных слоёв можно посмотреть командой `docker history <образ>`.

### Плохие практики при использовании контейнера

#### 1. Запуск без volume

```powershell
docker run -d -p 8000:8000 habit-tracker:1.0   # без -v
```

**Почему плохо:** без volume приложение пишет `habits.json` в записываемый слой контейнера. Он существует, только пока существует контейнер: после `docker rm`, пересоздания контейнера при обновлении образа или падения хоста все привычки пропадут. Контейнер должен считаться одноразовым, а данные с состоянием должны храниться вне его.

**Как правильно:** всегда монтировать volume в `/data`: `-v habits-data:/data`.

#### 2. Несколько контейнеров с одним и тем же volume

```powershell
docker run -d --name ht1 -p 8000:8000 -v habits-data:/data habit-tracker:1.0
docker run -d --name ht2 -p 8001:8000 -v habits-data:/data habit-tracker:1.0
```

**Почему плохо:** Каждый запрос читает весь `habits.json`, меняет его и перезаписывает целиком. Если два контейнера обработают запросы одновременно, оба прочитают одну и ту же версию файла, и изменения того, кто запишет первым, будут удалены.

**Как правильно:** запускать один экземпляр приложения на volume. Для масштабирования нужна бд.

### Когда не стоит использовать контейнеры

#### 1. Приложению нужна другая ОС или прямой доступ к железу

У контейнера нет своей операционной системы: он работает на ОС того компьютера, где запущен. Поэтому программу только для Windows не запустить в Linux-контейнере. Также контейнеры не подходят для драйверов и программ, которые напрямую работают с оборудованием. Для таких задач нужна виртуальная машина или запуск прямо на компьютере.

#### 2. Маленький разовый скрипт или простое приложение на одной машине

Если это, например, скрипт, который раз в месяц запускается на одном компьютере и не имеет сложных зависимостей, контейнеризация добавляет больше сложности, чем пользы. Нужно поставить и поддерживать Docker, писать и обновлять Dockerfile, пересобирать образ при каждом изменении. Контейнеры окупаются, когда важны одинаковое окружение на разных машинах, изоляция зависимостей и автоматизированный деплой. Для разового скрипта хорошим вариантом будет виртуальное окружение Python.

## ЛР 2. Docker Compose

Тот же API, что в ЛР 1, но привычки лежат в PostgreSQL. Образ приложения собирается из `lab2/Dockerfile` (тот же хороший Dockerfile, плюс `psycopg2-binary`) и получает имя `habit-tracker:2.0`.

Три сервиса в одной сети `habit-net`:

| Сервис | Контейнер | Роль |
|---|---|---|
| `db` | `habit-db` | PostgreSQL 16, данные в volume `habit-pgdata` |
| `init` | `habit-init` | один раз создаёт таблицу `habits` и завершается |
| `app` | `habit-tracker` | FastAPI, порт `${APP_PORT}` → 8000 |

`init` ждёт, пока `db` станет healthy, `app` стартует только после успешного выхода `init`. У `app` и `db` есть healthcheck. У `init` и `app` задан `command`. Все переменные — в `lab2/.env`, в compose только `${...}` и `env_file`.

```powershell
docker compose -f lab2/docker-compose.yml up --build -d
# http://localhost:8000/docs
docker compose -f lab2/docker-compose.yml down
```

Volume БД при `down` не удаляется. Чтобы стереть данные: `docker compose -f lab2/docker-compose.yml down -v`.

### Вопросы

**Можно ли ограничивать память или CPU сервиса в docker-compose.yml?** Да. В Compose V2 лимиты из `deploy.resources` применяются и без Swarm:

```yaml
deploy:
  resources:
    limits:
      cpus: "0.50"
      memory: 256M
```

Короткие ключи того же смысла: `cpus` и `mem_limit`.

**Как запустить только один сервис?** `docker compose up <сервис>` поднимает его и зависимости из `depends_on`. Чтобы не поднимать зависимости: `docker compose up --no-deps <сервис>`.

## ЛР 3. Kubernetes

В локальном кластере minikube разворачиваются Nextcloud и PostgreSQL. Манифесты взяты из методички и доработаны по заданию.

**Окружение:** macOS, minikube 1.39.0 (драйвер `docker`), Kubernetes 1.37.0.

### Структура `lab3/`

```
lab3/
├── pg_configmap.yml          # ConfigMap postgres-configmap: POSTGRES_DB
├── pg_secret.yml             # Secret postgres-secret: POSTGRES_USER, POSTGRES_PASSWORD
├── pg_service.yml            # Service postgres-service, NodePort на порт 5432
├── pg_deployment.yml         # Deployment postgres (postgres:14), env из ConfigMap и Secret
├── nextcloud_configmap.yml   # ConfigMap nextcloud-configmap: переменные Nextcloud и имя БД
├── nextcloud.yml             # Secret nextcloud-secret (пароль админа, логин и пароль к БД) + Deployment nextcloud с пробами
└── screenshots/
```

Service для Nextcloud создается командой `kubectl expose` (часть 3).

### Что изменено по заданию

**1. `POSTGRES_USER` и `POSTGRES_PASSWORD` перенесены из ConfigMap в Secret.** В `pg_configmap.yml` остался только `POSTGRES_DB`. Логин и пароль лежат в новом `pg_secret.yml`. Postgres получает обе сущности целиком:

```yaml
envFrom:
  - configMapRef:
      name: postgres-configmap
  - secretRef:
      name: postgres-secret
```

Secret хранится в base64, а не зашифрованным; пароли в лабе условные.

**2. Переменные Nextcloud перенесены из Deployment в его собственные ConfigMap и Secret.** `NEXTCLOUD_UPDATE`, `ALLOW_EMPTY_PASSWORD`, `POSTGRES_HOST`, `NEXTCLOUD_TRUSTED_DOMAINS`, `NEXTCLOUD_ADMIN_USER` и `POSTGRES_DB` лежат в `nextcloud_configmap.yml`, а `POSTGRES_USER`, `POSTGRES_PASSWORD` и `NEXTCLOUD_ADMIN_PASSWORD` в `nextcloud-secret`. Деплоймент подключает оба объекта целиком, блока `env` в нём нет:

```yaml
envFrom:
  - configMapRef:
      name: nextcloud-configmap
  - secretRef:
      name: nextcloud-secret
```

Nextcloud не читает ConfigMap и Secret Postgres: по микросервисному подходу каждый сервис владеет своей конфигурацией, и её можно менять и разворачивать отдельно от других сервисов. Логин и пароль к БД поэтому записаны в двух секретах, их значения должны совпадать.

**3. Добавлены пробы.**

| Проба | Проверка | Как часто | При провале |
|---|---|---|---|
| `startupProbe` | TCP-порт 80 | раз в 10 с, до 60 раз (10 минут) | после 60 провалов kubelet перезапускает контейнер; пока не пройдет, liveness и readiness не запускаются |
| `livenessProbe` | TCP-порт 80 | раз в 20 с, 3 провала подряд | kubelet перезапускает контейнер |
| `readinessProbe` | `GET /status.php` | раз в 10 с, 3 провала подряд | под убирается из endpoints сервиса, трафик на него не идёт |

`startupProbe` нужна, потому что при первом запуске Nextcloud сначала устанавливается и только потом открывает порт 80. Без неё liveness перезапустила бы контейнер посреди установки.

**4. Лимит памяти Nextcloud поднят с `256Mi` до `512Mi`.** С лимитом из методички контейнер при первом запуске трижды получил `OOMKilled`:

![OOMKilled с лимитом 256Mi](lab3/screenshots/06_oomkilled_256mi.png)

### Ход работы

#### Часть 1. minikube

```bash
brew install minikube
minikube version
minikube start --driver=docker
docker ps
kubectl config view
```

![minikube start](lab3/screenshots/01_minikube_start.png)
![docker ps и kubectl config view](lab3/screenshots/02_docker_ps_config.png)

#### Часть 2. Postgres

Deployment создается специально **раньше** ConfigMap и Secret, чтобы проверить, важен ли порядок:

```bash
cd lab3
kubectl config current-context
kubectl create -f pg_deployment.yml
kubectl get pods
kubectl describe pod -l app=postgres | tail -3
kubectl create -f pg_configmap.yml
kubectl create -f pg_secret.yml
kubectl create -f pg_service.yml
kubectl get pods
```

![порядок манифестов](lab3/screenshots/03_order.png)

```bash
kubectl get configmap,secret,service,deployment,pod
kubectl describe service/postgres-service
kubectl describe secret/postgres-secret
```

![созданные ресурсы](lab3/screenshots/04_resources.png)
![describe service и secret](lab3/screenshots/05_describe_postgres.png)

#### Часть 2. Nextcloud

```bash
kubectl create -f nextcloud_configmap.yml
kubectl create -f nextcloud.yml
kubectl get pods -w
```

![nextcloud 0/1 → 1/1](lab3/screenshots/06_nextcloud_pods.png)

```bash
kubectl logs deployment/nextcloud
kubectl describe pod -l app=nextcloud | grep -E 'Liveness|Readiness|Startup|Unhealthy'
```

![логи nextcloud](lab3/screenshots/07_nextcloud_logs.png)
![пробы](lab3/screenshots/08_probes.png)

Nextcloud получает переменные только из своих ConfigMap и Secret:

```bash
kubectl describe deployment nextcloud | grep -A3 'Environment Variables from'
```

![переменные nextcloud](lab3/screenshots/08_nextcloud_env.png)

#### Часть 3. Доступ извне и dashboard

```bash
kubectl expose deployment nextcloud --type=NodePort --port=80
kubectl describe service/nextcloud
minikube service nextcloud
```

![expose](lab3/screenshots/09_expose.png)
![minikube service](lab3/screenshots/10_minikube_service.png)
![страница входа](lab3/screenshots/11_login.png)
![nextcloud после входа](lab3/screenshots/12_nextcloud_home.png)

```bash
minikube dashboard --url
```

![dashboard](lab3/screenshots/13_dashboard.png)

### Вопросы

**Важен ли порядок выполнения манифестов? Почему?**

Для итогового результата нет: Kubernetes декларативный и сам доводит кластер до описанного состояния. Если Deployment создан раньше ConfigMap и Secret, под висит в `CreateContainerConfigError` (`configmap "postgres-configmap" not found`) и сам запускается, как только они появятся (скрин 03). Service находит поды по селектору в любой момент. Но удобнее порядок ConfigMap/Secret → Service → Deployment, тк так не будет промежуточных ошибок, а Postgres успеет подняться до того как Nextcloud начнет установку.

**Что произойдет, если отскейлить postgres в 0, затем обратно в 1, и зайти на Nextcloud?**

```bash
kubectl scale deployment postgres --replicas=0
kubectl scale deployment postgres --replicas=1
kubectl get pods
```

![scale 0 → 1](lab3/screenshots/14_scale.png)

Nextcloud перестает открываться: браузер показывает `ERR_CONNECTION_RESET`.

![Nextcloud недоступен](lab3/screenshots/15_browser_error.png)

```bash
kubectl logs deployment/postgres | grep FATAL
kubectl exec deploy/postgres -- psql -U postgres -c '\du' -c '\dt'
```

![лог postgres](lab3/screenshots/16_postgres_log.png)

```bash
kubectl get pods
kubectl describe pod -l app=nextcloud | grep Unhealthy
kubectl describe service/nextcloud | grep Endpoints
kubectl exec deploy/nextcloud -- curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: 127.0.0.1' http://localhost/status.php
```

![readiness выводит под из сервиса](lab3/screenshots/17_readiness.png)

Почему так:
1. У Postgres нет volume, поэтому при `replicas=0` под удаляется вместе с данными, а новый под стартует с пустой БД: в ней только роль `postgres` и нет таблиц (скрин 16).
2. Nextcloud не перезапускался, и в его конфиге остался пользователь БД `oc_admin`, созданный при установке. В новой БД его нет, подключение не проходит (`password authentication failed for user "oc_admin"`), и Nextcloud отвечает `500`.
3. Readiness-проба тоже получает `500`. После 3х провалов под становится `0/1` и убирается из сервиса (`Endpoints:` пустой), поэтому браузеру некуда подключиться (скрин 17).

Вернуть Nextcloud можно командой `kubectl rollout restart deployment nextcloud`: он установится заново, но прежние данные потеряны. Чтобы данные не пропадали, Postgres нужен PersistentVolumeClaim.

## ЛР 4. Habit Tracker в Kubernetes

В Minikube развернули Habit Tracker из ЛР 2 и PostgreSQL. Перед запуском API контейнер `init-db` создаёт таблицу привычек. Проверили API через Swagger и убедились, что привычка и отметка сохранились после пересоздания пода PostgreSQL.

[Отчёт ЛР 4 с командами запуска, проверками и скриншотами](lab4/README.md)
