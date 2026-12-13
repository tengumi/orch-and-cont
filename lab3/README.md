# Лабораторная работа 3. Kubernetes

Работа выполнена на удалённом кластере k3s `construction-vm` в отдельном namespace `itmo-lab3`. Nextcloud подключается к БД через Service `postgres`. Каждый Deployment подключает через `envFrom` только свой ConfigMap и свой Secret. Имя БД должно совпадать в обоих ConfigMap, а логин и пароль БД — в обоих Secret. Команда ниже генерирует пароль БД один раз и подставляет его в оба Secret.

## Запуск

Команды для чистого запуска из корня репозитория. Они создают namespace и генерируют пароли.

```sh
CTX=construction-vm
NS=itmo-lab3
kubectl --context "$CTX" create namespace "$NS"
sed -e "s/__POSTGRES_PASSWORD__/$(openssl rand -hex 24)/" \
    -e "s/__NEXTCLOUD_ADMIN_PASSWORD__/$(openssl rand -hex 24)/" lab3/manifests/secrets.yaml.example |
  kubectl --context "$CTX" -n "$NS" create -f -
kubectl --context "$CTX" -n "$NS" apply -f lab3/manifests/postgres.yaml
kubectl --context "$CTX" -n "$NS" rollout status deployment/postgres --timeout=180s
kubectl --context "$CTX" -n "$NS" apply -f lab3/manifests/nextcloud.yaml
kubectl --context "$CTX" -n "$NS" rollout status deployment/nextcloud --timeout=300s
kubectl --context "$CTX" -n "$NS" get deployments,pods,services,configmaps
kubectl --context "$CTX" -n "$NS" port-forward service/nextcloud 18083:80
```

Откройте [Nextcloud](http://127.0.0.1:18083/login). Логин — `labadmin`. Пароль можно получить в отдельном терминале:

```sh
kubectl --context construction-vm -n itmo-lab3 get secret nextcloud \
  -o 'go-template={{.data.NEXTCLOUD_ADMIN_PASSWORD | base64decode}}{{"\n"}}'
```

## Проверки

После входа под `labadmin` открылся раздел «Файлы».

![Раздел «Файлы» в Nextcloud через локальный port-forward](image.png)

Startup probe ждёт ответа от `/status.php` во время установки. Liveness probe проверяет, что HTTP-сервер отвечает. Readiness probe проверяет страницу `/login`, для которой Nextcloud нужна БД. При ошибке Kubernetes убирает pod из доступных endpoints сервиса.

## Консервация

В `itmo-lab3` оба Deployment остановлены (`replicas: 0`). Для восстановления состояния в PVC `lab3-archive` сохранены `nextcloud-postgres.dump` (дамп для `pg_restore`) и `nextcloud-state.tar.gz` (каталоги `config`, `data`, `custom_apps` из `/var/www/html`). Проверены читаемость дампа и целостность архива. Локальный `port-forward` закрыт.

## Вопросы

**Важен ли порядок применения манифестов?** Kubernetes принимает Deployment до создания ConfigMap и Secret, но контейнер с обязательными ссылками на отсутствующие объекты не стартует. Service начнёт направлять трафик, когда появятся готовые pod’ы с нужным label. Поэтому сначала создаём секреты и ждём готовности PostgreSQL, затем запускаем Nextcloud.

**Что будет при масштабировании PostgreSQL с 1 до 0 и обратно?** При удалении pod пропадёт его том `emptyDir`. Новый pod инициализирует пустую БД. У Nextcloud останется локальная конфигурация, которая указывает на уже установленное приложение, но таблицы будут потеряны. Чтобы переживать пересоздание pod с данными, PostgreSQL нужен том с PVC.
