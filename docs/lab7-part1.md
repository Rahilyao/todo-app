# Лабораторная работа 7 (часть 1). ToDo backend в minikube

## Задание 1. Запуск minikube

![СКРИН 1](img/screen1.png)

**Сколько узлов в кластере?** Один узел (`minikube`).

**Компоненты control plane в kube-system:** kube-apiserver, etcd, kube-scheduler, kube-controller-manager.

## Задание 2. Pod без Deployment

![СКРИН 2](img/screen2.png)

**Появился ли Pod снова после удаления? Почему?** Нет. Pod был создан напрямую, без контроллера (Deployment/ReplicaSet), поэтому никто не следит за его количеством и не пересоздаёт его.

## Задание 3. Backend: Deployment + Service

Манифест: [k8s/backend.yaml](../k8s/backend.yaml).

![СКРИН 3](img/screen3.png)

![СКРИН 4](img/screen4.png)

## Задание 4. Самовосстановление

![СКРИН 5](img/screen5.png)

**Совпадает ли имя нового Pod со старым?** Нет, у Pod из Deployment в имени случайный суффикс.

**Кто создал новый Pod и почему? Чем отличается от задания 2?** Новый Pod создал ReplicaSet по поручению Deployment: он поддерживает заданное число реплик (2) и создаёт недостающие. В задании 2 контроллера не было, поэтому Pod не восстановился.
