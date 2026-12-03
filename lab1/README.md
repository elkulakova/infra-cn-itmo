# Лабораторная работа №1. HA Postgres Cluster

Цель работы: Настроить кластер PostgreSQL с высокой доступностью.

# Часть 1. Поднимаем Postgres

Созданы файлы [Dockerfile](./Dockerfile) и [docker-compose.yml](./docker-compose.yml), которые позволяют поднять два контейнера с PostgreSQL и Patroni.

_Порты 8008 и 5432 вынесены в разные директивы, expose и ports. По сути, если записать 8008 в ports, то он тоже станет exposed. В
чем разница?_

_**Ответ: `expose` делает порт доступным только для других контейнеров в одной сети, а `ports` пробрасывает порт на хост-машину, делая его доступным извне.**_

Также созданы файлы конфигурации [postgres0.yml](./postgres0.yml) и [postgres1.yml](./postgres1.yml) для настройки двух нод кластера.
```commandline
docker compose up -d --build
[+] Running 14/14
 ✔ zoo Pulled                                                                                                   6448.0s 
   ✔ 56f27190e824 Pull complete                                                                                  443.5s 
   ✔ 8e70b9b9b078 Pull complete                                                                                 6444.2s 
   ✔ 732c9ebb730c Pull complete                                                                                 6444.2s 
   ✔ ed746366f1b8 Pull complete                                                                                 6444.3s 
   ✔ 10894799ccd9 Pull complete                                                                                 6444.3s 
   ✔ 8d377259558c Pull complete                                                                                 6444.4s 
   ✔ e7688095d1e6 Pull complete                                                                                 6444.4s 
   ✔ 8eab815b3593 Pull complete                                                                                 6444.4s 
   ✔ 00ded6dd259e Pull complete                                                                                 6444.4s 
   ✔ 296f622c8150 Pull complete                                                                                 6444.4s 
   ✔ 4ee3050cff6b Pull complete                                                                                 6444.4s 
   ✔ 98acab318002 Pull complete                                                                                 6444.7s 
   ✔ 878348106a95 Pull complete                                                                                 6444.7s 
[+] Building 913.5s (14/16)                                                                              docker:default
 => [pg-slave internal] load build definition from Dockerfile                                                      0.0s
 => => transferring dockerfile: 873B                                                                               0.0s
 => [pg-master internal] load build definition from Dockerfile                                                     0.0s
 => => transferring dockerfile: 873B                                                                               0.0s
 => [pg-slave internal] load metadata for docker.io/library/postgres:15                                            1.5s
 => [pg-master internal] load .dockerignore                                                                        0.0s
 => => transferring context: 2B                                                                                    0.0s
 => [pg-slave internal] load .dockerignore                                                                         0.0s
 => => transferring context: 2B                                                                                    0.0s
 => [pg-slave 1/5] FROM docker.io/library/postgres:15@sha256:868b5ee219026c0f34c99d696d4494ccb3705cf1a18bed1e0b  793.2s
 => => resolve docker.io/library/postgres:15@sha256:868b5ee219026c0f34c99d696d4494ccb3705cf1a18bed1e0b9de64d9c011  0.0s
 => => sha256:b14fdb40f71c4ccdaf0f01afb3207f1f7e50fe281ad7480fe24e9974632bd892 3.44kB / 3.44kB                     0.0s
 => => sha256:fa54b64892b3a17304dc9036b6fe2a47b4ecec5ac5170a6ce9b3405fc1d447d6 10.16kB / 10.16kB                   0.0s
 => => sha256:f43d753827ff19812b3561dbdcde84f44c50d5208894f5bc41fe3b650c4018a2 1.32kB / 1.32kB                     0.1s
 => => sha256:868b5ee219026c0f34c99d696d4494ccb3705cf1a18bed1e0b9de64d9c011ccd 10.24kB / 10.24kB                   0.0s
 => => sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861 29.84MB / 29.84MB                 210.3s
 => => sha256:fd6ff8ded39ee798dd3c7aae8e1ea79fdea2a40d6c5c8ffe3af7c1b97e54be12 6.44MB / 6.44MB                    36.9s
 => => sha256:d7cbed9500a45e727192362d486cfef580e5996b19a418412a4a6b0eb858389e 1.26MB / 1.26MB                     6.1s
 => => sha256:bc7bd388e769e574a7ef9eea9fb6cc74427b80ad2cb1538af2d4d1da6924fdc4 8.20MB / 8.20MB                    60.9s
 => => sha256:ee53131a7b7ba1428f25a0a8291efecec2041adc7268cd2e8eb3d67b9c1fb0ae 1.31MB / 1.31MB                    44.2s
 => => sha256:efd0c2d7f238a190ce5a4775db145d0ba5984a9ac060db3cbdf3911b40c60c3b 116B / 116B                        44.3s
 => => sha256:3cc614e126bfa95201e5b2c921c8044a0d29e9fb184805a57c910a3732456e3b 3.14kB / 3.14kB                    44.5s
 => => sha256:3baf3de6174bb73c75b00e89185fcc204e7dd6a0f0bf578a068aad954d5d9db4 117.13MB / 117.13MB               792.0s
 => => sha256:c09bd0e390699e8ec95031dd92fb41bb8487868c4fbbea6645a6fd741292403a 9.94kB / 9.94kB                    61.3s
 => => sha256:db9d7b7e30a5354e26cb570693ced93eabc8b76a383f4547a9ff2794066434f1 167B / 167B                        61.7s
 => => sha256:3fb1ffae8dc35c4149008a0dcc18e71475a9fc965e8a68991c99e932258374ed 6.10kB / 6.10kB                    61.8s
 => => sha256:66ab2ccba489545a5334a05acdbbd507484acafe2009ea067843b3893cc3f17f 183B / 183B                        62.0s
 => => extracting sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861                          0.4s
 => => extracting sha256:f43d753827ff19812b3561dbdcde84f44c50d5208894f5bc41fe3b650c4018a2                          0.0s
 => => extracting sha256:fd6ff8ded39ee798dd3c7aae8e1ea79fdea2a40d6c5c8ffe3af7c1b97e54be12                          0.0s
 => => extracting sha256:d7cbed9500a45e727192362d486cfef580e5996b19a418412a4a6b0eb858389e                          0.0s
 => => extracting sha256:bc7bd388e769e574a7ef9eea9fb6cc74427b80ad2cb1538af2d4d1da6924fdc4                          0.1s
 => => extracting sha256:ee53131a7b7ba1428f25a0a8291efecec2041adc7268cd2e8eb3d67b9c1fb0ae                          0.0s
 => => extracting sha256:efd0c2d7f238a190ce5a4775db145d0ba5984a9ac060db3cbdf3911b40c60c3b                          0.0s
 => => extracting sha256:3cc614e126bfa95201e5b2c921c8044a0d29e9fb184805a57c910a3732456e3b                          0.0s
 => => extracting sha256:3baf3de6174bb73c75b00e89185fcc204e7dd6a0f0bf578a068aad954d5d9db4                          1.0s
 => => extracting sha256:c09bd0e390699e8ec95031dd92fb41bb8487868c4fbbea6645a6fd741292403a                          0.0s
 => => extracting sha256:db9d7b7e30a5354e26cb570693ced93eabc8b76a383f4547a9ff2794066434f1                          0.0s
 => => extracting sha256:3fb1ffae8dc35c4149008a0dcc18e71475a9fc965e8a68991c99e932258374ed                          0.0s
 => => extracting sha256:66ab2ccba489545a5334a05acdbbd507484acafe2009ea067843b3893cc3f17f                          0.0s
 => [pg-master internal] load build context                                                                        0.1s
 => => transferring context: 3.65kB                                                                                0.1s
 => [pg-slave internal] load build context                                                                         0.0s
 => => transferring context: 3.65kB                                                                                0.0s
 => [pg-slave 2/5] RUN apt-get update -y &&  apt-get install -y netcat-openbsd python3-pip curl python3-psycopg2  61.4s
 => [pg-master 3/5] RUN python3 -m venv /opt/patroni-venv &&  /opt/patroni-venv/bin/pip install --upgrade pip &&  56.6s
 => [pg-slave 4/5] COPY postgres0.yml /postgres0.yml                                                               0.0s
 => [pg-slave 5/5] COPY postgres1.yml /postgres1.yml                                                               0.0s
 => [pg-master] exporting to image                                                                                 0.6s
 => => exporting layers                                                                                            0.6s
 => => writing image sha256:61e565c1ed6b76cd04f85717a17358cc5501b4589f9c2e52603867d9afb19649                       0.0s
 => => naming to localhost/postgres:patroni                                                                        0.0s
 => [pg-slave] exporting to image                                                                                  0.6s
 => => exporting layers                                                                                            0.6s
 => => writing image sha256:0be04e1fd9fab85c43c783a854218a4ef7225ea8b2af71f9dadb25296a35b5f9                       0.0s
 => => naming to localhost/postgres:patroni                                                                        0.0s
[+] Running 6/6
 ✔ Network lab1_default     Created                                                                                0.0s 
 ✔ Volume "lab1_pg-master"  Created                                                                                0.0s 
 ✔ Volume "lab1_pg-slave"   Created                                                                                0.0s 
 ✔ Container pg-master      Started                                                                                0.2s 
 ✔ Container pg-slave       Started                                                                                0.2s 
 ✔ Container zoo            Started                                                                                0.2s 
```

