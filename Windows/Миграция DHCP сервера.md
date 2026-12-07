
### I. Переносим DHCP scope с настоящего DHCP Сервера

> netsh dhcp server export C:\dhcp_backup.dat all

После переносим на будущий сервер, например, с помощью SEDS

### II. Настраиваем будущий DHCP Сервер

#### 1)Настраиваем статический IP-адрес

Пул свободных можно определить с помощью

> for /L %i in (1,1,254) do ping -n 1 -w 50 192.168.X.%i | find "TTL"

Нашел свободный ...1.51 

[![image.png](http://192.168.2.239/uploads/images/gallery/2026-05/scaled-1680-/Hitimage.png)](http://192.168.2.239/uploads/images/gallery/2026-05/Hitimage.png)

#### 2) Вгоняем сервер в домен

> Add-Computer -DomainName "mkto.info" -Credential "mkto\admin" -Restart

#### 3) Авторизовываемся от имени доменного админа

> Start-Proccess powershell -Credential "mkto\admin" -Verb RunAs

#### 4) Авторизовываем DHCP в AD

##### 4.1 Узнаем имя сервера

> hostname

##### 4.2 Авторизовываем 

Add-DhcpServerInDC -DnsName "hostname" -IPAddress 192.168.1.51

### III. Эскпортируем Scope

> netsh dhcp server import C:\dhcp_transfer\dhcp_backup.dat all

проверяем что подгрузилось

> Get-DhcpServerv4Scope

[![image.png](http://192.168.2.239/uploads/images/gallery/2026-05/scaled-1680-/iGKimage.png)](http://192.168.2.239/uploads/images/gallery/2026-05/iGKimage.png)

### IV. Отключаем основной DHCP

> net stop dhcpserver
> 
> sc config dhcpserver start= disabled

### V. Проверяем на клиентах, что новый сервер раздает IP

> ipconfig /release
> 
> ipconfig /renew
> 
> ipconfig /all

[![image.png](http://192.168.2.239/uploads/images/gallery/2026-05/scaled-1680-/bsFimage.png)](http://192.168.2.239/uploads/images/gallery/2026-05/bsFimage.png)

  

### Возможные проблемы

#### I. Не удалось инициализировать службы каталогов для домена

[![image.png](http://192.168.2.239/uploads/images/gallery/2026-05/scaled-1680-/xtnimage.png)](http://192.168.2.239/uploads/images/gallery/2026-05/xtnimage.png)

Сервер не в домене, см. II.2

#### II. Не удалось инициализировать службы каталогов для домена mkto.info

#### [![image.png](http://192.168.2.239/uploads/images/gallery/2026-05/scaled-1680-/k9bimage.png)](http://192.168.2.239/uploads/images/gallery/2026-05/k9bimage.png)

Необходимо залогиниться под администратором домена, см. II.3, если не получается через команду, то просто перелогинься пуск -> выход из системы -> пользователь: mkto\admin пароль: ******