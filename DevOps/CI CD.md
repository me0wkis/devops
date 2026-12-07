PR - pull request (запрос на слияние)
CI - интеграция
При каждом пуше ранер гоняет тесты. Если тесты красные, пуш блокируется и разработчик видит проблему сразу, а не когда сломанный код уже в проде
CI - настолько хорош, насколько хорошо написаны тесты
CD - доставка
После успешных тестов - автоматический деплой: пуш образа в registry, ssh на прод-сервере и docker compose pull && up -d 

workflow - это раннер, проверки кода, часть CI
Пример workflow
name: Test CI          # имя, видно в интерфейсе
on: [push]              # триггер — когда запускать

jobs:                    # можно несколько jobs, выполняются параллельно по умолчанию
  hello:
    runs-on: ubuntu-latest   # какой образ/label раннера использовать
    steps:                    # выполняются последовательно внутри job
      - uses: actions/checkout@v4   # готовое переиспользуемое действие
      - run: echo "hi"               # произвольная shell-команда

Тригерры: когда вообще запускается CI
on:
  push:
    branches: [main, develop]     # только на эти ветки
  pull_request:                    # при создании/обновлении PR
  schedule:
    - cron: '0 3 * * *'             # раз в день по расписанию (ночные прогоны)
  workflow_dispatch:                # ручной запуск кнопкой в интерфейсе

Матрицы - тестируем сразну на нескольких версиях
jobs:
  test:
    strategy:
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - run: pip install -r requirements.txt
      - run: pytest

Кэширование - ускорение пайплайна
- uses: actions/cache@v4
  with:
    path: ~/.cache/pip
    key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}