Проверим, какая нода является главной:

```commandline
docker exec pg-master patronictl -c /postgres0.yml list
+ Cluster: my_cluster (7714058198199029793) ---------+----+-------------+-----+------------+-----+
| Member      | Host      | Role         | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
| postgresql0 | pg-master | Leader       | running   |  3 |             |     |            |     |
| postgresql1 | pg-slave  | Sync Standby | streaming |  3 |   0/6000088 |   0 |  0/6000088 |   0 |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+

docker logs pg-slave --tail 20 | grep -E 'Lock owner|following a leader'
2026-12-03 14:12:09,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:12:19,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:12:29,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:12:39,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:12:49,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:12:59,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:13:09,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:13:19,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:13:29,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:13:39,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:13:49,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:13:59,367 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:14:09,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:14:19,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:14:29,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:14:39,367 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:14:49,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:14:59,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:15:09,367 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
2026-12-03 14:15:19,366 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)

docker logs pg-master --tail 20 | grep -E 'Lock owner|following a leader'
2026-12-03 14:12:49,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:12:59,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:13:09,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:13:19,996 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:13:29,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:13:39,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:13:49,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:13:59,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:14:09,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:14:19,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:14:29,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:14:39,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:14:49,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:14:59,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:15:09,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:15:19,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:15:29,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:15:39,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:15:49,997 INFO: no action. I am (postgresql0), the leader with the lock
2026-12-03 14:15:59,997 INFO: no action. I am (postgresql0), the leader with the lock
```

