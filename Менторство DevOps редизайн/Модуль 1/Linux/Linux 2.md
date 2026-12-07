---
tags:
  - devops
  - linux
  - ментор
блок: Linux 2
---

# 🐧 Linux 2

> [!tip]- ⌨️ Опционально: шорткаты для работы в терминале
> [Видео про шорткаты](https://youtu.be/olDETlc1Ahc?si=A1MIh) для оптимизации работы с Linux — с позитивным автором.
>
> | Сочетание | Действие |
> |---|---|
> | `Ctrl + W` (читать как «дабл ю») | Удалить слово целиком |
> | `Ctrl + L` | Очистить экран |
> | `Ctrl + A` / `Ctrl + E` | Перейти в начало / конец строки |

---

## 📚 Материалы

> [!important] [Запуск Linux](https://youtu.be/eBqMWeVVzXE?si=GR0t9X3Zh-z0nnFI) — важно для собеседования

1. [Файловая система](https://www.youtube.com/watch?si=EL-4IeazXrOPgnKw&v=WOeZ-Tt3IkY&feature=youtu.be)
2. Пробегаемся по [файловой системе proc в Linux](https://losst.pro/fajlovaya-sistema-proc-v-linux) и [Ext4 vs XFS](https://losst.pro/obzor-ext4-vs-btrfs-vs-xfs)
3. [Файловый дескриптор](https://timeweb.com/ru/blog/authors/sergej-pochekutov/articles/chto-takoe-faylovyy-deskriptor-prostymi-slovami/) — исчерпывающая статья про FD
4. su, visudo, sudo (видео можно ускорять): [видео 1](https://youtu.be/dKaDTeNAm8k?si=OynuOsx6W61aoSNF) · [видео 1 (дубль)](https://youtu.be/dKaDTeNAm8k?si=OynuOsx6W61aoSNF) · [видео 2](https://youtu.be/dMZ35y61GI4?si=ts5Slx5pWFVEUrtZ)
5. [Структура каталогов и монтирование дисков](https://www.youtube.com/watch?v=j7iKs5xiujM)
6. [Cron](https://www.youtube.com/watch?si=cAwdzJuh8x5eNCoM&v=ynK_9Q7tkVk&feature=youtu.be)
7. [systemd](https://www.youtube.com/watch?si=XOF70KdhHmZ2vqUy&v=1NYNJUR59FE&feature=youtu.be) (также [кратко понять суть](https://youtu.be/JmVjL2jbk5E?si=gZH9LqT-b_gvegVP))
8. [Логирование](https://www.youtube.com/watch?si=LStFJMMt8cdTWOlk&v=p7BNIBFsgPM&feature=youtu.be)
9. Ядро Linux: понять разницу между User Space и Kernel Space и как они взаимодействуют — [статья](https://qinet.ru/2023/03/1707/) (или [другая статья](https://younglinux.info/bash/kernellinux))
10. LVM — больше теоретически понять суть и 3 этапа создания: [видео 1](https://youtu.be/MnAv-SXUdig?si=xV_MDG9jxeBUfpaE) · [видео 2](https://youtu.be/6nB_W6qz2gg?si=qrFC0ozETSPDh-TW)
11. [Процессы](https://www.youtube.com/watch?si=OP5yiHRE_PRxMHCY&v=6-h6HtqPXNA&feature=youtu.be) (тайминг 0:00 – 4:00)
12. [Создание backup-скрипта + архивирование](https://www.youtube.com/watch?si=Ykifft8_gz3IezV5&v=vQUVsHwyRhg&feature=youtu.be)
13. [Swap](https://www.youtube.com/watch?si=hVXD5jajAPs1vN0u&v=4aRS6t2xsdM&feature=youtu.be)
14. [Утилита strace](https://youtu.be/8PCXptyOyRQ?si=NHuGSxuy95v37XWL)
15. [Load Average](https://youtu.be/_6PkYxsVvxI?si=paTyQbnJOh4cX5EV)
16. [Hard и soft links (ссылки)](https://youtu.be/32FUJlM-iuE?si=CH1Np2QXrWgThfgd)
17. [lsof](https://habr.com/ru/companies/ruvds/articles/337934/)
18. [Создание systemd-юнитов](https://youtu.be/-v3Ai8mjCuA?si=AHfS48uu47NlVSDL)

> [!note] Доп. контент для повторения
> [Видео для повторения](https://youtu.be/Hl82309UD1U?si=xFCehRXhLoYjvnWD)

---

## 💫 Домашка 2

> [!danger] Домашку не делать, пока не просмотрите материалы!

> [!important] Что отправить на проверку
> Результат/ответ задачи **1.5** надо скинуть ментору в чат 🙂

### Задание 1.3

- [ ] Создаём файл с названием `DiskSpace`, одной командой переносим в него статистику дискового пространства нашего сервера
- [ ] Создаём файл с названием `CPU`, одной командой переносим в него статистику CPU нашего сервера
- [ ] То же самое с RAM и swap
- [ ] Выводим содержимое ВСЕХ файлов одной командой
- [ ] Создаём файл `Stat` и переносим туда вывод со всех файлов
- [ ] Переименовываем файлы: `CPU` → `LSCPU`, `RAM` → `FREE`, `DiskSpace` → `DF`

### Задание 1.4

- [ ] Выведите текущий каталог и создайте папку `project`. Перейдите в неё
- [ ] В каталоге `project` создайте файл `file1.txt`, подпапку `dir1` и скрытый файл `.hidden.txt` в `dir1`
- [ ] Откройте `file1.txt` в vim, добавьте текст `"Hello, Linux!"` и сохраните
- [ ] Скопируйте `file1.txt` в `dir1/file2.txt`, затем объедините содержимое этих файлов в новый файл `all.txt` в каталоге `project`
	- [ ] Добавьте ещё 20 любых строк в `all.txt`
- [ ] Выведите первые 10 строк и последние 5 строк файла `all.txt`, а также выведите только слово `Hello` из `all.txt`
- [ ] Одной строчкой найдите (увидьте) `.hidden.txt`
- [ ] Одной командой найдите, какой процесс использует порт 80, и перенесите вывод в `.hidden.txt` (пришлось браузер запустить)

### Задание 1.5 — сдаётся ментору

- [ ] Создать `test_script.sh` с содержимым:

```bash
#!/bin/bash
echo "Hello, strace!"
touch example_file
cat /etc/os-release > example_file
grep NAME example_file
rm example_file
```

- [ ] Сделать скрипт исполняемым
- [ ] Проанализировать скрипт через strace: `strace -o strace_output.txt ./test_script.sh`
- [ ] Открыть `strace_output.txt`, в который мы записали вывод strace, и проверить, что всё записалось

> [!question] Вопрос для ответа ментору
> **Какой системный вызов используется для открытия файла?**
>
> - А прописал ли ты внутри bash-скрипта `#!/bin/bash`?
> - **Ответ `execve` — неверный!**

---

## ❓ Вопросы

→ [[Linux — вопросы]]
