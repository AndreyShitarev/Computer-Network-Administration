# Лабораторная работа № 1. Высокодоступный кластер PostgreSQL

**Цель работы:** развернуть два узла PostgreSQL и проверить, что произойдёт с чтением и записью данных при отключении ведущего узла.

## Подготовка Docker

Для запуска кластера используется Docker Desktop на Windows. Команда `docker` позволяет управлять контейнерами, Docker Engine запускает их, а Docker Compose используется, чтобы запустить  все сервисы лабораторной вместе.

Открываем Docker Desktop и ждём, пока запустится движок. Затем открываем cmd и по очереди вводим три команды.

```cmd
docker --version
docker compose version
docker info --format "Docker Engine {{.ServerVersion}} ({{.OSType}})"
```

Первые две команды показывают установленные версии инструментов. Третья обращается к работающему движку и запрашивает его версию и тип системы для контейнеров.

*Версии Docker, Compose и ответ Docker Engine*

![Docker Engine](images/01-docker-ready.png)

## Запуск двух узлов PostgreSQL

Запускаем две копии PostgreSQL в отдельных контейнерах. У каждого узла своя роль. Лидер принимает изменения, а реплика получает копию данных. Patroni управляет ролями узлов, а в ZooKeeper хранится информация о том, какой узел сейчас является лидером.

*Dockerfile для обоих узлов PostgreSQL*

```dockerfile
FROM postgres:15-bookworm

RUN apt-get update && apt-get install -y --no-install-recommends patroni python3-kazoo python3-psycopg2

COPY postgres0.yml postgres1.yml /

USER postgres
```

За основу берём образ PostgreSQL 15. Устанавливаем Patroni и библиотеки для его подключения к ZooKeeper и PostgreSQL. Копируем в образ настройки обоих узлов. При запуске каждого контейнера Patroni будет работать от пользователя postgres со своим файлом настроек.

*Настройки первого узла в postgres0.yml*

```yaml
scope: lab01
name: pg-master

restapi:
  listen: 0.0.0.0:8008
  connect_address: pg-master:8008

zookeeper:
  hosts: zoo:2181

bootstrap:
  dcs:
    synchronous_mode: true
  initdb:
    - encoding: UTF8
    - data-checksums
  pg_hba:
    - host replication replicator all scram-sha-256
    - host all all all scram-sha-256

postgresql:
  listen: 0.0.0.0:5432
  connect_address: pg-master:5432
  data_dir: /var/lib/postgresql/data/pgdata
  bin_dir: /usr/lib/postgresql/15/bin
  authentication:
    superuser:
      username: postgres
      password: postgres
    replication:
      username: replicator
      password: rep-pass
```

В поле `scope` указываем общее имя кластера, а в `name` имя узла. Через порт 8008 Patroni сообщает о состоянии узла. По адресу `zoo:2181` он подключается к ZooKeeper. При создании кластера включаем синхронную репликацию. Пока оба узла исправны и реплика подключена как синхронная, PostgreSQL ждёт от неё подтверждения записи. В разделе `postgresql` задаём порт базы, каталог данных и две учётные записи. Через `postgres` работаем с базой, а через `replicator` второй узел получает изменения.

*Настройки второго узла в postgres1.yml*

```yaml
scope: lab01
name: pg-slave

restapi:
  listen: 0.0.0.0:8008
  connect_address: pg-slave:8008

zookeeper:
  hosts: zoo:2181

bootstrap:
  dcs:
    synchronous_mode: true
  initdb:
    - encoding: UTF8
    - data-checksums
  pg_hba:
    - host replication replicator all scram-sha-256
    - host all all all scram-sha-256

postgresql:
  listen: 0.0.0.0:5432
  connect_address: pg-slave:5432
  data_dir: /var/lib/postgresql/data/pgdata
  bin_dir: /usr/lib/postgresql/15/bin
  authentication:
    superuser:
      username: postgres
      password: postgres
    replication:
      username: replicator
      password: rep-pass
```

Оставляем то же имя кластера и тот же адрес ZooKeeper. Меняем имя узла и адреса, по которым к нему будут обращаться другие сервисы. Путь к данным внутри контейнеров одинаковый, но для каждого узла подключаем отдельный том. Имена `pg-master` и `pg-slave` нужны для подключения. Фактические роли узнаем у Patroni.