Главная нода — pg-master, вторичная нода — pg-slave.

_При обычном перезапуске композ-проекта, будет ли сбилден заново образ? А если предварительно отредактировать файлы
postgresX.yml? А если содержимое самого Dockerfile? Почему?_

**_Ответ: при обычном перезапуске композ-проекта образ не будет пересобран, так как Docker использует кэширование слоев. Если отредактировать файлы postgresX.yml, образ также не будет пересобран, так как эти файлы копируются в контейнер на этапе сборки, но изменения в них не влияют на слои образа. Однако, если изменить содержимое Dockerfile, то при следующем запуске композ-проекта образ будет пересобран, так как Docker обнаружит изменения в Dockerfile и создаст новый слой для этих изменений._**

# Часть 2. Проверяем репликацию

Подключаемся к постгрес клиенту psql и подключаемся к обеим нодам постгреса:

```commandline
docker exec -it pg-master psql -U postgres -d postgres # на случай, если на локальной машине не установлен psql, это рабочий способ
psql (15.20 (Debian 15.20-1.pgdg13+1))
Type "help" for help.

postgres=# CREATE TABLE figure_skaters (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    country TEXT NOT NULL,
    birth_date DATE
);
CREATE TABLE
postgres=# INSERT INTO figure_skaters (name, country, birth_date)
VALUES 
    ('Alexandra Ignatova (Trusova)', 'Russia', '2004-06-23'),
    ('Yuzuru Hanyu', 'Japan', '1994-12-07'),
    ('Peter Gumennik', 'Russia', '2002-04-11'),
    ('Vladislav Dikidzhi', 'Russia', '2004-08-22'),
    ('Ilia Malinin', 'USA', '2004-12-02');
INSERT 0 5
postgres=# \dt
             List of relations
 Schema |      Name      | Type  |  Owner   
--------+----------------+-------+----------
 public | figure_skaters | table | postgres
(1 row)

postgres=# \d figure_skaters
                       Table "public.figure_skaters"
   Column   |  Type  | Collation | Nullable |           Default            
------------+--------+-----------+----------+------------------------------
 id         | bigint |           | not null | generated always as identity
 name       | text   |           | not null | 
 country    | text   |           | not null | 
 birth_date | date   |           |          | 
Indexes:
    "figure_skaters_pkey" PRIMARY KEY, btree (id)
postgres=# SELECT * FROM figure_skaters;
 id |             name             | country | birth_date 
----+------------------------------+---------+------------
  1 | Alexandra Ignatova (Trusova) | Russia  | 2004-06-23
  2 | Yuzuru Hanyu                 | Japan   | 1994-12-07
  3 | Peter Gumennik               | Russia  | 2002-04-11
  4 | Vladislav Dikidzhi           | Russia  | 2004-08-22
  5 | Ilia Malinin                 | USA     | 2004-12-02
(5 rows)


docker exec -it pg-slave  psql -U postgres -d postgres # из другого терминала подключаемся на неведущую ноду
psql (15.20 (Debian 15.20-1.pgdg13+1))
Type "help" for help.

postgres=# \dt
             List of relations
 Schema |      Name      | Type  |  Owner   
--------+----------------+-------+----------
 public | figure_skaters | table | postgres
(1 row)

postgres=# SELECT * FROM figure_skaters;
 id |             name             | country | birth_date 
----+------------------------------+---------+------------
  1 | Alexandra Ignatova (Trusova) | Russia  | 2004-06-23
  2 | Yuzuru Hanyu                 | Japan   | 1994-12-07
  3 | Peter Gumennik               | Russia  | 2002-04-11
  4 | Vladislav Dikidzhi           | Russia  | 2004-08-22
  5 | Ilia Malinin                 | USA     | 2004-12-02
(5 rows)
```
На другой ноде действительно создалась та же таблица с теми же данными. Попробуем провести операцию на редактирование в pg-slave:

