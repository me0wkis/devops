0 Настраиваем статический IP.
![[Pasted image 20260608105519.png]]
I. Обновляем систему, устанавливаем утилиты
 # `apt update && apt upgrade -y`
`apt install -y curl wget git htop nano ufw fail2ban`

II. Настраиваем ssh-ключи
 # `# на локальной машине`яё
 `ssh-keygen -t ed25519` 
 `ssh-copy-id -p 2222 name@your_server_ip`

III. Настройка ssh
 # `# sudo nano /etc/ssh/sshd_config`
 `Port 2222 # меняем стандартный порт`
 `PermitRootLogin no # запрещаем вход под рут`
 `PasswordAuthentication no # отключаем вход по паролю`
 `PubkeyAuthentication yes # включаем вход по ключу`
 `MaxAuthTries 3 # максимальное кол-во неудачных попыток входа`
 `ClientAliveInterval 300 # сервер раз в 5 минут проверяет активное ли соединение с клиентом`
 `ClientAliveCountMax 2 # определяем кол-во попыток, если 2 раза ответа не пришло, соединение закрывается`

IV. Настройка файрвола
`sudo ufw default deny incoming # запрещаем входящие соединения`
`sudo ufw default allow outgoing # разрешаем исходящие соединения`
`sudo ufw default 2222/tcp # ssh`
`sudo ufw default 80/tcp # http`
`sudo ufw default 443/tcp # https`
`sudo ufw default 53/tcp # dns`

V. Настройка fail2ban
fail2ban - утилита, следящая за логами. банит айпишники с неадекватным поведением(защита от брутфорса)
 # `# sudo nano /etc/fail2ban/jail.local`
`[Default]`
`bantime = 3600 # время бана`
`findtime = 600 # время наблюдения`
`maxretry = 5 # кол-во ошибок перед баном`
`backend = systemd # назначаем источником логов systemd journal`

`[sshd]`
`enabled = true` 
`port = 2222`
`filter = sshd`
`logpath = /var/log/auth.log # откуда читаем логи`
`maxretry = 3`
`bantime = 3600`

запуск сервиса 
`sudo systemctl enable fail2ban`
`sudo systemctl start fail2ban`

VI. Мониторинг и логирование
sudo apt install -y logwatch unattended-upgrades
logwatch - утилита, которая читает логи и делает из них понятную сводку
unattended-upgrades - утилита для автоматического обновления системных пакетов влияющих на безопасность

`sudo dpkg-reconfigure unattended-upgrades # включаем утилиту`
`sudo nano /etc/apt/apt.conf.d/20auto-upgrades # добавляем строку`
`APT::Periodic::AutocleanInterval "7";`

Настраиваем время
`sudo timedatectl set-timezone Asia/Yekaterinburg`
`sudo timedatectl set-ntp true`