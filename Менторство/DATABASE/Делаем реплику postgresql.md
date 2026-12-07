Репликация на серверах СУБД PostgreSQL бывает двух видов: физическая и логическая. Она простая и потребляет меньше ресурсов(просто побайтовое копирование с одного сервера на другой). Но требует одинаковые версии postgresql, ОС.
Логическая работает по принципу подписки. Мастер выступает в роли поставщика, который публикует изменения, происходящие в базе, а реплики, выступающие в роли подписчиков получают и применяют эти изменения у себя

физ репликация
1) устанавливаем на обе машина постгрес

на мейне машине:
2) редактируем конфиг /etc/postgresql/18/main/postgresql.conf
- archive_mode = on
- archive_command = 'cp %p /oracle/pg_data/archive/%f'
- wal_level = replica
- max_wal_senders = 10
- wal_keep_size = 1024
- listen_addresses = 'localhost, ip_мастера'
- hot_standby_feedback = on
- wal_keep_segments = 50
- wal_log_hints = on

3) редактируем /etc/postgresql/18/main/postgresql.conf (айпи реплики указываем)
![[Pasted image 20261103143936.png]]

4) создаем юзера 
create role rep_user with replication login password '123';
sudo systemctl restart postgresql

5) на реплике
- остановить postgres: sudo systemctl stop postgresql
- очистить каталог: sudo sh -c 'rm -rf /var/lib/postgresql/18/main/*'
- скопировать мастер: sudo -u postgres pg_basebackup -h ip_master -U rep_user -D /var/lib/postgresql/18/main -R -P
- запустить: sudo systemctl start postgresql

лог репликация
0) если уже репликация физ стоит сносим ее (если сразу лог то просто не добавляем)
SELECT pg_promote();                 -- реплика становится обычным независимым сервером
SELECT pg_is_in_recovery();          -- должно стать f
ALTER SYSTEM RESET primary_conninfo; -- убрать остаток настройки физической репликации
TRUNCATE samply_table;

1) на мастере
- в postgresql.conf: wal_level = logical
- в pga_hba.conf для лог репликации указывается имя базы а не replication: host  postgres  rep_user  10.0.2.15/32  scram-sha-256
- grant select on sample_table to rep_user;
- create publication sample for table sample_table;

2) на реплике 
- также создаем юзера и пустую таблицу которую будем реплицировать
- `create subscription sample
- `connection 'host=ip_main port=5432 user=rep_user password=123 dbname=postgres'
- `publication sample`
- `with (copy_data = true);`


отличие от физической:
- поддерживает разные версии ос архитектуры проца, версии постгрес
- на подписчике можно писать и создавать свои таблицы, это обычный сервер
- реплицируется только sample_table, а не весь кластер