```commandline
postgres=# INSERT INTO figure_skaters
VALUES (DEFAULT, 'Kaori Sakamoto', 'Japan', '2000-04-09');
ERROR:  cannot execute INSERT in a read-only transaction
```

Действительно получили отказ, так как нода работает в режиме slave/readonly.

# Часть 3. Делаем ~~среднего роста~~ высокую доступность

Обновлен файл [docker-compose.yml](./docker-compose.yml): в сервисы добавлен `haproxy`. Создан соответствующий конфигурационный файл [haproxy.cfg](./haproxy.cfg).

Перезапускаем проект:

```commandline
docker compose up -d
[+] Running 7/7
 ✔ haproxy Pulled                                                                                                                                                                       95.9s 
   ✔ 40748add9f4f Already exists                                                                                                                                                         0.0s 
   ✔ 689b6a62504c Pull complete                                                                                                                                                         11.1s 
   ✔ 1e252bd4da32 Pull complete                                                                                                                                                         11.1s 
   ✔ 0a4120cd98b1 Pull complete                                                                                                                                                         93.9s 
   ✔ 525bb16a1d6b Pull complete                                                                                                                                                         93.9s 
   ✔ 4f4fb700ef54 Pull complete                                                                                                                                                         93.9s 
[+] Running 4/4
 ✔ Container zoo                  Running                                                                                                                                                0.0s 
 ✔ Container pg-slave             Running                                                                                                                                                0.0s 
 ✔ Container pg-master            Started                                                                                                                                                1.7s 
 ✔ Container postgres_entrypoint  Started                                                                                                                                                0.2s
```

