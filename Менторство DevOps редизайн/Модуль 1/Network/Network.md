---
tags:
  - devops
  - network
  - ментор
блок: Network
---

# 🌐 Network

> [!info] Как проходить
> Можешь учить вопросы по Linux из группы и, пока их учишь, смотреть материалы по сетям.

---

## 📚 Материалы

### Основа

Темы, которые нужно знать:
- OSI
- TCP/UDP
- MAC / IP / port
- HTTP + TLS
- Коды ошибок
- Методы ответов
- DNS-записи
- Маршруты

▶️ [Всё про сети](https://youtu.be/a55ecIWIkVc?si=LU-NpnU8zrAVkZa5)

### Маска подсети

- [Делим сети на подсети](https://youtu.be/eKUQ0RPFO5M?si=ODl2s-xXHvj-5FWz)
- [Маска подсети](https://youtu.be/4L5-bIHiUr8?si=JGa5z8w1wzizGs8X)

### Протоколы / технологии

> [!warning] HTTP/HTTPS (TLS) — заучить! Самый популярный вопрос, на котором валятся!
> - [HTTP/HTTPS — что это?](https://youtu.be/C9T_7D12URI?si=IARnCSU6KunhhG6j)
> - [SSL и TLS — в чём разница?](https://youtu.be/OmlkEhRHRTA?si=1C3DZXSh2g1Z93VM)
> - Подробнее: [HTTPS — полное видео](https://www.youtube.com/watch?v=nsyLWDtWXk0)

| Тема | Ссылка |
|---|---|
| TCP / UDP | [Видео](https://youtu.be/yMSJKBQINAc?si=cfoBkudY-vBRxtss) |
| MAC-адрес | [Видео](https://youtu.be/C3Ma_QH_-_o?si=Sr2KeJFy4sNi7QYZ) |
| WebSocket | [Видео](https://youtu.be/19d4AXt3dSI?si=pK94AmJ9f7Hh18wC) |
| API | [Видео](https://youtu.be/fXa_2rllZTI?si=cMjEMFA3qxsnCraG) |
| Вебхуки (уведомления от сервера) — понять суть | [Видео](https://youtu.be/KhuZdeuF6kw?si=sZ4AezXOrjbsUroz) |
| SSH / Telnet | [Видео](https://youtu.be/HTlqTogeXoQ?si=dcW1wiG43DtVzg8g) |
| Как работает браузер | [Видео](https://youtu.be/Dn7hkeXnBsw?si=hrWZT3q1rrkZnP2N) |

**Статьи:**
- [Методы HTTP-запросов](https://developer.mozilla.org/ru/docs/Web/HTTP/Methods)
- [Коды HTTP-ответа 100/200/300/400/500](https://developer.mozilla.org/ru/docs/Web/HTTP/Status)

### Путь HTTP-запроса

| Тема | Ссылка |
|---|---|
| DHCP | [Видео](https://youtu.be/XPRYaGCkXJ8?si=iEEZB9kKp962yY1t) |
| NAT | [Видео](https://youtu.be/LqkIJc0rEfs?si=u_hc-6fmVQrY6LM3) |
| VLAN | [Видео](https://youtu.be/tbg1JiTRBSQ?si=nnU1KfUK_OxF0mbK) |
| DNS | [Видео](https://youtu.be/t2NMbSarXC4?si=tpEL1pewqjr1hrpg) |

🔁 [Просмотреть повторно](https://youtu.be/MjItfiOG0cs?si=QfGW9feqRyungscC)

### NGINX

- [NGINX](https://youtu.be/6Df5vJC-G8Q?si=XF4PVSGMxWwwx_FjEe)
- [Балансировка в nginx](https://habr.com/ru/companies/first/articles/6838c70/)
- [Как регистрируется домен и как подключить к нему nginx](https://youtu.be/hA8zY8TKaiw?si=DsQEYxq_g1aEUkCi)
- 🔦 [nmap](https://youtu.be/Kfirh8cC-JI?si=TpUKXVyNQ1_D_7ET)

> [!note] Доп. видео в целом про сеть
> [Видео про сеть](https://youtu.be/tRijLaXxSwU?si=l3Sw31LzGYOpBeXk)

---

## 💫 Домашка

> [!danger] Делать только ПОСЛЕ просмотра видеоматериалов!

> [!important] Что отправить на проверку
> - Фото сайта в браузере — в чат с ментором
> - 💫 Вывод странички в браузере

- [ ] **1.** Установите Nginx на сервер Linux
- [ ] **2.** По пути, где будет храниться наша страничка сайта — `cd clear` (или `/usr/share/nginx/html`), кладём код ниже. *Замените «It works» на что-то своё*

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, instial-scale=1.0">
    <title>It works</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            font-family: Arial, sans-serif;
            font-size: 2em;
        }
    </style>
</head>
<body>да
    It's working!
    ;
</body>
</html>
```

- [ ] **3.** Идём в конфиг-файл Nginx — `/etc/nginx/nginx.conf` — и настраиваем его: *допишите конфигурацию*.

> [!warning] ОБЯЗАТЕЛЬНО уберите из nginx.conf всё лишнее, кроме кода ниже, иначе не заработает

```nginx
events {
        worker_connections 768;
}

http {
  server {
    listen <Что-то>
    server_name localhost;

      location / {
        root /usr/<Что-то>;
        index <Что-то>;
    }
  }
}
```

- [ ] **4.** Проверяем конфигурацию: `sudo nginx -t`
- [ ] **5.** Перезапускаем nginx: `sudo systemctl reload nginx`
- [ ] **6.** Переходим в браузере на `localhost:80` — выдаёт ли он нашу HTML-страничку, которую мы поместили по пути `/var/www/html/index.html` (или `/usr/share/nginx/html`)? Фото сайта — в чат с ментором на проверку
- [ ] **7.** «Курлануть» (`curl`) свою страничку
- [ ] **8.** Вывести, какое приложение занимает 80-й порт на вашем сервере
- [ ] **9.** Выполнить задания по ссылке на отработку. Доску трогать (изменять/портить) не надо — её только читать!
	- [Доска с заданиями (Holst)](https://app.holst.so/share/b/f0b4df76-5149-4279-a6d7-c6f34) — `1ae15f9`

---

## 🧩 Практика траблшутинга

- [SadServers — сценарии Linux/Bash](https://sadservers.com/scenarios/topic/linux-bash)
- [OverTheWire — Bandit](https://overthewire.org/wargames/bandit/bandit0.html) — в левом верхнем углу указано, к какому серверу подключаться и решать

> [!note] Заниматься ими только после того, как назначили встречу по вопросам

---

## 📞 После домашки — созвон с ментором

> [!important] Сразу после домашки договариваетесь со своим ментором о созвоне с проверкой Linux и сетей
> Следующие блоки будут проверять уже другие менторы.
> - **Не раньше чем через 3 дня, чтобы успеть подготовиться!**
> - [Сами вопросы и важные правила по их сдаче](https://t.me/c/2272125871/19/29)
> - **Сразу отпишитесь в чат с ментором, как поставите с ним встречу!**

> [!tip] ☕ Пока готовишься
> - Посмотреть под чай [это видео](https://youtu.be/tRijLaXxSwU?si=PV8Nmxv3Pz0HVHM5) — с 00:00 по 26:25, дальше подробности не обязательны
> - Можно повторить вопросы по [этому видео](https://youtu.be/6tZG2Rx64WY?si=_y8bUQCkelyE4jjo), но это не самые главные вопросы 🙂

---

## ❓ Вопросы

→ [[Network — вопросы]]

---

![[Network мем.png]]
