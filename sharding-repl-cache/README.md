# MongoDB Sharding

## 1. Архитектура кластера

Кластер MongoDB состоит из следующих компонентов:

- shard1 — первый шард, Replica Set из трех узлов:
  - mongodb1;
  - mongodb1_2;
  - mongodb1_3.
- shard2 — второй шард, Replica Set из трех узлов:
  - mongodb2;
  - mongodb2_2;
  - mongodb2_3.
- configsrv — сервер конфигурации, Replica Set configrs;
- mongos1 — первый роутер;
- mongos2 — второй роутер;
- redis — сервер кэширования;
- pymongo_api — Python REST API.

Каждый шард представляет собой Replica Set из трех узлов. В штатном режиме один узел выполняет роль PRIMARY, два других — SECONDARY.

Распределение документов между шардами выполняется с использованием хешированного ключа шардирования \_id.

Приложение взаимодействует с кластером через роутеры mongos1 и mongos2.

Redis используется для кэширования результатов выполнения запросов приложения.

Приложение подключается к Redis по адресу:

redis://redis:6379/0

Для кэширования используется архитектурный паттерн Cache-Aside.

При отсутствии данных в кэше приложение получает данные из MongoDB и сохраняет результат в Redis.

## 2. Запуск серверов MongoDB

```bash
docker compose up -d mongodb1 mongodb1_2 mongodb1_3 mongodb2 mongodb2_2 mongodb2_3 configsrv
```

Проверяем состояние контейнеров:

```bash
docker compose ps
```

## 3. Инициализация Replica Set сервера конфигурации

```bash
docker compose exec -T configsrv mongosh --port 27017 --quiet <<EOF
rs.initiate({
    _id: "configrs",
    configsvr: true,
    members: [
        { _id: 0, host: "configsrv:27017" }
    ]
})
EOF
```

## 4. Инициализация Replica Set первого шарда

```bash
docker compose exec -T mongodb1 mongosh --port 27017 --quiet <<'EOF'
rs.initiate({
    _id: "shard1",
    members: [
        { _id: 0, host: "mongodb1:27017" },
        { _id: 1, host: "mongodb1_2:27017" },
        { _id: 2, host: "mongodb1_3:27017" }
    ]
})
EOF
```

## 5. Инициализация Replica Set второго шарда

```bash
docker compose exec -T mongodb2 mongosh --port 27017 --quiet <<'EOF'
rs.initiate({
    _id: "shard2",
    members: [
        { _id: 0, host: "mongodb2:27017" },
        { _id: 1, host: "mongodb2_2:27017" },
        { _id: 2, host: "mongodb2_3:27017" }
    ]
})
EOF
```

## 6. Проверка состояния Replica Set

Проверяем сервер конфигурации:

```bash
docker compose exec -T configsrv mongosh --port 27017 --quiet <<EOF
rs.status()
EOF
```

Проверяем первый шард:

```bash
docker compose exec -T mongodb1 mongosh --port 27017 --quiet <<'EOF'
rs.status().members.map(m => ({
    name: m.name,
    state: m.stateStr,
    health: m.health
}))
EOF
```

Проверяем второй шард:

```bash
docker compose exec -T mongodb2 mongosh --port 27017 --quiet <<'EOF'
rs.status().members.map(m => ({
    name: m.name,
    state: m.stateStr,
    health: m.health
}))
EOF
```

## 7. Запуск роутеров

```bash
docker compose up -d mongos1 mongos2
```

Проверяем состояние контейнеров:

```bash
docker compose ps
```

## 8. Регистрация шардов в кластере

Подключаемся к первому роутеру и добавляем оба шарда:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<'EOF'
sh.addShard("shard1/mongodb1:27017,mongodb1_2:27017,mongodb1_3:27017")
sh.addShard("shard2/mongodb2:27017,mongodb2_2:27017,mongodb2_3:27017")
EOF
```

## 9. Проверка состояния шардированного кластера

Проверяем состояние кластера через первый роутер:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<EOF
sh.status()
EOF
```

Проверяем список шардов через второй роутер:

```bash
docker compose exec -T mongos2 mongosh --port 27017 --quiet <<EOF
db.adminCommand({ listShards: 1 })
EOF
```

## 10. Создание базы данных и коллекции

Создаём базу данных somedb и коллекцию helloDoc:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<EOF
use somedb
db.createCollection("helloDoc")
EOF
```

Проверяем наличие базы данных и коллекции:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<EOF
show dbs
use somedb
show collections
EOF
```

Проверяем количество документов в коллекции:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<EOF
use somedb
db.helloDoc.countDocuments()
EOF
```

Для новой пустой коллекции результат должен быть равен 0.

## 11. Запуск Redis и Python API

### 11.1. Запуск Redis

Запускаем сервер кэширования:

```bash
docker compose up -d redis
```

Проверяем состояние контейнера:

```bash
docker compose ps redis
```

### 11.2. Проверка доступности Redis

Выполняем команду PING:

```bash
docker compose exec redis redis-cli ping
```

Ожидаемый результат:

PONG

### 11.3. Проверка информации о Redis

```bash
docker compose exec redis redis-cli INFO server
```

Проверяем версию Redis и информацию о сервере.

### 11.4. Запуск Python API

```bash
docker compose up -d --build pymongo_api
```

Проверяем состояние контейнеров:

```bash
docker compose ps
```

Проверяем переменную окружения REDIS_URL:

```bash
docker compose exec pymongo_api printenv REDIS_URL
```

Ожидаемый результат:

redis://redis:6379/0

## 12. Настройка шардирования коллекции helloDoc

Включаем шардирование базы данных somedb:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<'EOF'
sh.enableSharding("somedb")
EOF
```

Настраиваем шардирование коллекции helloDoc.
В качестве ключа шардирования используем хешированное поле \_id.

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<'EOF'
sh.shardCollection("somedb.helloDoc", { _id: "hashed" })
EOF
```

## 13. Наполнение базы данных документами

Добавляем 1000 документов в коллекцию helloDoc через первый роутер mongos1.

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<'EOF'
use somedb
for(var i = 0; i < 1000; i++) db.helloDoc.insertOne({age:i, name:"ly"+i})
EOF
```

## 14. Проверка общего количества документов

Проверяем количество документов через первый роутер:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<'EOF'
use somedb
db.helloDoc.countDocuments({})
EOF
```

Проверяем количество документов через второй роутер:

```bash
docker compose exec -T mongos2 mongosh --port 27017 --quiet <<'EOF'
use somedb
db.helloDoc.countDocuments({})
EOF
```

## 15. Проверка распределения документов между шардами

Получаем информацию о распределении документов:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<'EOF'
use somedb
db.helloDoc.getShardDistribution()
EOF
```

Получаем статистику по каждому шарду:

```bash
docker compose exec -T mongos1 mongosh --port 27017 --quiet <<'EOF'
use somedb
db.helloDoc.aggregate([
    { $collStats: { count: {} } },
    { $project: { _id: 0, shard: 1, count: 1 } }
]).toArray()
EOF
```

## 16. Получение статистики шардирования и репликации

В приложении реализован дополнительный REST-метод:

GET /{collection_name}/stats

```bash
curl http://localhost:8080/helloDoc/stats
```

## 17. Проверка подключения приложения к Redis

Проверяем доступность Redis непосредственно из контейнера Python-приложения:

```bash
docker compose exec pymongo_api python -c "import os, redis; print(redis.Redis.from_url(os.environ['REDIS_URL']).ping())"
```

Ожидаемый результат:

True

Открываем приложение:

http://localhost:8080

Документация REST API:

http://localhost:8080/docs
