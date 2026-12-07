gitlab - веб-платформа, для совместной разработки и управления проектами (аналог гитхаба) но также поддерживает CI
пайплайн - автоматизированная последовательность стадий, которую запускает гитлаб не трогая код.  пишется в .gitlab-ci.yml
пайплайн состоит из: 
stages (стадии): этапы, идущие строго по порядку. следующая стадия начинается только если предыдущие закончились успехом
jobs (задачи): действия внутри stages(запустить тесты создать образ)
runners (ранеры): машины или контейнеры, на которых джобы выполняются

типичный пайплайн

сделать из машины раннер:
sudo apt update && sudo apt install curl
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash

sudo apt-get install gitlab-runner
sudo systemctl enable --now gitlab-runner
sudo systemctl status gitlab-runner
sudo usermod -aG docker gitlab-runner

после через вебинтерфейс связываем раннер

есть 3 основных экзекьютора(среды выполнения)
shell - выполняется напрямую на сервере 
dind (docker in docker) - у нас поднимается контейнер с гитлаб раннером(докер) и в него устанавливается докер, идеально подходит для тестов
как сделать: при реге раннера выбираем докер после в конфиге меняем на
![[Pasted image 20261027140946.png]]
после sudo gitlab-runner restart
![[Pasted image 20261027141608.png]]
это в пайплайн

k8s pod - в поде куба

конфиг раннера хранится в /etc/gitlab-runner/config.toml
sudo gitlab-runner start # запуск как демона
gitlab-runner run # запуск в текущей сессии терминала



