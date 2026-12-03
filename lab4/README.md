# ЛР 4. Habit Tracker в Kubernetes

## Что развернули

В Minikube развернули Habit Tracker и PostgreSQL. Использовали готовый код,
Dockerfile и скрипт создания таблицы из ЛР 2.

- `config.yml` содержит два ConfigMap. `postgres-config` задаёт имя базы, а
  `habit-tracker-config` задаёт имя базы, адрес и порт для API и `init-db`.
- `postgres.yml` описывает Deployment PostgreSQL, внутренний Service `postgres`
  и постоянный том `postgres-data`.
- `habit-tracker.yml` описывает Deployment API, его Service и `initContainer`
  `init-db`. Этот контейнер создаёт таблицу `habits` до запуска API.

PostgreSQL получает логин и пароль из `postgres-secret`. API и `init-db`
используют `habit-tracker-secret`. В обоих Secret указаны учётные данные
одной учебной базы. У PostgreSQL и API свои Service: `postgres` и `habit-tracker`.
Проба PostgreSQL проверяет, принимает ли база подключения. Пробы API
проверяют, отвечает ли `/health`. Работу API с базой проверили через Swagger.
Дополнительные метки `app.kubernetes.io/part-of` и
`app.kubernetes.io/component` показывают, к какому приложению и компоненту
относятся ресурсы.

## 1. Запуск Minikube и сборка образа

Команды выполнялись из корня репозитория.

```bash
minikube start --driver=docker
minikube status
minikube image build -t habit-tracker:lab4 ./lab2
minikube image ls | grep 'habit-tracker:lab4'
```

![Minikube запущен](screenshots/01-minikube-status.png)

![Собранный образ Habit Tracker доступен в Minikube](screenshots/02-habit-tracker-image.png)

## 2. Развёртывание

Для нового развёртывания создай namespace и два Secret с одинаковыми
учётными данными. Пароль генерируется один раз. Затем примени манифесты
и проверь ресурсы.

```bash
kubectl --context minikube create namespace lab4

lab4_db_password="$(openssl rand -hex 16)"
for secret_name in postgres-secret habit-tracker-secret; do
  kubectl --context minikube -n lab4 create secret generic "$secret_name" \
    --from-literal=POSTGRES_USER=habits_user \
    --from-literal=POSTGRES_PASSWORD="$lab4_db_password"
done
unset lab4_db_password

kubectl --context minikube -n lab4 apply \
  -f lab4/config.yml -f lab4/postgres.yml -f lab4/habit-tracker.yml

kubectl --context minikube -n lab4 get deploy,pods,svc,pvc
```

Оба Deployment показали `1/1`, оба пода перешли в `Running`, а том PostgreSQL
получил статус `Bound`.

![Deployment, поды, сервисы и постоянный том](screenshots/03-kubernetes-resources.png)

## 3. Проверка initContainer

```bash
kubectl --context minikube -n lab4 describe pod -l app=habit-tracker |
  sed -n '/^Init Containers:/,/^Containers:/p'
```

На первом запуске `init-db` повторял попытки подключения, пока запускался
PostgreSQL. После запуска базы `init-db` завершился со статусом `Completed`
и кодом `0`. Затем Kubernetes запустил API.

![Контейнер init-db успешно завершился](screenshots/04-init-container.png)

## 4. Проверка API через Swagger

```bash
kubectl --context minikube -n lab4 port-forward svc/habit-tracker 8000:8000
```

Открыли Swagger по адресу `http://localhost:8000/docs`. Через `POST /habits`
создали привычку «Пить воду», через `POST /habits/{habit_id}/check` отметили
её выполнение. Запрос `GET /habits` вернул код `200`, привычку с `id: 1`
и дату отметки в поле `checks`.

![Ответ GET /habits в Swagger](screenshots/05-swagger-habits.png)

## 5. Проверка сохранности данных

Оставили `port-forward` запущенным. Во втором терминале перезапустили
PostgreSQL, дождались готовности и повторили запрос к API.

```bash
kubectl --context minikube -n lab4 rollout restart deployment/postgres
kubectl --context minikube -n lab4 rollout status deployment/postgres --timeout=120s
curl -fsS http://localhost:8000/habits
```

После пересоздания пода PostgreSQL API вернул ту же привычку и ту же дату.
Данные сохранились на постоянном томе.

![Привычка сохранилась после перезапуска PostgreSQL](screenshots/06-postgres-persistence.png)

## 6. Проверка после разделения настроек

При обновлении существующего развёртывания создали `postgres-secret` с
действующими учётными данными из `habit-tracker-secret`. Затем применили
обновлённые манифесты и проверили готовность PostgreSQL и ответ API.

```bash
kubectl --context minikube -n lab4 apply -f lab4/config.yml -f lab4/postgres.yml
kubectl --context minikube -n lab4 rollout status deployment/postgres --timeout=120s
curl -fsS http://localhost:8000/habits
```

Для запроса к API использовали `port-forward` из раздела 4. PostgreSQL успешно
обновился, а API вернул привычку «Пить воду» с прежними ID и датой отметки.

Проверили, что для PostgreSQL и Habit Tracker созданы отдельные ConfigMap,
Secret и Service.

![Отдельные ConfigMap, Secret и Service для PostgreSQL и Habit Tracker](screenshots/07-separated-config.png)
