# Лабораторная работа 4. More Kubernetes

## Что развернули

В локальном Minikube развернули TaskFlow API из ЛР 2 тремя деплоями: `postgres`, `api` и `nginx`. Всё лежит в отдельном namespace `itmo-lab4`.

- `manifests/postgres.yaml` — ConfigMap с именем БД, PVC `postgres-data`, сервис и деплоймент PostgreSQL.
- `manifests/api.yaml` — ConfigMap с адресом и именем БД, api сервис с двумя init-контейнерами.
- `manifests/nginx.yaml` — ConfigMap с конфигом nginx, сервис и деплоймент в двух репликах.
- `manifests/secrets.yaml.example` — шаблон двух секретов: у `postgres` логин и пароль БД, у `taskflow` те же логин и пароль и ключи TaskFlow.
- `Dockerfile` — копия `lab2/Dockerfile`, из него собираем свой образ `itmo-taskflow:lab4`.

Init-контейнеры заменяют `depends_on` из ЛР 2: `wait-for-db` ждёт ответа PostgreSQL, затем `migrate` применяет миграции. Образ в реестр не публикуем, поэтому в манифесте стоит `imagePullPolicy: Never`. У PostgreSQL стратегия `Recreate`, чтобы два пода не открывали один каталог данных. Селекторы работают по лейблу `app`, как в ЛР 3. На деплойментах и подах добавили `tier` с ролью сервиса и `project: taskflow`.

## 1. Сборка образа

Команды выполняли из корня репозитория.

```sh
git submodule update --init
minikube start --driver=docker
docker build -f lab4/Dockerfile -t itmo-taskflow:lab4 .
minikube image load itmo-taskflow:lab4
minikube image ls | grep itmo-taskflow
```

![Образ itmo-taskflow:lab4 загружен в Minikube](screenshots/1.png)

## 2. Развёртывание

Создали namespace и секреты. Пароль и ключи генерируются при запуске, в репозитории лежит только шаблон. У `postgres` и `api` свои ConfigMap и секрет, в деплойментах они подключены только через `envFrom`. Пароль БД генерируется один раз и попадает в оба секрета.

```sh
kubectl create namespace itmo-lab4
sed -e "s/__POSTGRES_PASSWORD__/$(openssl rand -hex 24)/" \
    -e "s/__SECRET_KEY__/$(openssl rand -hex 32)/" \
    -e "s/__INTERNAL_BOT_SECRET__/$(openssl rand -hex 32)/" lab4/manifests/secrets.yaml.example |
  kubectl -n itmo-lab4 create -f -
```

Применили все манифесты одной командой и дождались готовности по лейблу `project`.

```sh
kubectl -n itmo-lab4 apply -f lab4/manifests/
kubectl -n itmo-lab4 wait deployment -l project=taskflow --for=condition=Available --timeout=300s
kubectl -n itmo-lab4 get deployments,pods,services,pvc --show-labels
```

Все три деплоймента показали полное число реплик, у подов `RESTARTS` равен 0, PVC получил статус `Bound`.

![Деплойменты, поды, сервисы и PVC с лейблами](screenshots/2.png)

## 3. Init-контейнеры

```sh
kubectl -n itmo-lab4 logs deployment/api -c wait-for-db
kubectl -n itmo-lab4 logs deployment/api -c migrate
```

`wait-for-db` получал `no response`, пока запускался PostgreSQL, и завершился после `accepting connections`. Затем `migrate` применил обе миграции, и только после этого Kubernetes запустил API.

![Логи init-контейнеров wait-for-db и migrate](screenshots/3.png)

## 4. Проверка через Swagger

```sh
kubectl -n itmo-lab4 port-forward service/nginx 18084:80
```

Открыли [Swagger UI](http://127.0.0.1:18084/docs). Зарегистрировали пользователя через `POST /api/v1/register`.

![Ответ POST /api/v1/register в Swagger UI](screenshots/4.png)

Вошли и создали задачу через `POST /api/v1/tasks`. Запрос `GET /api/v1/tasks` вернул `200` и данные задачи. Запросы в api идут через nginx: в заголовках ответа стоит `server: nginx/1.30.6`. Задача сохранена в бд.

![Ответ GET /api/v1/tasks в Swagger UI](screenshots/5.png)

## 5. Проверка проб

PostgreSQL проверяем через `pg_isready`, API — запросом `/openapi.json`. У nginx readiness-проба ходит на `/openapi.json` через прокси, а liveness-проба запрашивает `/healthz`, на который отвечает nginx. Остановили API и посмотрели на поды nginx.

```sh
kubectl -n itmo-lab4 scale deployment/api --replicas=0
kubectl -n itmo-lab4 get pods -l tier=proxy
kubectl -n itmo-lab4 scale deployment/api --replicas=1
```

Примерно через 15 секунд оба пода nginx стали `0/1` и выпали из сервиса, но не перезапускались. После запуска API они вернулись в `1/1`.

![Поды nginx не готовы, пока API остановлен](screenshots/6.png)

## 6. Сохранность данных

Остановили PostgreSQL, дождались удаления пода и запустили снова. Затем прочитали таблицу задач прямо из БД.

```sh
kubectl -n itmo-lab4 scale deployment/postgres --replicas=0
kubectl -n itmo-lab4 wait --for=delete pod -l app=postgres --timeout=60s
kubectl -n itmo-lab4 scale deployment/postgres --replicas=1
kubectl -n itmo-lab4 rollout status deployment/postgres
kubectl -n itmo-lab4 exec deployment/postgres -- psql -U taskflow -d taskflow -c 'select id, name, status from tasks'
```

Новый под подключил тот же PVC, задача осталась в таблице. В ЛР 3 с `emptyDir` после такого же перезапуска БД была пустой.

![Задача на месте после перезапуска PostgreSQL](screenshots/7.png)

## Очистка

```sh
kubectl delete namespace itmo-lab4
minikube stop
```

Вместе с namespace удаляются PVC и данные PostgreSQL.
