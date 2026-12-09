# Задание 4. Кеширование 

## Шаг 1. Запуск контейнеров

```bash
docker compose up -d --build
docker compose ps
```

Ожидаемо: **12 контейнеров** в статусе `Up`

---

## Шаг 2. Инициализация Config Server Replica Set

```bash
docker compose exec -T configSrv-1 mongosh --port 27019 --quiet --eval "rs.initiate({ _id: 'configSrv', configsvr: true, members: [{ _id: 0, host: 'configSrv-1:27019' }, { _id: 1, host: 'configSrv-2:27019' }, { _id: 2, host: 'configSrv-3:27019' }] })"
```

Ожидаемый результат: `{ ok: 1 }`. 

---

## Шаг 3. Инициализация Shard 1 Replica Set

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.initiate({ _id: 'shard1', members: [{ _id: 0, host: 'shard1-1:27018' }, { _id: 1, host: 'shard1-2:27018' }, { _id: 2, host: 'shard1-3:27018' }] })"
```

Ожидаемый результат: `{ ok: 1 }`. 

---

## Шаг 4. Инициализация Shard 2 Replica Set

```bash
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "rs.initiate({ _id: 'shard2', members: [{ _id: 0, host: 'shard2-1:27018' }, { _id: 1, host: 'shard2-2:27018' }, { _id: 2, host: 'shard2-3:27018' }] })"
```

Ожидаемый результат: `{ ok: 1 }`.

---

## Шаг 5. Добавление шардов в кластер

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.addShard('shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018')"
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.addShard('shard2/shard2-1:27018,shard2-2:27018,shard2-3:27018')"
```

Ожидаемый результат: `{ shardAdded: 'shard1', ok: 1, ... }` и `{ shardAdded: 'shard2', ok: 1, ... }`.

---

## Шаг 6. Включение шардирования коллекции

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.enableSharding('somedb'); sh.shardCollection('somedb.helloDoc', { _id: 'hashed' })"
```

Ожидаемый результат: `{ collectionsharded: 'somedb.helloDoc', ok: 1, ... }`.

---

## Шаг 7. Наполнение БД

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "use('somedb'); var bulk = db.helloDoc.initializeOrderedBulkOp(); for (var i = 0; i < 1000; i++) { bulk.insert({ name: 'test_doc_' + i, value: i }); } bulk.execute();"
```

Ожидаемый результат: `{ ok: 1, nInserted: 1000, ... }`.

---

## Шаг 8. Проверка приложения

Открыть в браузере: **http://localhost:8080**

Ожидаемый результат:
- `documents_count` ≥ 1000
- `cache_enabled: true`
- `mongo_topology_type: "Sharded"`
- оба шарда как Replica Set-ы

---

## Шаг 9. Проверка количества документов по шардам

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "use('somedb'); db.helloDoc.countDocuments()"
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "use('somedb'); db.helloDoc.countDocuments()"
```

Ожидаемый результат: сумма = 1000
---

## Шаг 10. Проверка количества реплик

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.status().members.length"
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "rs.status().members.length"
docker compose exec -T configSrv-1 mongosh --port 27019 --quiet --eval "rs.status().members.length"
```

Ожидаемый результат: каждая команда возвращает `3`.

---

## Шаг 11. Проверка кеширования

**Первый запрос:**
```bash
Measure-Command { Invoke-WebRequest -Uri "http://localhost:8080/somedb/users" -UseBasicParsing -ErrorAction SilentlyContinue | Out-Null } | Select-Object TotalMilliseconds
```

Ожидаемый результат: **> 100 мс**.

**Второй запрос:**
```bash
Measure-Command { Invoke-WebRequest -Uri "http://localhost:8080/somedb/users" -UseBasicParsing -ErrorAction SilentlyContinue | Out-Null } | Select-Object TotalMilliseconds
```

Ожидаемый результат: **< 100 мс**.

---