*Сервисы кластера в docker-compose.yml*

```yaml
services:
  zoo:
    image: zookeeper:3.9

  pg-master:
    build: .
    command: patroni /postgres0.yml
    depends_on:
      - zoo
    expose:
      - "8008"
    ports:
      - "127.0.0.1:5433:5432"
    volumes:
      - pg-master-data:/var/lib/postgresql/data

  pg-slave:
    build: .
    command: patroni /postgres1.yml
    depends_on:
      - zoo
    expose:
      - "8008"
    ports:
      - "127.0.0.1:5434:5432"
    volumes:
      - pg-slave-data:/var/lib/postgresql/data

volumes:
  pg-master-data:
  pg-slave-data:
```

Описываем три сервиса. Для ZooKeeper берём готовый образ. Для двух узлов используем наш Dockerfile и указываем, с каким файлом настроек запускать Patroni. С компьютера к первому узлу можно подключиться через порт 5433, ко второму через 5434. Внутри обоих контейнеров PostgreSQL слушает на порту 5432.

Через `ports` публикуем порт на компьютере. Через `expose` обозначаем порт 8008 для связи между сервисами. Контейнеры в общей сети Compose могут обращаться друг к другу и без `expose`. Именованные тома сохраняют данные узлов при пересоздании контейнеров.

*Проверка конфигурации и запуск из папки Lab_1*

```cmd
docker compose config --quiet
docker compose up -d --build
```

Первая команда проверяет файл Compose. Проверка прошла успешно. Вторая команда собирает образы и запускает контейнеры в фоновом режиме.


*Проверка контейнеров и ролей узлов*

```cmd
docker compose ps
docker compose exec pg-master patronictl -c /postgres0.yml list
```

Командой `docker compose ps` проверяем, какие контейнеры проекта запущены. В столбце `STATUS` у обоих узлов PostgreSQL и ZooKeeper видим `Up 2 minutes`. Все три контейнера работают уже две минуты. В столбце `PORTS` видим, что с компьютера к `pg-master` можно подключиться через порт 5433, а к `pg-slave` через 5434.

*Состояние контейнеров PostgreSQL и ZooKeeper*

![Вывод docker compose ps для двух узлов PostgreSQL и ZooKeeper](images/02-containers.png)

Через `docker compose exec` запускаем команду `patronictl -c postgres0.yml list` внутри контейнера `pg-master`. Она читает настройки из файла `postgres0.yml` и показывает оба узла кластера. В столбцах `Role` и `State` видим, что `pg-master` работает как лидер (`Leader`, `running`). Узел `pg-slave` стал синхронной репликой (`Sync Standby`) и получает поток изменений от лидера (`streaming`). Оба значения `Lag` равны нулю. На момент проверки реплика получила и применила все изменения лидера.

*Роли двух узлов в кластере PostgreSQL*

![Вывод patronictl list с ролями лидера и синхронной реплики](images/03-cluster-roles.png)



## Проверка репликации

Проверяем, появится ли на реплике заказ, который записали на лидере. Для подключения используем psql, точнее клиент PostgreSQL, установленный в обоих контейнерах.

*Подключение к базе на лидере*

```cmd
docker compose exec pg-master psql -h localhost -U postgres -d postgres
```

Запускаем psql внутри контейнера `pg-master` и подключаемся к его базе `postgres` под пользователем `postgres`. После ввода пароля появляется `postgres=#`. Теперь можно вводить SQL-запросы.

*Создание таблицы и запись заказа на лидере*

```sql
CREATE TABLE lab_orders (id integer PRIMARY KEY, item text NOT NULL);
INSERT INTO lab_orders VALUES (1, 'Keyboard');
SELECT * FROM lab_orders;
```

Создаём таблицу с двумя столбцами. В `id` храним уникальный номер заказа, а в `item` название товара. Добавляем один заказ. В ответ PostgreSQL выводит `INSERT 0 1`, то есть добавлена одна строка. Запрос `SELECT` показывает заказ с номером 1 и товаром Keyboard.