Проверки:
```commandline
docker ps # контейнеры поднялись
CONTAINER ID   IMAGE                             COMMAND                  CREATED         STATUS         PORTS                                                                                      NAMES
9de8d09fb813   haproxy:3.0                       "docker-entrypoint.s…"   2 minutes ago   Up 2 minutes   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp, 0.0.0.0:7000->7000/tcp, [::]:7000->7000/tcp   postgres_entrypoint
4bc4a9cabc82   localhost/postgres:patroni        "docker-entrypoint.s…"   2 minutes ago   Up 2 minutes   8008/tcp, 0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp                                      pg-master
2137c5f2dac4   localhost/postgres:patroni        "docker-entrypoint.s…"   5 hours ago     Up 5 hours     8008/tcp, 0.0.0.0:5434->5432/tcp, [::]:5434->5432/tcp                                      pg-slave
7639d4eee7b1   confluentinc/cp-zookeeper:7.7.1   "/etc/confluent/dock…"   2 days ago      Up 9 hours     2888/tcp, 0.0.0.0:2181->2181/tcp, [::]:2181->2181/tcp, 3888/tcp                            zoo

docker exec pg-master patronictl -c /postgres0.yml list # Обе ноды корректно поднялись и распределили между собой роли мастера и слейва, в этот раз слейвом стала pg-master
+ Cluster: my_cluster (7714058198199029793) ---------+----+-------------+-----+------------+-----+
| Member      | Host      | Role         | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
| postgresql0 | pg-master | Sync Standby | streaming |  4 |   0/B000218 |   0 |  0/B000218 |   0 |
| postgresql1 | pg-slave  | Leader       | running   |  4 |             |     |            |     |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+

docker logs pg-master --tail 5 | grep -E 'leader|secondary|following'
2026-12-03 19:27:51.947 UTC [37] LOG:  restartpoint complete: wrote 2 buffers (0.0%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.003 s, sync=0.001 s, total=0.008 s; sync files=1, longest=0.001 s, average=0.001 s; distance=0 kB, estimate=0 kB
2026-12-03 19:27:51.947 UTC [37] LOG:  recovery restart point at 0/B000218
2026-12-03 19:27:51.947 UTC [37] DETAIL:  Last completed transaction was at log time 2026-12-03 19:23:02.358931+00.
2026-12-03 19:27:52,889 INFO: no action. I am (postgresql0), a secondary, and following a leader (postgresql1)
2026-12-03 19:28:02,889 INFO: no action. I am (postgresql0), a secondary, and following a leader (postgresql1)

docker logs pg-slave  --tail 5 | grep -E 'leader|secondary|following'
2026-12-03 19:27:51.329 UTC [37] LOG:  checkpoint starting: time
2026-12-03 19:27:51.335 UTC [37] LOG:  checkpoint complete: wrote 1 buffers (0.0%); 0 WAL file(s) added, 0 removed, 1 recycled; write=0.001 s, sync=0.001 s, total=0.007 s; sync files=1, longest=0.001 s, average=0.001 s; distance=0 kB, estimate=53442 kB
2026-12-03 19:27:52,255 INFO: no action. I am (postgresql1), the leader with the lock
2026-12-03 19:28:02,254 INFO: no action. I am (postgresql1), the leader with the lock
2026-12-03 19:28:12,253 INFO: no action. I am (postgresql1), the leader with the lock

docker logs postgres_entrypoint --tail 20 # HAProxy поднялся без ошибок
[NOTICE]   (1) : New worker (8) forked
[NOTICE]   (1) : Loading success.
[WARNING]  (8) : Server postgres/postgresql_pg_master_5432 is DOWN, reason: Layer4 connection problem, info: "Connection refused", check duration: 0ms. 1 active and 0 backup servers left. 0 sessions active, 0 requeued, 0 remaining in queue.

docker logs zoo --tail 10 # Zookeeper подцепился к кластеру без ошибок
[2026-12-03 14:25:09,560] INFO Unable to read additional data from client, it probably closed the socket: address = /172.19.0.4:60596, session = 0x10000004b230006 (org.apache.zookeeper.server.NIOServerCnxn)
[2026-12-03 14:25:39,551] INFO Expiring session 0x10000004b230006, timeout of 30000ms exceeded (org.apache.zookeeper.server.ZooKeeperServer)
[2026-12-03 18:28:15,027] INFO Unable to read additional data from client, it probably closed the socket: address = /172.19.0.4:49294, session = 0x10000004b230007 (org.apache.zookeeper.server.NIOServerCnxn)
[2026-12-03 18:28:46,324] INFO Expiring session 0x10000004b230007, timeout of 30000ms exceeded (org.apache.zookeeper.server.ZooKeeperServer)
[2026-12-03 19:22:51,242] INFO Unable to read additional data from client, it probably closed the socket: address = /172.19.0.4:57656, session = 0x10000004b230008 (org.apache.zookeeper.server.NIOServerCnxn)
[2026-12-03 19:23:22,325] INFO Expiring session 0x10000004b230008, timeout of 30000ms exceeded (org.apache.zookeeper.server.ZooKeeperServer)
[2026-12-03 19:24:40,759] INFO Unable to read additional data from client, it probably closed the socket: address = /172.19.0.4:47204, session = 0x10000004b23000a (org.apache.zookeeper.server.NIOServerCnxn)
[2026-12-03 19:25:12,324] INFO Expiring session 0x10000004b23000a, timeout of 30000ms exceeded (org.apache.zookeeper.server.ZooKeeperServer)
[2026-12-03 19:26:28,125] INFO Unable to read additional data from client, it probably closed the socket: address = /172.19.0.4:38728, session = 0x10000004b23000b (org.apache.zookeeper.server.NIOServerCnxn)
[2026-12-03 19:26:58,324] INFO Expiring session 0x10000004b23000b, timeout of 30000ms exceeded (org.apache.zookeeper.server.ZooKeeperServer)
```

Подключаемся на ноду с haproxy:

```commandline
docker ps --format 'table {{.Names}}\t{{.Ports}}'
NAMES                 PORTS
postgres_entrypoint   0.0.0.0:5432->5432/tcp, [::]:5432->5432/tcp, 0.0.0.0:7000->7000/tcp, [::]:7000->7000/tcp
pg-master             8008/tcp, 0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp
pg-slave              8008/tcp, 0.0.0.0:5434->5432/tcp, [::]:5434->5432/tcp
zoo                   2888/tcp, 0.0.0.0:2181->2181/tcp, [::]:2181->2181/tcp, 3888/tcp

psql -h 127.0.0.1 -p 5432 -U postgres -d postgres
Password for user postgres: 
psql (16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), server 15.20 (Debian 15.20-1.pgdg13+1))
Type "help" for help.

postgres=# SELECT pg_is_in_recovery() AS is_replica, inet_server_addr() AS backend_ip;
 is_replica | backend_ip 
------------+------------
 f          | 172.19.0.3 # перенаправление на мастер-ноду, как видно ниже по IP pg-slave
(1 row)

docker exec pg-master hostname -i
  docker exec pg-slave  hostname -i
172.19.0.4
172.19.0.3
```

# Задание

