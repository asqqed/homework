## Описание проекта

Проект представляет собой веб-приложение для работы с базой данных MongoDB, развернутое в кластере Kubernetes.

## Компоненты

- **MongoDB** - кластерная база данных для хранения данных
- **Mongo Express** - веб-интерфейс для управления MongoDB
- **NodePort Service** - публикация веб-приложения без использования Ingress
- **emptyDir Volume** - временное хранилище для данных MongoDB

## Структура проекта

Все манифесты Kubernetes находятся в директории `deploy/`:

- `mongodb-deployment.yml` - Deployment для MongoDB с emptyDir volume
- `mongodb-service.yml` - Service типа ClusterIP для доступа к MongoDB
- `webapp-deployment.yml` - Deployment для веб-приложения (Mongo Express)
- `webapp-service.yml` - Service типа NodePort для публикации веб-приложения

## Развертывание

Для развертывания всего проекта выполните команду:

```bash
kubectl apply -f deploy/
```

## Доступ к приложению

После развертывания веб-приложение будет доступно через NodePort на порту **30100**.

### Доступ извне кластера (через NodePort)

NodePort делает порт доступным на всех нодах кластера. Для доступа извне кластера:

1. Узнайте IP-адрес любой ноды кластера:
```bash
kubectl get nodes -o wide
```

2. Используйте IP-адрес ноды и порт 30100:
```
http://<node-ip>:30100
```

### Альтернативный способ доступа (kubectl port-forward)

Можно использовать port-forward:

```bash
kubectl port-forward service/webapp 8081:8081
```

После этого приложение будет доступно по адресу:
```
http://localhost:8081
```

### Учетные данные для входа в Mongo Express:
- **Username:** admin
- **Password:** admin123

### Учетные данные MongoDB:
- **Username:** admin
- **Password:** password123

## Проверка статуса

Проверить статус подов:
```bash
kubectl get pods
```

Проверить распределение подов по нодам:
```bash
kubectl get pods -o wide
```

Проверить сервисы:
```bash
kubectl get services
```

Проверить ноды кластера:
```bash
kubectl get nodes
```

## Особенности

- MongoDB использует emptyDir volume для хранения данных (данные будут потеряны при перезапуске пода)
- Веб-приложение публикуется через NodePort без использования Ingress
- Используется кластерная база данных MongoDB
