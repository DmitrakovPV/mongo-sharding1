### 1. Поднять стенд
cd sharding-repl-cache
docker compose up -d

### 2. Дождаться старта всех контейнеров
docker compose ps
Ожидаемый результат: Все сервисы должны быть в состоянии Up.

### 3. Инициализировать кластер MongoDB
Выполнить команды из раздела «Ручная инициализация» ниже (шаги 1–4).

### 4. Наполнить кластер данными
Выполнить команду из раздела «Ручная инициализация» ниже (шаг 5).

### 5. Проверить работу приложения
Открыть в браузере: http://localhost:8080

Приложение отвечает JSON, в котором видно:
- Информацию о MongoDB (коллекция шардирована, данные распределены по двум шардам)
- Статус репликации (каждый шард работает как Replica Set с 3 узлами)
- Статус кэширования Redis (cache_enabled: true)

---

## Ручная инициализация

### 1. Инициализация Config Server Replica Set
docker compose exec -T configSrv-1 mongosh --port 27019 --quiet --eval "rs.initiate({ _id: 'configSrv', configsvr: true, members: [{ _id: 0, host: 'configSrv-1:27019' }, { _id: 1, host: 'configSrv-2:27019' }, { _id: 2, host: 'configSrv-3:27019' }] })"

### 2. Инициализация Shard 1 Replica Set
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.initiate({ _id: 'shard1', members: [{ _id: 0, host: 'shard1-1:27018' }, { _id: 1, host: 'shard1-2:27018' }, { _id: 2, host: 'shard1-3:27018' }] })"

### 3. Инициализация Shard 2 Replica Set
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "rs.initiate({ _id: 'shard2', members: [{ _id: 0, host: 'shard2-1:27018' }, { _id: 1, host: 'shard2-2:27018' }, { _id: 2, host: 'shard2-3:27018' }] })"

Рекомендуется подождать 5-10 секунд после инициализации реплика-сетов, чтобы прошли выборы primary.

### 4. Добавление шардов в кластер и включение шардирования
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.addShard('shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018')"
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.addShard('shard2/shard2-1:27018,shard2-2:27018,shard2-3:27018')"
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "sh.enableSharding('somedb'); sh.shardCollection('somedb.helloDoc', { _id: 'hashed' })"

### 5. Наполнение БД тестовыми данными
docker compose exec -T mongos mongosh --port 27017 --quiet --eval "use('somedb'); for(var i = 0; i < 1000; i++) db.helloDoc.insertOne({age:i, name:'ly'+i})"

---