*Заказ в таблице на лидере*

![На pg-master запрос SELECT возвращает заказ с номером 1](images/04-leader-order.png)

Внизу вывода видим `(1 row)` — в таблице на лидере один заказ. Сравним его номер и название товара с результатом на втором узле.

*Подключение к базе на реплике*

```cmd
docker compose exec pg-slave psql -h localhost -U postgres -d postgres
```

Выходим из первого сеанса psql командой `\q`. Из той же папки запускаем psql в контейнере `pg-slave`. Теперь запросы выполняются на втором узле.

*Чтение заказа и попытка записи на реплике*

```sql
SHOW transaction_read_only;
SELECT * FROM lab_orders;
INSERT INTO lab_orders VALUES (2, 'Mouse');
```

Первая команда выводит `on`, то есть соединение работает в режиме чтения. Во втором запросе видим ту же строку с номером 1 и товаром Keyboard. Мы добавили ее только на лидере, значит, изменение дошло до реплики. При попытке добавить второй заказ получаем ошибку `cannot execute INSERT in a read-only transaction`. Реплика получает записи от лидера, а прямую запись через это подключение отклоняет.

*Заказ на реплике и отказ при попытке записи*

![На pg-slave виден заказ Keyboard, а INSERT завершается ошибкой read-only](images/05-replica-readonly.png)

На обоих узлах видим один и тот же заказ `1 | Keyboard`. Ошибка после `INSERT` показывает, что реплика отклонила запись и заказ `2 | Mouse` не появился.


## Подключение к лидеру через HAProxy

Раньше при подключении мы сами выбирали узел по порту. Теперь указываем один адрес, а HAProxy проверяет роли узлов и передаёт новое подключение текущему лидеру.

*Сервис HAProxy в docker-compose.yml*

```yaml
  haproxy:
    image: haproxy:3.0
    depends_on:
      - pg-master
      - pg-slave
    ports:
      - "127.0.0.1:5435:5432"
      - "127.0.0.1:7000:7000"
    volumes:
      - ./haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
```

Добавляем сервис в раздел `services`. Файл настроек подключаем к контейнеру в режиме чтения. На компьютере порт 5432 уже занят, поэтому для подключения к базе используем `127.0.0.1:5435`. Внутри контейнера HAProxy принимает это подключение на порту 5432. Через порт 7000 открываем страницу статистики.

*Настройки HAProxy в haproxy.cfg*

```haproxy
defaults
    mode tcp
    timeout connect 5s
    timeout client 30m
    timeout server 30m

listen postgres
    bind *:5432
    option httpchk GET /primary
    http-check expect status 200
    default-server inter 3s fall 3 rise 2 on-marked-down shutdown-sessions
    server pg-master pg-master:5432 check port 8008
    server pg-slave pg-slave:5432 check port 8008

listen stats
    bind *:7000
    mode http
    stats enable
    stats uri /
```

В разделе `postgres` указываем оба узла. Каждые три секунды HAProxy обращается к Patroni на порту 8008 и запрашивает `/primary`. Лидер отвечает кодом 200. Когда проверка проходит, HAProxy передаёт подключения к PostgreSQL на порт 5432 этого узла. Раздел `stats` включает страницу с результатами проверок.

*Запуск сервисов и проверка ролей из папки Lab_1*

```cmd
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose exec pg-master patronictl -c /postgres0.yml list
```

Все четыре контейнера получили статус `Up`. В таблице Patroni узел `pg-master` имеет роль `Leader`, а `pg-slave` `Sync Standby`. Открываем в браузере `http://127.0.0.1:7000/`. В разделе `postgres` видим `UP` у лидера и `DOWN` у реплики. Здесь `DOWN` означает, что реплика ответила кодом 503 на проверку роли лидера. Сама реплика работает и получает изменения.

*Результаты проверки узлов на странице HAProxy*

![Статусы узлов PostgreSQL на странице статистики HAProxy](images/06-haproxy-stats.png)

*Подключение через HAProxy из цмд*

```cmd
"C:\Program Files\PostgreSQL\18\bin\psql.exe" -h 127.0.0.1 -p 5435 -U postgres -d postgres
```

