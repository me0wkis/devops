---
tags:
  - devops
  - database
  - ментор
блок: DataBase
---

# 🗄 DataBase

---

## 📚 Материалы

> [!important] [Основное видео](https://www.youtube.com/watch?v=ApyFWo1Qimg) — запоминать тут каждое слово и каждый термин

**Текстом — какую СУБД выбрать и почему:**
- [Статья 1](https://habr.com/ru/articles/579248/)
- [Статья 2](https://habr.com/ru/articles/581492/)

### Подробнее в видеоформате

| Тема | Ссылка | Комментарий |
|---|---|---|
| SQL | [Что такое SQL](https://www.youtube.com/watch?v=bv5UqdWm-5k) | |
| SQL | [Пользователи, таблицы и т.д. в PostgreSQL](https://www.youtube.com/watch?v=BS0DSPmBBC0) | |
| NoSQL | [Видео](https://www.youtube.com/watch?v=IBzTDkYNB7I) | Merion Academy, 8 мин |
| Redis | [Видео](https://www.youtube.com/watch?v=LiJQl9b1msc) | Merion Academy, 9 мин |
| Keycloak | [Статья](https://slurm.io/blog/keycloak-chto-ehto-i-kak-rabotaet) | Текст |
| Шардирование и репликация БД | [Видео](https://www.youtube.com/watch?v=qdNlt8wR_84) | Listen IT, 9 мин |
| System Design | [Видео](https://youtu.be/wabfZC1ciNE?si=KxmV6TSV57K7COE6) | |

---

## 💫 Домашка

### 1) Репликация

Задача: развернуть 2 реплики (например, через VirtualBox) и настроить репликацию.

- [Видео](https://www.youtube.com/watch?v=klK4M4DKyTc) — да, видео без звука
- [Доп. гайд](https://habr.com/ru/companies/otus/articles/710956/)

> [!warning] Важно
> - Не забываем создать базу — в видео этого нет
> - Репликация — **логическая**
> - Таблицу на реплике надо создавать руками и ещё обязательно выдать права на схему и таблицу пользователю `rep_user`

```sql
CREATE TABLE sample_table (
id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    value INTEGER
);
```

- [ ] Развернуть 2 реплики и настроить логическую репликацию
- [ ] Позакидывать SQL-запросики
- [ ] **Прислать скрины двух реплик**

### 2) Patroni

Настроить auto failover на кластере PostgreSQL из прошлого задания.

- [Видео](https://www.youtube.com/watch?v=5dxKRm4IITM)

- [ ] К прошлому кластеру доразвернуть Patroni для auto failover
- [ ] Развернуть под него третью ноду (можно, например, снести прошлые 2 и создать 3 с нуля)
- [ ] Для теста отрубить master, посмотреть, как произойдёт переключение, и вернуть обратно

---

## ❓ Вопросы

> [!important] Запросить вопросы в ЛС, как сделаешь домашку

→ [[DataBase — вопросы]]
