---
tags:
  - devops
  - git
  - gitlab
  - ментор
блок: Git / GitLab
---

# 🦊 Git / GitLab

---

## 📚 Материалы

### Git

- [Введение в Git (GitHub / GitLab…)](https://youtu.be/EeARyFrZsnU?si=Yfk4ioZs0T7AADGD)
- [Всё о гите — ADV-IT](https://www.youtube.com/playlist?list=PLg5SS_4L6LYstwxTEOU05E0URTHnbtA0l) — уроки **2, 4–6, 8–9, 11–14**
  > [!note] Уроки сняты на GitHub, но сильных различий с GitLab нет. Только Pull Request (урок 13) в GitLab называется Merge Request.
- [Learn Git Branching](https://learngitbranching.js.org/) — тут можно попрактиковаться с каждой командой
- [Merge vs Rebase](https://youtu.be/d5rvy5XPyzk?si=k0GiAihJg0NmJyEH)
- [Merge conflict (конфликт)](https://youtu.be/WeWxh8IanXI?si=GlxW1xrzqQr18NnH)
- [git cherry-pick](https://youtu.be/GZgswRhTHK8?si=IKNJTozVedguDT-N)

### GitLab

**1) Мне будет полезно, если вы сами найдёте на YouTube видео по запросу:**

```
ВЕСЬ GITLAB С НУЛЯ ЗА 20 МИНУТ
```

▶️ **[Весь GitLab с нуля за 20 минут](https://youtu.be/3qFZcR0h_LU?si=U4ZEe1t2rgkbd0nS)** — повторять всё за автором

> [!note] Ошибку ВЕРИФИКАЦИИ я обсуждаю в видео позже!

> [!tip]- 💡 Если всё равно возникают проблемы с авторизацией в GitLab и не получается дойти до репозитория
> 1. **Можете зайти на наш GitLab-сервер**
> 	- http://176.12.71.231
> 	- [keklab.lol](https://keklab.lol/users/sign_in)
>
> 	Регистрируетесь и скидываете свой логин и почту (с которой регистрировались) в чат с ментором, ментор апрувит (подтверждает), создаёте свой проект и учитесь дальше.
> 2. **onlinesim.io / smshubs.net** — можно купить польский номер для подтверждения за 25 ₽
> 3. **Попросить знакомого** зарегать аккаунт за вас и потом передать доступ
> 4. **Развернуть свой GitLab.** К примеру: сам сервак бесплатный от cloud.ru + 150 ₽ в месяц за IP-адрес

### Тесты, линтинг, окружения

> [!note] Unit-тесты мы сами не пишем, их пишут разработчики — нам нужно только вставить команду в job.

- [Unit Test](https://youtu.be/-PB5c-pB30k?si=Oow3njj3DZsKbCIx)
- [Линтинг](https://thecode.media/linter/)
- SonarQube (больше для общего понимания): [статья 1](https://habr.com/ru/companies/simbirsoft/articles/937148/) · [статья 2](https://habr.com/ru/companies/skillfactory/articles/890526/)
- [Окружения test/stage(dev)/prod](https://habr.com/ru/articles/926122/) — разберись только в разнице между ними, больше практически нигде не используется
  > [!note] Под окружением может подразумеваться что угодно: «*test*-окружение» может обозначать и 1 сервер для тестирования, и несколько серверов, образующих k8s-кластер (об этом позже).

### Вторая часть GitLab

- [Видео: вторая часть GitLab](https://www.youtube.com/watch?v=4dPZXW0UaI4)
- [GitHub: файл для видео с тестами](https://github.com/beveelindevops/KekOps_Beveelin/blob/main/GitLab_lessons/2.lesson/test.py)

---

## 💫 Домашка

> [!warning] Частые ошибки собраны в самом низу — раздел [[#❌ Частые ошибки]]

### Задание

Нужно создать для приложения разработчика пайплайн, который развернёт его приложение в Docker на сервере. (Тестовое окружение условно — это может быть ваш сервер.)

> [!quote] Разработчик написал в Jira
> Привет, выведи моё приложение в test-окружение, вот код index.html

*(Вместо «Hello, from something» вставьте свой текст.)*

`index.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Test Frontend</title>
  <style>
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      font-family: Arial, sans-serif;
      background-color: #f0f0f0;
    }
    h1 {
      font-size: 2rem;
    }
  </style>
</head>
<body>
  <h1>Hello, from something <span id="name"></span></h1>
  <script>
    document.getElementById("name").innerText = "{{NAME}}";
  </script>
</body>
</html>
```

> [!important] Делаем отдельный репозиторий под домашку, а не тот же, в котором повторяли за видео! Либо удалите всё, что делали в той репе, и начните с нуля.

> [!tip] 💡 Ошибку ВЕРИФИКАЦИИ я обсуждал в видео!

### 1) Создать GitLab-репозиторий

- [ ] Не забываем прокинуть в репозиторий GitLab наш публичный SSH-ключ — это позволит подключаться к репозиторию по SSH без постоянного ввода логина и пароля при `git pull`
- [ ] Заходим в репозиторий, создаём ветку `feature/<любое название>` от ветки `master` (обычно вписывается номер задачи, например `feature/65231`)
- [ ] Создаём в новой ветке файлик с любым названием

### 2) На нашей машине

- [ ] Спулить свою ветку с файликом
- [ ] Создать такую иерархию (директория стянутого репозитория):

```
├─ Dockerfile
├─ .gitlab-ci.yml
├─ src/
│    └─ index.html
  ├─ rules/
│   └─ rules.yml
|___test-scan/
       └─test.yml
       └─scan.yml
```

### 3) Собираем Dockerfile

- [ ] Подобрать подходящий образ с nginx
- [ ] Установить переменную окружения `NAME` по умолчанию
- [ ] Скопировать наш index в `/usr/share/nginx/html/`
- [ ] Подменить переменные окружения в HTML: `RUN sed -i "s/{{NAME}}/${NAME}/g" /usr/share/nginx/html/index.html`
- [ ] Показать, что используется порт 80
- [ ] `CMD ["nginx", "-g", "daemon off;"]`

> [!success] Структуру создал, Dockerfile создал. Осталось разобраться с YAML-файлами:

### 4) Написать pipeline с 4 stages

| Stage | Что делает | Runner |
|---|---|---|
| **build** | Сборка образа | Dind (Docker in Docker) |
| **test** | Симуляция теста | На выбор: shell / dind |
| **scan** | Скан через Trivy или SonarQube — *рекомендую SonarQube, он считается более значимым* | На выбор: shell / dind |
| **deploy** | Развёртывание | Shell |

> [!note] Dind Runner
> Для Dind надо зарегистрировать Dind Runner. Регистрируем раннер через **sudo!** `sudo gitlab-runner register`
>
> В job Build отключить сертификат, прописав:
> ```yaml
> image: docker:28.2.2
>   services:
>     - name: docker:28.2.2-dind
>       alias: thedockerhost
>   variables:
>     DOCKER_TLS_CERTDIR: ""
> ```
> *Ошибка 2 часто выпадает именно тут!*

**Требования к пайплайну:**

- [ ] В `.gitlab-ci.yml` расписаны только **build** и **deploy**, а **test** и **scan** — в отдельной директории и подключены в основной `.gitlab-ci.yml`
- [ ] **Stage test** (в нашей домашке это симуляция):
	- на этапе build создать файл с любым содержимым — например, `data.txt`: `echo "KekOps hello" > data.txt`
	- перенести его в test (надо удостовериться, что это именно тот же файл)
	- на этапе test дописать в этот файл любую строчку, например `"text"`, и вывести всё содержимое файла
- [ ] **Stage scan**: используем Trivy для скана образа, триггер — только на уровень **Critical**
	- [Статья про Trivy](https://habr.com/ru/companies/swordfish_security/articles/822705/) — сильно не углубляемся, главное суть
	- или скан через SonarQube по желанию
- [ ] **Условия запуска** (прописать в `rules/rules.yml` и потом прикрепить к нужным jobs):
	1. job **test** отрабатывает, если есть переменная `TEST=YES` (независимо от регистра)
	2. job **scan** запускается отдельно, если `DEPLOY=YES` **И(!) ветка `main`**
- [ ] После деплоя контейнера через пайплайн убедиться, что приложение развёрнуто. Потом заменить в репе переменную в Dockerfile или текст в `index.html`, чтобы при повторном запуске пайплайна развернулся новый контейнер и сайт был уже с новым текстом

> [!important] Обязательно
> - **Используем `extends` в пайплайнах, чтобы избежать дублирования кода!**
> - **Свой pipeline не удалять! Он понадобится дальше!**
> - **На сервере выведите `docker images` и оцените их вес. Чтобы дальше не иметь проблем с местом, удалите их через `docker prune`**
> - ну и меньше минуты тоже

### 📤 Сдача домашки

Домашку показать через выдачу доступа пользователю в GitLab:

| Ваш ментор | Кому выдать доступ |
|---|---|
| @azfrost12 (Егор) | @akvelion |
| @MentorMaksim (Максим) | @Maksim-mentor (если GitLab не наш — lfernatos@gmail.com) |
| @onikdam1 (Вова) | onikdam@gmail.com — на внешний GitLab и на наш |
| @beveelin (Тимофей) | @tivatutin |

[Как добавить пользователя в репозиторий](https://youtu.be/VRY4GdB6ofU?si=aFt21Cu-7nPcq8a4)

- [ ] Убедиться, что проект публичный
- [ ] Сделать merge request своих изменений (не мержа его при этом)
- [ ] Проверить, всё ли правильно сделано — так, как это сделал бы ваш тимлид, получив ссылку на ваш MR
- [ ] Если всё окей — мержите в ветку `main`. Смотрите, чтобы запустились все 4 jobs
- [ ] Скинуть ссылку на репозиторий из ветки `main`

> [!important] 💡 ПЕРЕД ОТПРАВКОЙ ПЕРЕЧИТАТЬ ЗАДАНИЕ!
> 1. Мержите ваш merge request
> 2. Скидываете ментору ссылку на ваш репозиторий с веткой main
> 3. *Если ментор считает, что задание выполнено успешно, — учим вопросы и переходим к блоку Databases*

---

## ❌ Частые ошибки

> [!bug] 1. `"<любой файл>" - file not found`
> Либо нужного файла нет в нужном месте, либо в конце названия этого файла есть пробел — уберите его.

> [!bug] 2. `ERROR: error during connect: Head "http://docker:2375/_ping": dial tcp: lookup docker on 192.168.43.2:53: no such host`
> Убедись, что есть `/etc/gitlab-runner/config.toml`. Если нет — перекинь конфиг из `~/.gitlab-runner/config.toml` и проверь `privileged = true`.

---

## ❓ Вопросы

→ [[Git GitLab — вопросы]]
