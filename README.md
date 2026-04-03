# Otus-DB__8
Репликация в PostgreSQL 

Физическая и логическая репликация PostgreSQL
Цель

Настроить физическую и логическую репликации PostgreSQL.

1. Физическая репликация

Запускаем стенд
```
cd ~/replication/physical
docker compose up -d
```


Проверяем статус работы мастера

Подключаемся к мастеру:
```
docker exec -it pg-master psql -U postgres -c "select * from pg_stat_replication;"
```
Проверяем слот репликации

На мастере:
```
docker exec -it pg-master psql -U postgres -c "SELECT slot_name, slot_type, active FROM pg_replication_slots;"
```


Заносим данные на мастере

Подключаемся к мастеру:
```
docker exec -it pg-master psql -U postgres
```

Выполняем:
```
CREATE DATABASE test_bd;
\c test_bd

CREATE TABLE t (t int);
INSERT INTO t VALUES (99);

\q
```

Проверяем на реплике через 5 минут

Подключаемся к реплике:
```
docker exec -it pg-replica psql -U postgres
```

Переходим в тестовую БД и смотрим данные:
```
\c test_bd

SELECT * FROM t;

\q
```


Проверяем размер во времени в отставании реплики от мастера

На реплике:
```
docker exec -it pg-replica psql -U postgres -d test_bd -c "SELECT now() - pg_last_xact_replay_timestamp();"
```

2. Логическая репликация
   
Запускаем стенд
```
mkdir -p ~/replication/logical
cd ~/replication/logical
```

Настройка pg-master1

```
docker exec -it pg-master1 psql -U postgres
```

Создаём БД и таблицу
```
CREATE DATABASE test_bd;
\c test_bd

CREATE TABLE test (t int);
INSERT INTO test VALUES (99);
```

Создаём пользователя репликации
```
CREATE ROLE replica WITH LOGIN PASSWORD '123456';
GRANT CONNECT ON DATABASE test_bd TO replica;
GRANT USAGE ON SCHEMA public TO replica;
GRANT SELECT ON TABLE test TO replica;
```

Включаем публикацию
```
CREATE PUBLICATION test_pub FOR TABLE test;
```

Проверка
```
SELECT * FROM pg_publication;
```


Настройка pg-replica1

```
docker exec -it pg-replica1 psql -U postgres
```
Создаём БД
```
CREATE DATABASE test_bd;
\c test_bd

CREATE TABLE test (t int);
```

Подписка
```
CREATE SUBSCRIPTION test_sub
CONNECTION 'host=pg-master1 port=5432 user=replica password=123456 dbname=test_bd'
PUBLICATION test_pub;
```

Тест
   
на мастере:
```
INSERT INTO test VALUES (100);
```

на реплике:
```
SELECT * FROM test;
```


