
### I. Установка роли DNS на новом сервере(.1.51)

Install-WindowsFeature -Name DNS -IncludeManagementTools

### II. Разрешить передачу зон с мигрируемого сервера(ALFA)

dnscmd ALFA /zoneresetsecondaries mkto.info /securelist 192.168.1.51  
dnscmd ALFA /zoneresetsecondaries _msdcs.mkto.info /securelist 192.168.1.51  
dnscmd ALFA /zoneresetsecondaries 1.168.192.in-addr.arpa /securelist 192.168.1.51

### III. Создать вторичные зоны на новом сервере(.1.4=alfa)

Add-DnsServerSecondaryZone -Name "mkto.info" `  
    -ZoneFile "mkto.info.dns" `  
    -MasterServers 192.168.1.4

Add-DnsServerSecondaryZone -Name "_msdcs.mkto.info" `  
    -ZoneFile "_msdcs.mkto.info.dns" `  
    -MasterServers 192.168.1.4

Add-DnsServerSecondaryZone -Name "1.168.192.in-addr.arpa" `  
    -ZoneFile "1.168.192.in-addr.arpa.dns" `  
    -MasterServers 192.168.1.4

### IV. Синхронизация зон

Start-DnsServerZoneTransfer -Name "mkto.info" -FullTransfer  
Start-DnsServerZoneTransfer -Name "_msdcs.mkto.info" -FullTransfer  
Start-DnsServerZoneTransfer -Name "1.168.192.in-addr.arpa" -FullTransfer

Проверить, что зоны появились

Get-DnsServerZone | Select-Object ZoneName, ZoneType

### V. Переключить клиентов через DHCP

# Новый сервер первым, ALFA резервным  
Set-DhcpServerv4OptionValue -ScopeId 192.168.1.0 -OptionId 6 -Value 192.168.1.51,192.168.1.4

### VI. Проверка работоспособности

# DNS отвечает корректно  
nslookup mkto.info 192.168.1.51  
nslookup alfa.mkto.info 192.168.1.51

# SRV-записи AD на месте  
Resolve-DnsName -Type SRV _ldap._tcp.mkto.info -Server 192.168.1.51

# Здоровье DNS  
dcdiag /test:DNS /v

### VII. Отключить DNS на ALFA(после полной миграции и успешного прохождения всех проверок)

# Убедиться что никто не использует ALFA как DNS  
# Остановить и отключить службу  
Stop-Service DNS -Force  
Set-Service DNS -StartupType Disabled

# Убрать ALFA из DHCP опции  
Set-DhcpServerv4OptionValue -ScopeId 192.168.1.0 -OptionId 6 -Value 192.168.1.51

# Удалить роль DNS (опционально)  
Uninstall-WindowsFeature -Name DNS