**Улучшить лабораторную, настроив кластер так, чтобы после “возвращения” второй ноды в кластер она автоматически получала данные, которые были записаны в ее отсутствие.**

Идея: пока одна нода недоступна, лидер продолжает принимать запись. Когда нода возвращается, Patroni сам возвращает её в кластер как реплику и догоняет накопившиеся изменения (через streaming / `pg_rewind` / при необходимости полный reinit), без ручного `pg_basebackup`.

## 1. Настройки для автоматического возврата ноды

В [postgres0.yml](./postgres0.yml) и [postgres1.yml](./postgres1.yml) добавлено:

```yaml
remove_data_directory_on_rewind_failure: true
remove_data_directory_on_diverged_timelines: true
```

После failover у бывшего лидера и нового лидера могут разойтись timeline’ы (истории WAL). `pg_rewind` «отматывает» каталог данных старой primary до общего пункта с новым лидером и позволяет снова стать репликой, не копируя всю базу заново.

**Что сделает Patroni при неудачном rewind.** Если rewind не удался (или timeline’ы разошлись так, что проще пересоздать data dir), при этих флагах Patroni сам удалит локальный каталог данных ноды и заново склонирует его с текущего лидера. В итоге вернувшаяся нода всё равно автоматически получает актуальные данные.

Уже были включены и остаются важными: `use_pg_rewind: true`, `use_slots: true`, `wal_log_hints: on` (слоты не дают лидеру слишком рано выбрасывать WAL, нужный отставшей реплике).

## 2. `wal_keep_size` вместо `wal_keep_segments` (PostgreSQL 15)

В параметрах PostgreSQL заменено:

```yaml
# было (устарело в современных версиях PG)
wal_keep_segments: 8

# стало (актуально для PG15)
wal_keep_size: 128MB
```

`wal_keep_segments` считал «сколько старых WAL-файлов держать» и в PG15 считается устаревшим. `wal_keep_size` задаёт тот же смысл в объёме: лидер дополнительно удерживает ~128MB WAL (раньше 8 сегментов × 16MB ≈ 128MB). Это запас на случай, если реплика ненадолго отстала, и рядом с replication slots повышает шанс догнать данные без полной переинициализации.

## 3. WAL-архив в volume, а не в `/tmp`

`archive_command` изменён:

```yaml
# было — архив пропадал при пересоздании/рестарте контейнера
archive_command: mkdir -p /tmp/wal_archive && ...

# стало — архив лежит на смонтированном volume с данными ноды
archive_command: mkdir -p /var/lib/postgresql/data/wal_archive && test ! -f /var/lib/postgresql/data/wal_archive/%f && cp %p /var/lib/postgresql/data/wal_archive/%f
```

Путь `/var/lib/postgresql/data` уже смонтирован в named volume (`pg-master` / `pg-slave` в compose), поэтому архивные WAL переживают рестарт контейнера. Это помогает восстановлению/rewind, когда нужные сегменты уже ушли из `pg_wal`, но ещё есть в архиве.

> Секция `bootstrap.dcs` применяется при **первой** инициализации кластера. Для уже работающего кластера динамические параметры DCS нужно дополнительно применить через `patronictl edit-config` (или пересоздать volumes, если допустим сброс данных). Файлы `postgresX.yml` обновлены, чтобы конфиг был корректным при следующем деплое/пересборке образа (`docker compose up -d --build`).

Применяем изменения:

```commandline
docker exec -i pg-master patronictl -c /postgres0.yml edit-config --force \
    -s remove_data_directory_on_rewind_failure=true \
    -s remove_data_directory_on_diverged_timelines=true \
    -p wal_keep_size=128MB \
    -p 'archive_command=mkdir -p /var/lib/postgresql/data/wal_archive && test ! -f /var/lib/postgresql/data/wal_archive/%f && cp %p /var/lib/postgresql/data/wal_archive/%f'
    
docker exec pg-master patronictl -c /postgres0.yml show-config
loop_wait: 10
master_start_timeout: 300
maximum_lag_on_failover: 10485760
postgresql:
  parameters:
    archive_command: mkdir -p /var/lib/postgresql/data/wal_archive && test ! -f /var/lib/postgresql/data/wal_archive/%f && cp %p /var/lib/postgresql/data/wal_archive/%f
    archive_mode: always
    archive_timeout: 1800s
    hot_standby: 'on'
    max_replication_slots: 10
    max_wal_senders: 10
    wal_keep_size: 128MB
    wal_level: replica
    wal_log_hints: 'on'
  use_pg_rewind: true
  use_slots: true
remove_data_directory_on_diverged_timelines: true
remove_data_directory_on_rewind_failure: true
retry_timeout: 10
synchronous_mode: true
ttl: 30
```

