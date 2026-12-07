helm - менеджер пакетов  в кубере 
решает три основные проблемы:
1) разные окружения = разные манифесты. поправили что то в stage и забыли в проде, потом поправили что то в test и забыли добавить в stage. В итоге окружения разъезжаются так, что баг появляется только в 1 конкретном окружении. Один чарт на все окружение, а отличие вынесены в отдельные файлы values
2) В кубе нет понятия приложение как единого целого с версией. Нельзя посмотреть, какая версия приложения сейчас установлена, соответственно нельзя откатить вообще все приложение целиком к прошлому состоянию, и нужно самому помнить, какие объекты к нему относятся. Helm вводит релиз
3) чужой софт: если нам нужно добавить ингресс контроллер или оператора для бд, нам нужно начать копировать 20-30 сторонних манифестов и надеяться, что их автор ничего не забыл в хелме это устанавливается 1 строчкой, тоже самое с обновлением
по сути все проблемы завязаны на том, что куберу нужен доп слой, который будет понимать и объединять компоненты в конкретное приложение
chart - пакет приложения для куба: набор шаблонов манифестов и настроек по умолчанию
values - настройки, которые Helm подставляет в шаблоны чарта
release - установка чарта в кластер под своим именем
ревизия - версия релиза, снимок его сотояния после каждого изменения
чарт - шаблон, values - настройка, релиз - результат

helm list - после установки покажет есть ли связь с кубером 
homebrew install helm - установка 
helm create openresty-art # создаем чарт приложения 

chart.yaml 
apiVersion: v2 
name: openresty-art # имя чарта 
description: My vision of openresty application # описание к чарту 
type: application # тип чарта приложение или библиотека 
version: 0.1.0 # версия чарта 
appVersion: "1.19.9.1-5-centos-rpm" # версия приложения внутри чарта 
kubeVersion: ">= 1.19.0" # работать будет только на версии куба >= 1.19

_helpers.tpl - вспомогательные шаблоны, которые переиспользуются в других шаблонах
Одни и те же фрагменты нужны почти в каждом манифесте: имя приложения, набор стандартных меток, селектор. Чтобы не копировать их в Deployment, Service, Ingress и т.д., их описывают один раз в helpers
-значит удаление лишних пробелов

добавляются так:
metadata:
: {{- include "myapp.labels" . }}

templates/NOTES.TXT - шаблон, который helm выводит в терминал после helm install и helm upgrade: подсказка юзеру, как подключиться к установленному приложению. где взять пароль и что делать дальше
в нем тоже работают values и хелперы
смотреть можно командой helm status app

то что там хранится по умолчанию
openrestly-art.name - имя чарта
openrestly-art.fullname - имя приложеня
openrestly-art.chart - имя чарта с версией
openrestly-art.labels - общий набор labels, для metadata
openrestly-art.selectorLabels - набор labels, для использования в селекторах
openrestly-art.serviceAccountName - имя serviceAccount

встроенные объекты help:
Release - описывает сам релиз 
Values - значения из файла values.yaml
Files - доступ к файлам в чарте (кроме файлов шаблонов) 
Capabilites - информация о кластере куба
Template - информация о текущем файла шаблона

annotations stakater - полезный, нужен для: когда мы меняем секреты или конфигмапы, деплоймент сам перезапустит поды
reloader.stakater.com/auto: "true"
configmap.reloader.stakater.com/reload: "openresty"

helm template app ./openresty-art --debug > app.yaml # заставляет helm преобразовать шаблоны и выдать на стандартный вывод итоговый набор манифестов.
helm template app ./openresty-art --set "application.reloader=true" --debug > app.yaml # можно переопределить значение
helm template app ./openresty-art -f my-values.yaml > app.yaml # для применения наших собственных значений (кастомных)

helm install app ./openresty-art --namespace app -f my-values.yaml # запустить приложение в кубере
helm uninstall app -n app # удалить сначала имя релиза после ns
helm list -n app # смотрим что получилось

with:
1) проверяет, что значение существует и не пустой (как if). если пусто, блок пропускается
2) меняет контекст: внутри блока точка . указывает уже не на весь корень, а на это значение

для ingress оставляем шаблон полностью 
если меняли имя для service то добавляем переменную в ingress 
в ingress.yaml
{{- $svcName := printf "%s-svc" (include "openresty-art.fullname".) -}}
и потом в имени сервиса добавить в имя сервиса $svcName

helm template app ./openresty-art/ -f my-values.yaml --set-file default=default.conf > app.yaml # так можно добавить конфиг в файле в переменную в хелм 

чтобы загрузить чарт на веб сервер(у нас гитхаб в примере):
создаем гитрепо пушим туда сам чарт
git init .
git add .
git commit -m "123"
git remote add origin url

создаем отдельную папку под зип + индекс
после завариваем весь чарт в архик
helm package openresty-art # создаем пакет чарта в зип формате
после добавляем к нему index
helm repo index . --url https://raw.githubusercontent.com/me0wkis/helm/main/charts

далее подключаем репо
helm repo add openresty-art https://raw.githubusercontent.com/me0wkis/helm/main/charts
helm repo update
helm repo list

subchart - чарт-зависимость внутри другого чарта, примерно как библиотека, подключенная к программе