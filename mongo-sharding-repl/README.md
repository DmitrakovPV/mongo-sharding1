# Проект: Репликация MongoDB

### Шаг 1. Запуск контейнеров

```bash
docker compose up -d --build
```

```bash
docker compose ps
```

Все сервисы (`pymongo_api`, `mongos`, `configSrv-1..3`, `shard1-1..3`, `shard2-1..3`) должны быть в статусе `Up`.

### Шаг 2. Инициализация Config Server Replica Set (3 узла)

```bash
docker compose exec -T configSrv-1 mongosh --port 27019 --quiet --eval "rs.initiate({ _id: 'configSrv', configsvr: true, members: [{ _id: 0, host: 'configSrv-1:27019' }, { _id: 1, host: 'configSrv-2:27019' }, { _id: 2, host: 'configSrv-3:27019' }] })"
```

Ожидаемый ответ: `{ ok: 1 }`.

### Шаг 3. Инициализация Shard 1 Replica Set (3 узла)

```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.initiate({ _id: 'shard1', members: [{ _id: 0, host: 'shard1-1:27018' }, { _id: 1, host: 'shard1-2:27018' }, { _id: 2, host: 'shard1-3:27018' }] })"
```

Ожидаемый ответ: `{ ok: 1 }`. Подождите 10–15 секунд.

### Шаг 4. Инициализация Shard 2 Replica Set (3 узла)

```bash
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "rs.initiate({ _id: 'shard2', members: [{ _id: 0, host: 'shard2-1:27018' }, { _id: 1, host: 'shard2-2:27018' }, { _id: 2, host: 'shard2-3:27018' }] })"
```

Ожидаемый ответ: `{ ok: 1 }`. 
### Шаг 5. Добавление шардов в кластер через `mongos`


```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.addShard('shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018')"
```

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.addShard('shard2/shard2-1:27018,shard2-2:27018,shard2-3:27018')"
```

Ожидаемый ответ на каждую: `{ ok: 1, ... }`.

### Шаг 6. Включение шардирования для БД и коллекции

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.enableSharding('somedb'); sh.shardCollection('somedb.helloDoc', { _id: 'hashed' })"
```

Ожидаемый ответ: `{ collectionsharded: 'somedb.helloDoc', ok: 1, ... }`.

### Шаг 7. Наполнение данными (1000 документов)

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "use('somedb'); var bulk = db.helloDoc.initializeOrderedBulkOp(); for (var i = 0; i < 1000; i++) { bulk.insert({ name: 'test_doc_' + i, value: i }); } bulk.execute();"
```

Ожидаемый ответ: `{ ok: 1, nInserted: 1000, ... }`.

---

## 🔍 Проверка результатов

### 1. Работа приложения
Откройте в браузере: **[http://localhost:8080](http://localhost:8080)**

JSON с информацией о кластере.
```json
{
  "mongo_topology_type": "Sharded",
  "collections": {"helloDoc": {"documents_count": 1000}},
  "shards": {
    "shard1": "shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018",
    "shard2": "shard2/shard2-1:27018,shard2-2:27018,shard2-3:27018"
  },
  "status": "OK"
}
```

### 2. Распределение данных по шардам
Убедимся, что документы физически разложены по разным шардам.

**Проверка количества документов на Шарде 1:**
```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "use('somedb'); db.helloDoc.countDocuments()"
```

**Проверка количества документов на Шарде 2:**
```bash
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "use('somedb'); db.helloDoc.countDocuments()"
```

*Ожидаемый результат:* Сумма документов на `shard1` и `shard2` равна **1000**.

### 3. Проверка количества реплик (Отказоустойчивость)

**Количество реплик в Шарде 1:**
```bash
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.status().members.length"
```

**Количество реплик в Шарде 2:**
```bash
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "rs.status().members.length"
```

**Количество реплик в Config Server:**
```bash
docker compose exec -T configSrv-1 mongosh --port 27019 --quiet --eval "rs.status().members.length"
```

*Ожидаемый результат:* каждая из трёх команд возвращает **`3`**.