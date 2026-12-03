3️⃣

## ЛР 3. HA Postgres Cluster

## Задача

Развернуть и настроить высокодоступный кластер Postgres

💡Работу можно выполнять локально или на выданной ВМ (возможно, придется доустановить Docker)

## Гайд

- 1. Подготавливаем Dockerfile для нашего постгреса. Кластеризацию будем делать с помощью Patroni, а ему необходим доступ к бинарникам самого постгреса. Поэтому будем билдить образ, который сразу содержит в себе Postgres + Patroni [URL 🔗](https://github.com/patroni/patroni)

Dockerfile

## Часть 1. Поднимаем Postgres

## FROM postgres:15

```
\# Ставим нужные для Patroni зависимости
RUN apt-get update -y && \
apt-get install -y netcat-openbsd python3-pip curl python3-psycopg2 python3-venv iputils-ping
```

\# Используем виртуальное окружение, доустанавливаем, собственно, Patroni

RUN python3 -m venv /opt/patroni-venv && \

/opt/patroni-venv/bin/pip install --upgrade pip && \

/opt/patroni-venv/bin/pip install patroni[zookeeper] psycopg2-binary

\# Копируем конфигурацию для двух узлов кластера Patroni

COPY postgres0.yml /postgres0.yml

COPY postgres1.yml /postgres1.yml

ENV PATH="/opt/patroni-venv/bin:\$PATH"


USER postgres

#CMD не задаем, т.к. все равно будем переопределять его далее в compose

- 2. Подготавливаем compose файл, в котором описываем наш деплой постгреса. Так же добавляем в него Zookepeer, который нужен для непосредственного управления репликацией и определением “лидера” кластера [URL 🔗](https://zookeeper.apache.org/)

docker-compose.yml

```
services:
pg-master:
build: .
image: localhost/postres:patroni # имя для кастомного образа из Dockerfile, можно задать любое
container_name: pg-master # Будущий адрес первой ноды
restart: always
hostname: pg-master
environment:
POSTGRES_USER: postgres
POSTGRES_PASSWORD: postgres
PGDATA: '/var/lib/postgresql/data/pgdata'
expose:
- 8008
ports:
- 5433:5432
volumes:
- pg-master:/var/lib/postgresql/data
command: patroni /postgres0.yml
pg-slave:
build: .
image: localhost/postres:patroni # имя для кастомного образа из Dockerfile, можно задать любое
container_name: pg-slave # Будущий адрес второй ноды
restart: always
hostname: pg-slave
expose:
- 8008
ports:
- 5434:5432
volumes:
- pg-slave:/var/lib/postgresql/data
environment:
POSTGRES_USER: postgres
POSTGRES_PASSWORD: postgres
PGDATA: '/var/lib/postgresql/data/pgdata'
command: patroni /postgres1.yml
zoo:
image: confluentinc/cp-zookeeper:7.7.1
container_name: zoo # Будущий адрес зукипера
restart: always
hostname: zoo
ports:
- 2181:2181
environment:
ZOOKEEPER_CLIENT_PORT: 2181
ZOOKEEPER_TICK_TIME: 2000
volumes:
pg-master:
pg-slave:
```

- 💡Порты 8008 и 5432 вынесены в разные директивы, expose и ports. По сути, если записать 8008 в ports, то он тоже станет exposed. В чем разница?

- 3. Создаем упомянутые выше postgres0.yml и затем на основе него — postgres1.yml (надо будешь лишь поменять имя, адреса и место хранения данных ноды с первой на вторую)

```
postgres0.yml
scope: my_cluster # Имя нашего кластера
name: postgresql0 # Имя первой ноды
restapi: # Адреса первой ноды
listen: pg-master:8008
connect_address: pg-master:8008
```


```
zookeeper:
hosts:
- zoo:2181 # Адрес Zookeeper
bootstrap:
dcs:
ttl: 30
loop_wait: 10
retry_timeout: 10
maximum_lag_on_failover: 10485760
master_start_timeout: 300
synchronous_mode: true
postgresql:
use_pg_rewind: true
use_slots: true
parameters:
wal_level: replica
hot_standby: "on"
wal_keep_segments: 8
max_wal_senders: 10
max_replication_slots: 10
wal_log_hints: "on"
archive_mode: "always"
archive_timeout: 1800s
archive_command: mkdir -p /tmp/wal_archive && test ! -f /tmp/wal_archive/%f && cp %p /tmp/wal_archive/%f
pg_hba:
- host replication replicator 0.0.0.0/0 md5
- host all all 0.0.0.0/0 md5
postgresql:
listen: 0.0.0.0:5432
connect_address: pg-master:5432 # Адрес первой ноды
data_dir: /var/lib/postgresql/data/postgresql0 # Место хранения данных первой ноды
bin_dir: /usr/lib/postgresql/15/bin
pgpass: /tmp/pgpass0
authentication:
replication: # логопасс для репликаци, при желании можно поменять
username: replicator
password: rep-pass
superuser: # админский логопасс, при желании можно поменять (в том числе в файле compose)
username: postgres
password: postgres
parameters:
unix_socket_directories: '.'
watchdog:
mode: off
tags:
nofailover: false
noloadbalance: false
clonefrom: false
nosync: false
```

- 4. Деплоим. Проверяем в логах, что зукипер запустился, и что одна нода постгреса из двух стала лидером/овнером/мастером (есть вероятность, что вопреки названию это будет НЕ pg-master, это нормально!)

- Пример


po24-11-11 21:17:44,788 establishing a new patroni heartbeat connection to postgres

establishing a new patroni restapi connection to postgres

ocalhost:5432 - accepting connections

21:17:45,060 Lock owner: postgresqlo; I am postgresqll

Local timeline=1

received SIGHUP, reloading configuration files

conninfo" changed to "dbname=postgres user=replicator passfile=/tmp/pgpassd host=pg-master port=5432

24]

L0G: parameter

Smee prefer

channel_binding=pre

UTC [24] LOG: parameter

changed to

Reaped pid=43, exit status no action. I am (postgresqll), a secondary, and following a leader (postgresqle)

fetching timeline history file for timeline 2 from primary server

started streaming WAL from primary replication terminated by primary s End of WAL reached on tineline 1

on timeline 1

at

[42] FATAL: terminating walreceiver process due to administrator command [28] LOG: new target timeline is 2 [47] L0G: started streaming WAL from primary at 8/4800800 on timeline 2 [28] LOG: redo starts at 0/48008A0 Lock owner: postgresqlo; I am postgresqll Local timeline=2 1sn=0/4000258 primary_tineline=2 no action. I am (postgresqll), a secondary, and following a leader (postgresqle) no action. I am (postgresqll), a secondary, and following a leader (postgresqle) no action. I am (postgresqll), a secondary, and following a leader (postgresqle)


- 💡При обычном перезапуске композ-проекта, будет ли сбилден заново образ? А если предварительно отредактировать файлы postgresX.yml? А если содержимое самого Dockerfile? Почему?

## Часть 2. Проверяем репликацию

- 1. Берем ЛЮБОЙ постгрес клиент (голый psql, pgAdmin, DBeaver, …) и подключаемся к обеим нодам постгреса:

- dbname/username/password = postgres (либо свой вариант, если меняли в конфигах/композе)

- host/port = pg-master:5433 и pg-slave:5434

- Пример

- 2. Из двух подключений выбираем pg-master (только если, оно является Лидером этого кластера). Создаем таблицу с ЛЮБОЙ структурой и записываем в нее ЛЮБЫЕ данные


- 3. Заходим в подключение pg-slave и наблюдаем магию: во второй базе данных автоматически создалась такая же таблица с такими же данными

- 4. В подключении pg-slave пробуем провести какую-нибудь операцию на редактирование. Например, попытаемся вставить новые данные в таблицу, или вовсе удалить ее. Получим отказ, т.к. эта нода работает в режиме slave/readonly


## Часть 3. Делаем среднего роста высокую доступность

- 1. Для балансировки трафика нам нужен специальное ПО, собственно балансировщик. Например, HAProxy — добавляем его в docker-compose.yml : [URL 🔗](https://www.haproxy.org/)

```
...
haproxy:
image: haproxy:3.0
container_name: postgres_entrypoint # Это будет адрес подключения к БД, можно выбрать любой
ports:
- 5432:5432 # Это будет порт подключения к БД, можно выбрать любой
- 7000:7000
depends_on: # Не забываем убедиться, что сначала все корректно поднялось
- pg-master
- pg-slave
- zoo
volumes:
- ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg
...
```

- 2. Не забываем создать упомянутый выше haproxy.cfg со следующим содержимым:

```
global
maxconn 100
defaults
log global
mode tcp
retries 3
timeout client 30m
timeout connect 4s
timeout server 30m
timeout check 5s
listen stats
mode http
bind *:7000
stats enable
stats uri /
listen postgres
bind *:5432 # Выбранный порт из docker-compose.yml
option httpchk
http-check expect status 200 # Описываем нашу проверку доступности (в данном случае обычный HTTP-пинг)
default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
server postgresql_pg_master_5432 pg-master:5432 maxconn 100 check port 8008 # Адрес первой ноды постгреса
server postgresql_pg_slave_5432 pg-slave:5432 maxconn 100 check port 8008 # Адрес второй ноды постгреса
```

- 3. Перезапускаем проект, проверяем что:

- Обе ноды корректно поднялись и распределили между собой роли мастера и слейва (аналогично Пункту 4 Части 1)


- Зукипер подцепился к кластеру без ошибок (аналогично Пункту 4 Части 1)

- Хапрокси поднялась без ошибок

- Пример

- 4. Аналогично Пункту 1 Части 2, подключаемся к “новой” базе данных, в качестве адреса используя имя контейнера с HAProxy. Проверяем, что подключение успешное - по умолчанию оно всегда будет редиректить трафик на мастер-ноду

## Задание

💡За выполнение выделенных желтым цветом заданий, лаба засчитывается автоматом без ответов на доп.вопросы выше!

- Любым способом выключаем доступ до ноды, которая сейчас является мастером (например, через docker stop ). Некоторое время ждем, после этого анализируем логи и так же пытаемся считать/записать что-то в БД через entrypoint подключение. Затем необходимо расписать, получилось или нет, а так же объяснить, что в итоге произошло после принудительного выключения мастера (со скриншотами)

## ЛИБО

- Улучшить лабораторную, настроив кластер так, чтобы после “возвращения” второй ноды в кластер она автоматически получала данные, которые были записаны в ее отсутствие

## ЛИБО

- Сделать лабораторную на другом стеке (оставить patroni, но заменить zookeper и haproxy на что-то аналогичное)

## Отчетность

Отчет с ходом работы (аналогичный тексту текущей лабораторной) и скриншотами, а так же ответы на вопросы. Можно в документе (Word, PDF, etc) или в git репозитории
