Важная мысль: после установки patroni мы больше не управляем postgresql сами. Patroni запускает и останавливает базу, пишет postgresql.conf и pg_hba_conf, настраивает репликацию. Ручную реплику, он заменит своей, это нормально.
patroni - демон на питоне, который становится хозяином на каждом сервере локального postgres. Основа зачем он и что делает: управляет жизненным циклом постгрес, пишет конфиг под свою локальную машину, общается с etcd, в случае отказа одного из узла меняет роль.
etcd - распределенное хранилище ключ значение, хранит в себе критические важные службы: кто лидер бд, какая конфигурация, общее состояния кластера и тд
лидерство у etcd и patroni раные реплицируется вообще все
если мы ставим etcd + patroni серверов etcd должно быть нечетное (3>)
потому что, если у нас 2 etcd + patroni + postgres = упал 1 такой сервер, окей, 2 перехватил все норм
но если пропала связь между ними, каждый подумает, что 2 умер, и каждый начнет записывать себе данные, объединить эти данные корректно невозможно, единственный вариант откатывать 1 из них, но это значит терять данные

**etcd** — распределённое хранилище. Хранит ключ «кто лидер» и гарантирует, что лидер всегда один. Сам ничего не делает, только хранит и арбитрирует. Про Postgres ничего не знает.
**Patroni** — демон на каждом сервере Postgres. Управляет своим Postgres (запуск, конфиг, репликация), а через etcd решает, кто мастер. При падении мастера сам делает promote реплики.

Коротко: **etcd — арбитр, Patroni — исполнитель.**
Схема
 node1 — 10.0.0.1, node2 — 10.0.0.2, node3 — 10.0.0.3:
![[Pasted image 20261103120100.png]]

1) Скачиваем и настраиваем etcd
sudo apt install etcd
sudo nano /etc/default/etcd
```
ETCD_NAME="node1"
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_LISTEN_PEER_URLS="http://10.0.0.1:2380"
ETCD_LISTEN_CLIENT_URLS="http://10.0.0.1:2379,http://127.0.0.1:2379"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://10.0.0.1:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://10.0.0.1:2379"
ETCD_INITIAL_CLUSTER="etcd1=http://10.0.0.1:2380,etcd2=http://10.0.0.2:2380,etcd3=http://10.0.0.3:2380"
ETCD_INITIAL_CLUSTER_STATE="new"
ETCD_INITIAL_CLUSTER_TOKEN="pg-cluster"
```
sudo systemctl enable --now etcd
проверяем что кластер собрался
etcdctl member list (если старый питон ETCDCTL_API=3 etcdctl member list)
etcdctl endpoint health --cluster (ETCDCTL_API=3 etcdctl endpoint health)

тут может возникнуть проблема, что один из кластеров подцепился не до конца(2379 порта нет)
![[Pasted image 20261105002052.png]]
решение:
на проблемной ноде:
sudo systemctl stop etcd
sudo rm -rf /var/lib/etcd/*
меняем конф файл ETCD_INITIAL_CLUSTER_STATE="existing"
sudo systemctl start etcd

2) Установка постгрес/patroni
sudo apt install postgresql
создаем юзера rep_user для реплики на мейне, задаем пароль постгрес, даем права реплике на таблицу
create role rep_user with replication login password '123';
grant select on sample_table to rep_user;
ALTER USER postgres WITH PASSWORD 'ваш_новый_пароль';
sudo systemctl stop postgresql
sudo systemctl disable postgresql
sudo apt install patroni
patroni --version

3) конфигурация патрони
меняем везде название ноды и айпишники + сверяем версию постгрес

scope: pg-cluster
namespace: /service/
name: node1

restapi:
  listen: 10.0.2.3:8008
  connect_address: 10.0.2.3:8008

etcd3:
  hosts: 10.0.2.3:2379,10.0.2.15:2379,10.0.2.4:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica          # logical, если нужна логическая репликация
        hot_standby: "on"
        max_wal_senders: 10
        max_replication_slots: 10
        wal_log_hints: "on"

postgresql:
  listen: 10.0.2.3,127.0.0.1:5432
  connect_address: 10.0.2.3:5432
  data_dir: /var/lib/postgresql/18/main
  config_dir: /etc/postgresql/18/main
  bin_dir: /usr/lib/postgresql/18/bin
  pgpass: /var/lib/postgresql/.pgpass_patroni
  authentication:
    superuser:
      username: postgres
      password: СуперПароль
    replication:
      username: rep_user
      password: РеплПароль
  parameters:
    unix_socket_directories: /var/run/postgresql
    stats_temp_directory: pg_stat_tmp
  pg_hba:
    - local   all          all                       peer
    - host    all          postgres   127.0.0.1/32   scram-sha-256
    - host    replication  rep_user   127.0.0.1/32   scram-sha-256
    - host    all          postgres   10.0.2.0/24    scram-sha-256
    - host    replication  rep_user   10.0.2.0/24    scram-sha-256
    - host    all          all        10.0.2.0/24    scram-sha-256

tags:
  nofailover: false
  noloadbalance: false

!!!!!! на репликах удалить локальный кластер
sudo mv /var/lib/postgresql/14/main /var/lib/postgresql/14/main.old

4) создаем systemd юнита для патрони(по моему это необязательно, перепроверить)
sudo nano /etc/systemd/system/patroni.service
```
[Unit]
Description=Patroni - PostgreSQL HA
After=syslog.target network.target etcd.service

[Service]
Type=simple
User=postgres
Group=postgres
ExecStart=/usr/local/patroni /etc/patroni/config.yml
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
TimeoutSec=30
Restart=no

[Install]
WantedBy=multi-user.target
```
sudo systemctl daemon-reload
sudo systemctl enable --now patroni

проверяем
```
patronictl -c /etc/patroni/config.yml list
sudo journalctl -u patroni -f
```