Запускаем клиент psql на компьютере и указываем общий порт 5435. После подключения проверяем роль узла и читаем заказ из предыдущего этапа.

*Проверка роли и чтение заказа через общий адрес*

```sql
SELECT pg_is_in_recovery() AS is_replica;
SHOW transaction_read_only;
SELECT * FROM lab_orders;
```

Первый запрос вернул `f` (false). Мы подключились к ведущему узлу. Вторая команда вернула `off` - режим «только чтение» выключен. Последний запрос вернул строку `1 | Keyboard`. Через общий адрес мы попали на лидера нашего кластера и прочитали ранее созданный заказ.

*Результаты запросов через HAProxy*

![Проверка роли узла и чтение заказа через HAProxy](images/07-haproxy-sql.png)



## Проверка кластера при отключении лидера

Перед проверкой в таблице заказов была одна строка: `1 | Keyboard`. Проверяем, сможем ли прочитать её и добавить новый заказ через тот же адрес HAProxy, если отключить ведущий узел.

*Проверка ролей и остановка текущего лидера*

```powershell
docker compose exec pg-master patronictl -c /postgres0.yml list
docker compose stop pg-master
docker compose exec pg-slave patronictl -c /postgres1.yml list
```

Перед остановкой роль `Leader` была у `pg-master`, а `pg-slave` был синхронной репликой. Останавливаем только контейнер лидера и запрашиваем состояние кластера через оставшийся узел. В таблице видим `pg-slave` в роли `Leader` и состоянии `running`.

*Проверка переключения по журналам Patroni и HAProxy*

```powershell
docker compose logs pg-slave | Select-String 'promoted self to leader'
docker compose logs haproxy | Select-String 'pg-slave is UP|pg-master is DOWN' | Select-Object -Last 2
```

В журнале Patroni видим сообщение `promoted self to leader`: узел `pg-slave` получил роль лидера. В журнале HAProxy проверка этого узла прошла с кодом 200, а прежний лидер перестал отвечать. Подключение во время переключения зависло. После обновления статусов заново подключаемся через прежний адрес.

*Смена лидера по журналам Patroni и HAProxy*

![Журналы Patroni и HAProxy при переходе роли лидера к pg-slave](images/08-failover-logs.png)

*Подключение через HAProxy после отключения pg-master*

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -h 127.0.0.1 -p 5435 -U postgres -d postgres
```

Оставляем тот же адрес и порт, что и на этапе 4. Пока прежний лидер выключен, проверяем режим работы нового узла, читаем старый заказ и добавляем второй.

*Чтение и запись через общий адрес*

```sql
SHOW transaction_read_only;
SELECT * FROM lab_orders ORDER BY id;
INSERT INTO lab_orders VALUES (2, 'Mouse');
SELECT * FROM lab_orders ORDER BY id;
```

Первая команда вернула `off`. При чтении видим прежний заказ `1 | Keyboard`. На команду записи PostgreSQL ответил `INSERT 0 1`, а повторный запрос вернул уже две строки: `1 | Keyboard` и `2 | Mouse`. Значит, после переподключения через HAProxy база сохранила прежние данные и принимала новые записи.

*Заказы на новом лидере через HAProxy*

![Заказы Keyboard и Mouse при подключении через HAProxy после смены лидера](images/09-orders-after-failover.png)

*Возвращение остановленного узла и проверка данных*

```powershell
docker compose start pg-master
docker compose exec pg-slave patronictl -c /postgres1.yml list
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -h 127.0.0.1 -p 5433 -U postgres -d postgres -c "SELECT pg_is_in_recovery() AS is_replica;" -c "SELECT * FROM lab_orders ORDER BY id;"
```

После запуска `pg-master` вернулся в роли `Sync Standby` и состоянии `streaming`. Лидером остался `pg-slave`. Через порт 5433 подключаемся напрямую к вернувшемуся узлу. Запрос вернул `t`: это реплика. В её таблице есть и заказ Mouse, записанный во время остановки. В момент проверки отставание реплики составляло 0.

*Роли узлов после восстановления и заказы на вернувшейся реплике*

![Роли узлов и оба заказа на вернувшейся реплике pg-master](images/10-rejoined-replica.png)