## 4. Проверка: failover лидера и автодогон вернувшейся ноды

Сценарий: останавливаем текущего Leader → ждём, пока вторая нода станет Leader → пишем данные через HAProxy → поднимаем старую ноду → убеждаемся, что она сама стала репликой и получила данные, записанные в её отсутствие.

### 4.1. Состояние «до»

```commandline
docker exec pg-master patronictl -c /postgres0.yml list
+ Cluster: my_cluster (7714058198199029793) ---------+----+-------------+-----+------------+-----+
| Member      | Host      | Role         | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
| postgresql0 | pg-master | Sync Standby | streaming |  4 |   0/C000000 |   0 |  0/C000000 |   0 |
| postgresql1 | pg-slave  | Leader       | running   |  4 |             |     |            |     |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
```

Лидер на момент теста — `pg-slave` (`postgresql1`).

### 4.2. Остановка лидера и failover

```commandline
docker stop pg-slave
pg-slave
```

Через короткое время лидером стала оставшаяся нода (`postgresql0` / `pg-master`), timeline сменился `4 → 5`:

```commandline
docker exec pg-master patronictl -c /postgres0.yml list
+ Cluster: my_cluster (7714058198199029793) -+----+-------------+-----+------------+-----+
| Member      | Host      | Role   | State   | TL | Receive LSN | Lag | Replay LSN | Lag |
+-------------+-----------+--------+---------+----+-------------+-----+------------+-----+
| postgresql0 | pg-master | Leader | running |  5 |             |     |            |     |
+-------------+-----------+--------+---------+----+-------------+-----+------------+-----+

docker logs pg-master --tail 30 | grep -Ei 'leader|Lock owner|promoted'
...
2026-12-03 20:39:38,625 INFO: promoted self to leader by acquiring session lock
2026-12-03 20:39:38.625 UTC [39] LOG:  received promote request
2026-12-03 20:39:38.627 UTC [39] LOG:  selected new timeline ID: 5
2026-12-03 20:39:38.648 UTC [35] LOG:  database system is ready to accept connections
2026-12-03 20:39:39,635 INFO: no action. I am (postgresql0), the leader with the lock
```

Ключевые строки: `promoted self to leader` и `selected new timeline ID: 5`.

### 4.3. Запись через HAProxy в отсутствие старой ноды

```commandline
psql -h 127.0.0.1 -p 5432 -U postgres -d postgres
Password for user postgres: 
psql (16.15 (Ubuntu 16.15-0ubuntu0.24.04.1), server 15.20 (Debian 15.20-1.pgdg13+1))
Type "help" for help.

postgres=# SELECT pg_is_in_recovery() AS is_replica, inet_server_addr() AS backend_ip;
 is_replica | backend_ip 
------------+------------
 f          | 172.19.0.4
(1 row)

postgres=# INSERT INTO figure_skaters (name, country, birth_date)
  VALUES ('Kaori Sakamoto', 'Japan', '2000-04-09'),
         ('Shoma Uno', 'Japan', '1997-12-03');
  SELECT id, name FROM figure_skaters ORDER BY id;
INSERT 0 2
 id |             name             
----+------------------------------
  1 | Alexandra Ignatova (Trusova)
  2 | Yuzuru Hanyu
  3 | Peter Gumennik
  4 | Vladislav Dikidzhi
  5 | Ilia Malinin
  6 | Kaori Sakamoto
  7 | Shoma Uno
(7 rows)

docker exec pg-master hostname -i
172.19.0.4
```

`is_replica = f` и `backend_ip = 172.19.0.4` совпадает с IP `pg-master` — HAProxy после failover направил запись на нового лидера. Строки с `id` 6 и 7 появились уже **после** остановки `pg-slave`.

Контрольная проверка напрямую на лидере (`:5433`):

```commandline
psql -h 127.0.0.1 -p 5433 -U postgres -d postgres
...
postgres=# SELECT * FROM figure_skaters;
 id |             name             | country | birth_date 
----+------------------------------+---------+------------
  1 | Alexandra Ignatova (Trusova) | Russia  | 2004-06-23
  2 | Yuzuru Hanyu                 | Japan   | 1994-12-07
  3 | Peter Gumennik               | Russia  | 2002-04-11
  4 | Vladislav Dikidzhi           | Russia  | 2004-08-22
  5 | Ilia Malinin                 | USA     | 2004-12-02
  6 | Kaori Sakamoto               | Japan   | 2000-04-09
  7 | Shoma Uno                    | Japan   | 1997-12-03
(7 rows)
```

### 4.4. Возврат старой ноды и автодогон данных

```commandline
docker start pg-slave
pg-slave
```

После возврата `postgresql1` снова в кластере как **Sync Standby** / `streaming`, Lag = 0, на том же timeline 5:

