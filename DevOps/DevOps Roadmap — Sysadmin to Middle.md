---
title: "DevOps Roadmap: Sysadmin + Security → Middle DevOps"
created: 2026-07-16
tags:
  - devops
  - roadmap
  - devsecops
  - career
status: in-progress
aliases:
  - DevOps дорожная карта
---

# 🗺️ DevOps Roadmap: Sysadmin + Security → Middle DevOps

> [!info] Стартовая позиция
> Linux, сети, Docker, Zabbix, Git (база), Windows-администрирование + курс по компьютерной безопасности.
> Реалистичный срок до уверенного джуна DevOps — **6–9 месяцев**, до middle — **1,5–2,5 года** при параллельной работе.

---

## 📅 Итоговый таймлайн

| Период | Фокус | Результат |
|---|---|---|
| Мес. 1–2 | Linux, Bash, Git, сети | Фундамент + первый репозиторий |
| Мес. 3–5 | Python, CI/CD, Docker глубоко | Пайплайн с деплоем + security-сканы |
| Мес. 6–9 | Terraform, AWS, Ansible, Prometheus | Полный IaC-проект → **отклики на Junior DevOps** |
| Мес. 10–15 | Kubernetes, Helm, GitOps + CKA | K8s-проект, первая работа в DevOps |
| Мес. 16–24+ | DevSecOps-контур, observability, CKS | Позиционирование Middle DevOps/DevSecOps |

---

## 🧱 Этап 0. Закрепление фундамента (1–2 месяца)

> [!tip] Цель
> Перевести «базовое понимание» в «уверенное владение». Это то, о чём спрашивают на каждом собеседовании.

### Приоритеты

- [ ] **Linux глубже**: systemd, процессы и сигналы, файловые дескрипторы, LVM, права/ACL, strace, анализ нагрузки (top/htop, iostat, vmstat), журналирование
- [ ] **Bash-скриптинг**: циклы, функции, обработка ошибок (`set -euo pipefail`), sed/awk/grep/jq
- [ ] **Сети на практике**: NAT, iptables/nftables, TLS-рукопожатие, HTTP/HTTPS изнутри, tcpdump, curl для отладки, реверс-прокси (Nginx)
- [ ] **Git всерьёз**: rebase interactive, cherry-pick, разрешение конфликтов, стратегии ветвления (trunk-based vs GitFlow), pull request workflow

### 🛠️ Пет-проект

- [ ] Набор bash-скриптов автоматизации рутинных задач сисадмина (бэкапы, ротация логов, health-checks) → Git-репозиторий с README
	- Первый экспонат портфолио, демонстрирует mindset автоматизации

---

## 🚀 Этап 1. Джун DevOps: CI/CD + скриптинг (2–3 месяца)

### Приоритеты

- [ ] **Python** — минимально достаточный уровень: API (requests), файлы, JSON/YAML, argparse, виртуальные окружения
	- Не нужно становиться разработчиком — нужно писать инструменты
- [ ] **CI/CD**: GitHub Actions **или** GitLab CI (один на выбор, второй подтянется за неделю)
	- Пайплайны: build → test → scan → deploy, кэширование, секреты, артефакты, матричные сборки
- [ ] **Docker углублённо**: multi-stage builds, слои и кэш, docker-compose, сети и volumes, оптимизация размера образов, non-root контейнеры
- [ ] **YAML/JSON свободно** — на них написано всё

### 🛠️ Пет-проект

- [ ] Веб-приложение (можно чужое с GitHub):
	- [ ] Dockerfile с multi-stage
	- [ ] docker-compose (приложение + БД + Nginx)
	- [ ] CI-пайплайн: линтинг → тесты → сборка образа → пуш в registry → автодеплой на VPS
	- [ ] 🔒 Security: Trivy (скан образа) + hadolint (линт Dockerfile) в пайплайне

---

## ☁️ Этап 2. IaC + облако + мониторинг (3–4 месяца)

### Приоритеты

- [ ] **Terraform** — главный инструмент IaC: providers, state (и remote state), modules, workspaces, `plan/apply/destroy`, импорт существующих ресурсов
- [ ] **AWS** (максимальный спрос в EU): EC2, VPC, S3, IAM (критично с security-бэкграундом), RDS, Route53, CloudWatch, ALB
	- Free tier хватит для обучения
- [ ] **Ansible**: playbooks, roles, inventory, Vault, идемпотентность
	- Сисадмину зайдёт легко — «твои руки, но кодом»
- [ ] **Prometheus + Grafana**: экспортеры, PromQL, alerting
	- Сравнение с Zabbix (pull vs push) — отличная тема на собеседовании

### 🛠️ Пет-проект

- [ ] Инфраструктура из этапа 1, но целиком кодом:
	- [ ] Terraform поднимает VPC + EC2 + S3
	- [ ] Ansible конфигурирует серверы
	- [ ] CI/CD деплоит приложение
	- [ ] Prometheus/Grafana мониторят
	- Один `terraform apply` — и всё работает

> [!success] Чекпоинт
> После этого этапа можно **активно откликаться на вакансии Junior DevOps**.

---

## ☸️ Этап 3. Kubernetes и путь к middle (4–6 месяцев)

### Приоритеты

- [ ] **Kubernetes** — водораздел между джуном и мидлом:
	- [ ] Pods, Deployments, Services, Ingress
	- [ ] ConfigMaps/Secrets, PV/PVC
	- [ ] RBAC, probes, requests/limits, HPA
	- Начать с k3s/kind/minikube → потом managed (EKS)
