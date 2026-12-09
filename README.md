# Проект: Шардирование MongoDB 

### Принцип работы

1. Приложение `pymongo_api` отправляет все запросы в маршрутизатор `mongos`.
2. `mongos` обращается к `configSrv`, чтобы узнать, на каком шарде лежат нужные данные.
3. `mongos` перенаправляет запрос в нужный шард (`shard1` или `shard2`).
4. Данные распределяются между шардами по хешированному ключу `_id` для равномерной нагрузки.

---

## 🛠 Требования для запуска

- Установленные **Docker** и **Docker Compose**.
- Выделенные ресурсы: минимум **2 CPU** и **4 ГБ ОЗУ**.
- Свободный порт **8080** (для приложения).

---

### Шаг 1. Запуск контейнеров

Из корневой директории проекта (где лежит `compose.yaml`) выполните:

```bash
docker compose up -d --build
```

Дождитесь завершения сборки. Убедитесь, что все 5 контейнеров запущены:

```bash
docker compose ps
```

Все сервисы (`pymongo_api`, `mongos`, `configSrv`, `shard1`, `shard2`) должны быть в статусе `Up`.

---

### Шаг 2. Инициализация сервера конфигурации

Сервер конфигурации (`configSrv`) обязательно должен быть инициализирован как Replica Set (даже если он состоит из одного узла), иначе маршрутизатор `mongos` не сможет с ним работать.

```bash
docker compose exec -T configSrv mongosh --port 27019 --quiet --eval "rs.initiate({ _id: 'configSrv', configsvr: true, members: [{ _id: 0, host: 'configSrv:27019' }] })"
```

Ожидаемый ответ: `{ ok: 1 }`

Подождите 5–10 секунд, чтобы конфиг-сервер выбрал себя в качестве Primary.

---

### Шаг 3. Инициализация шардов как Replica Set

Начиная с MongoDB 4.4, каждый шард в шардированном кластере **обязан** быть Replica Set (даже если он состоит из одного узла).

**Инициализация Шарда 1:**

```bash
docker compose exec -T shard1 mongosh --port 27018 --quiet --eval "rs.initiate({ _id: 'shard1', members: [{ _id: 0, host: 'shard1:27018' }] })"
```

**Инициализация Шарда 2:**

```bash
docker compose exec -T shard2 mongosh --port 27018 --quiet --eval "rs.initiate({ _id: 'shard2', members: [{ _id: 0, host: 'shard2:27018' }] })"
```

Ожидаемый ответ на каждую: `{ ok: 1 }`

Подождите 5–10 секунд, чтобы каждый шард стал Primary.

---

### Шаг 4. Добавление шардов в кластер

Подключаемся к маршрутизатору `mongos` и добавляем в кластер оба шарда. **Обратите внимание на формат URL:** `<имя_replica_set>/<хост:порт>`.

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.addShard('shard1/shard1:27018')"
```

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.addShard('shard2/shard2:27018')"
```

Ожидаемый ответ на каждую: `{ ok: 1, '$clusterTime': ... }`

---

### Шаг 5. Включение шардирования для БД и коллекции

Включаем шардирование для базы данных `somedb` и коллекции `helloDoc`. Используем ключ `_id: hashed` для равномерного распределения данных:

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.enableSharding('somedb'); sh.shardCollection('somedb.helloDoc', { _id: 'hashed' })"
```

Ожидаемый ответ: `{ collectionsharded: 'somedb.helloDoc', ok: 1, ... }`

---

### Шаг 6. Наполнение данными (1000 документов)

Вставляем 1000 тестовых документов через маршрутизатор `mongos`:

```bash
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "use('somedb'); var bulk = db.helloDoc.initializeOrderedBulkOp(); for (var i = 0; i < 1000; i++) { bulk.insert({ name: 'test_doc_' + i, value: i }); } bulk.execute();"
```

Ожидаемый ответ: `{ ok: 1, nInserted: 1000, ... }`