```commandline
docker exec pg-master patronictl -c /postgres0.yml list
+ Cluster: my_cluster (7714058198199029793) ---------+----+-------------+-----+------------+-----+
| Member      | Host      | Role         | State     | TL | Receive LSN | Lag | Replay LSN | Lag |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
| postgresql0 | pg-master | Leader       | running   |  5 |             |     |            |     |
| postgresql1 | pg-slave  | Sync Standby | streaming |  5 |   0/C000718 |   0 |  0/C000718 |   0 |
+-------------+-----------+--------------+-----------+----+-------------+-----+------------+-----+
```

Лог вернувшейся ноды:

```commandline
docker logs pg-slave --tail 30 | grep -Ei 'secondary|timeline|streaming|following a leader|Lock owner'
2026-12-03 20:48:06,301 INFO: starting as a secondary
2026-12-03 20:48:06.472 UTC [44] LOG:  fetching timeline history file for timeline 5 from primary server
2026-12-03 20:48:06.474 UTC [44] LOG:  started streaming WAL from primary at 0/C000000 on timeline 4
2026-12-03 20:48:06.474 UTC [40] LOG:  new target timeline is 5
2026-12-03 20:48:06.474 UTC [44] LOG:  restarted WAL streaming at 0/C000000 on timeline 5
2026-12-03 20:48:06,475 INFO: Lock owner: postgresql0; I am postgresql1
2026-12-03 20:48:06,482 INFO: no action. I am (postgresql1), a secondary, and following a leader (postgresql0)
```

На лидере при этом видно, что реплика снова назначена синхронным стендбаем:

```commandline
2026-12-03 20:48:09,632 INFO: Assigning synchronous standby status to ['postgresql1']
2026-12-03 20:48:09.736 UTC [267] LOG:  standby "postgresql1" is now a synchronous standby with priority 1
```

Проверка данных **на вернувшейся** ноде:

```commandline
docker exec -it pg-slave psql -U postgres -d postgres -c \
    "SELECT pg_is_in_recovery(); SELECT id, name FROM figure_skaters ORDER BY id;"
 pg_is_in_recovery 
-------------------
 t
(1 row)

 id |             name             
----+------------------------------
  1 | Alexandra Ignatova (Trusova)
  2 | Yuzuru Hanyu
  3 | Peter Gumennik
  4 | Vladislav Dikidzhi
  5 | Ilia Malinin
  6 | Kaori Sakamoto
  7 | Shoma Uno
(7 rows)
```

`pg_is_in_recovery() = t` — нода в режиме реплики; строки 6–7, записанные в её отсутствие, уже на месте.

## 5. Вывод по проверке автодогона

После принудительной остановки лидера (`pg-slave`) Patroni повысил `pg-master` до Leader (timeline 5). Запись через HAProxy (`:5432`) продолжила идти на актуальный лидер. Когда `pg-slave` вернули командой `docker start`, он **сам** вошёл в кластер как secondary, переключился на timeline 5 и догнал WAL со стриминга (`streaming`, Lag = 0) — без ручного `pg_basebackup`. Новые данные (`Kaori Sakamoto`, `Shoma Uno`) появились на вернувшейся ноде автоматически. Настроенные ранее `use_pg_rewind` / replication slots / `wal_keep_size` / архив WAL и флаги `remove_data_directory_on_*` обеспечивают такой автодогон; в этом прогоне хватило перехода в standby + streaming по новому timeline.

# Вывод по лабораторной работе

В ходе работы развёрнут высокодоступный кластер PostgreSQL на двух нодах с координацией через Patroni и ZooKeeper и единой точкой входа через HAProxy.

1. **Кластер и роли.** Две ноды Postgres + Patroni поднимаются через Docker Compose. Роль Leader/Replica назначается автоматически; имя контейнера (`pg-master` / `pg-slave`) не гарантирует роль — её показывает `patronictl list`.
2. **Репликация.** Запись возможна только на лидере; на реплике те же данные появляются автоматически, а `INSERT`/`DELETE` получают отказ (`read-only transaction`).
3. **Балансировка.** HAProxy на порту `5432` пускает клиентский трафик на текущего лидера (health-check Patroni REST API на `8008`: у лидера HTTP 200, у реплики 503).
4. **Отказоустойчивость и автодогон.** При остановке лидера происходит failover; после возврата бывшая primary нода сама становится репликой и получает данные, записанные в её отсутствие. Для устойчивости догона настроены `wal_keep_size`, постоянный WAL-архив на volume и флаги автоматического reinit при неудачном rewind.

В результате получен рабочий HA-стенд: клиент ходит в одну точку (`postgres_entrypoint:5432`), а смена лидера и восстановление отставшей ноды происходят без ручного вмешательства в данные.