- [ ] **Helm**: чарты, values, релизы
- [ ] **GitOps**: ArgoCD или Flux — состояние кластера описано в Git
- [ ] **Observability полноценно**: логи (Loki или ELK), трейсинг (базово — OpenTelemetry), SLO/SLI как концепция
- [ ] **Terraform уровень 2**: модульная структура, CI для инфраструктуры, tflint/checkov

### 🛠️ Пет-проект

- [ ] Микросервисное приложение (2–3 сервиса) в Kubernetes:
	- [ ] Helm-чарты
	- [ ] ArgoCD для деплоя
	- [ ] Ingress с TLS (cert-manager + Let's Encrypt)
	- [ ] Мониторинг через kube-prometheus-stack
	- [ ] NetworkPolicies и RBAC настроены осознанно
	- [ ] Диаграмма архитектуры в README

---

## 🔒 Этап 4. DevSecOps — конкурентное преимущество (параллельно этапам 2–3)

> [!important] Позиционирование
> DevSecOps-инженеров мало, спрос растёт. Здесь ты обгоняешь типичного DevOps-джуна.

### Что учить и внедрять

- [ ] **Сканирование в пайплайне**: Trivy/Grype (образы и зависимости), Semgrep (SAST), Gitleaks (секреты в коде), checkov/tfsec (IaC)
- [ ] **Управление секретами**: HashiCorp Vault, AWS Secrets Manager, sealed-secrets/external-secrets в K8s
- [ ] **Hardening**: CIS Benchmarks для Linux/Docker/K8s, kube-bench, минимизация образов (distroless)
- [ ] **Policy as Code**: OPA/Gatekeeper или Kyverno в Kubernetes
- [ ] **Supply chain security**: подпись образов (cosign), SBOM — модная и малоконкурентная тема
- [ ] **IAM и least privilege** в облаке — знания из курса ложатся напрямую

### Как продавать на собеседованиях

> Не «я учился на безопасника», а: **«в каждом моём пайплайне есть security-гейты, я умею читать отчёты сканеров и отличать реальную уязвимость от шума, понимаю threat model инфраструктуры»**.
> Секция "Security" в README каждого репозитория.

### 🛠️ Пет-проект

- [ ] Проект из этапа 3 + полный DevSecOps-контур:
	- [ ] Сканеры в CI
	- [ ] Vault для секретов
	- [ ] Kyverno-политики (запрет privileged, обязательные limits)
	- [ ] kube-bench отчёт
	- [ ] cosign-подпись образов
	- Такой репозиторий выделит из 95% джунов

---

## 🎓 Сертификации и курсы

### Сертификаты (в порядке приоритета)

- [ ] **CKA** (Certified Kubernetes Administrator) — самый уважаемый практический сертификат, полностью hands-on → *этап 3*
- [ ] **AWS Solutions Architect – Associate** — лучший сигнал знания облака для HR → *этап 2*
- [ ] **HashiCorp Terraform Associate** — недорогой, быстрый, подтверждает IaC → *этап 2*
- [ ] **CKS** (Certified Kubernetes Security Specialist) — после CKA; в связке с security-бэкграундом → прямая заявка на DevSecOps-позиции
- [ ] LFCS / RHCSA — опционально, формально закрыть Linux

### Курсы, которые окупаются

- **KodeKloud** — лучшая практика по K8s/Terraform/Ansible с лабами
- **Mumshad Mannambeth** (Udemy) — CKA
- **Adrian Cantrill / Stephane Maarek** — AWS
- Бесплатное: официальная документация Kubernetes и Terraform, [roadmap.sh/devops](https://roadmap.sh/devops) как чек-лист

> [!warning] Помни
> Сертификаты — усилитель резюме, но не замена портфолио. **GitHub с живыми проектами > любой сертификат.**

---

## ⚠️ Типичные ошибки перехода sysadmin → DevOps

1. **ClickOps-мышление.** Привычка «зайти по SSH и поправить руками» — главный враг. Правило: любое изменение — через код и пайплайн. Сервер, который жалко пересоздать, — ошибка архитектуры (*pets vs cattle*)
2. **Изучение инструментов без понимания «зачем».** 20 технологий в резюме без понимания решаемых проблем разваливаются на первом же «а почему X, а не Y?»
3. **Игнорирование программирования.** «Я не разработчик» — тупиковая позиция. Без Python/Bash останешься оператором чужих инструментов
4. **Попытка выучить всё сразу.** Три облака, два оркестратора, пять CI-систем параллельно = ничего глубоко. Один стек до рабочего уровня, остальное — по аналогии
5. **Отсутствие публичного следа.** Опыт сисадмина «не виден» — конвертируй в репозитории, README, схемы. Пустой GitHub при переходе — почти гарантированный отказ
6. **Непонимание жизненного цикла разработки.** DevOps — про помощь разработчикам доставлять код: тесты, релизы, feature-флаги, rollback. Пообщайся с разработчиками на текущей работе
7. **Недооценка текущей позиции.** Лучший полигон — нынешняя работа: Ansible вместо ручной настройки, Prometheus рядом с Zabbix, автоматизация бэкапов через CI. Это опыт «в проде» и строчки в резюме

---

## 🎯 Главный принцип

> [!quote]
> Каждый этап заканчивается работающим проектом в GitHub, а security вплетается в каждый из них с первого дня — это и есть дифференциация на рынке.
