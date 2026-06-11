# ДЗ3: Основы оркестрации — MicroK8s + Nginx
Вдовиченко Даниил

## Окружение
- ОС: Ubuntu 26.04 LTS
- Среда: VirtualBox VM (NAT, IP 10.0.2.15)

## Часть 1. Развёртывание MicroK8s

### microk8s status --wait-ready
<img width="1232" height="533" alt="image" src="https://github.com/user-attachments/assets/703c2c5c-db30-489a-afaa-2045abad2f45" />


### microk8s kubectl get nodes
<img width="479" height="74" alt="image" src="https://github.com/user-attachments/assets/8df2833d-bf0e-48b0-ab21-09087666df72" />

## Часть 2. Деплой Nginx

### microk8s kubectl -n dz5 get pods,svc
<img width="750" height="124" alt="image" src="https://github.com/user-attachments/assets/241636c2-ae03-4c78-9151-dbfe15d7cabb" />

### curl http://10.0.2.15:30080
<img width="705" height="554" alt="image" src="https://github.com/user-attachments/assets/15498aef-bce3-4b63-b72c-1612c85ec30d" />

