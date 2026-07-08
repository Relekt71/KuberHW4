
## Задание 1: Настройка Service (ClusterIP и NodePort)

### Манифесты

#### deployment-multi-container.yaml

    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: multi-container-app
    spec:
    replicas: 3
    selector:
        matchLabels:
        app: multi-app
    template:
        metadata:
        labels:
            app: multi-app
        spec:
        containers:
            - name: nginx
            image: nginx:latest
            ports:
                - containerPort: 80
            - name: multitool
            image: wbitt/network-multitool
            ports:
                - containerPort: 8080
            env:
                - name: HTTP_PORT
                value: "8080"

#### service-clusterip.yaml

    apiVersion: v1
    kind: Service
    metadata:
    name: multi-clusterip-service
    spec:
    type: ClusterIP
    selector:
        app: multi-app
    ports:
        - name: nginx-port
        protocol: TCP
        port: 9001
        targetPort: 80
        - name: multitool-port
        protocol: TCP
        port: 9002
        targetPort: 8080

#### service-nodeport.yaml

    apiVersion: v1
    kind: Service
    metadata:
    name: nginx-nodeport-service
    spec:
    type: NodePort
    selector:
        app: multi-app
    ports:
        - name: nginx-port
        protocol: TCP
        port: 80
        targetPort: 80
        nodePort: 30080

### Проверка работоспособности

## 1. Проверка подов

    kubectl get pods

Скриншот 1: Вывод команды kubectl get pods (все поды в статусе Running)
<img width="604" height="159" alt="изображение" src="https://github.com/user-attachments/assets/5961c05b-d1b1-4ce0-bead-67f781f1f4a3" />

## 2. Проверка ClusterIP (nginx)

    kubectl run test-pod --image=wbitt/network-multitool --rm -it --restart=Never -- sh -c "curl -s -o /dev/null -w 'Status: %{http_code}\n' multi-clusterip-service:9001"

Скриншот 2: Вывод команды проверки ClusterIP (nginx) - ожидается Status: 
<img width="928" height="142" alt="изображение" src="https://github.com/user-attachments/assets/56094566-19e8-4123-9074-11d4d7662ae8" />

## 3. Проверка ClusterIP (multitool)

    kubectl run test-pod --image=wbitt/network-multitool --rm -it --restart=Never -- sh -c "curl -s multi-clusterip-service:9002 | head -n 3"

Скриншот 3: Вывод команды проверки ClusterIP (multitool) - ожидается информация о multitool
<img width="941" height="162" alt="изображение" src="https://github.com/user-attachments/assets/a0a4dfbd-6488-455b-a42f-e3a401e58dc8" />

## 4. Проверка NodePort

    curl -s -o /dev/null -w "Status: %{http_code}\n" $(minikube ip):30080

Скриншот 4: Вывод команды проверки NodePort - ожидается Status: 200
<img width="937" height="43" alt="изображение" src="https://github.com/user-attachments/assets/bc127af7-9bcb-4dd2-aecc-ec0845f0b0c6" />

## 5. Проверка NodePort через браузер

Откройте браузер и перейдите по адресу:

    http://<IP_МИНИКУБЕ>:30080

Скриншот 5: Страница nginx в браузере
<img width="752" height="343" alt="изображение" src="https://github.com/user-attachments/assets/dea421e8-80b2-4bf8-a76a-7c9805436c9a" />

## Задание 2: Настройка Ingress

### Манифесты

#### deployment-frontend.yaml

    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: frontend-deployment
    spec:
    replicas: 2
    selector:
        matchLabels:
        app: frontend
    template:
        metadata:
        labels:
            app: frontend
        spec:
        containers:
            - name: nginx
            image: nginx:latest
            ports:
                - containerPort: 80

#### deployment-backend.yaml

    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: backend-deployment
    spec:
    replicas: 2
    selector:
        matchLabels:
        app: backend
    template:
        metadata:
        labels:
            app: backend
        spec:
        containers:
            - name: multitool
            image: wbitt/network-multitool
            ports:
                - containerPort: 8080
            env:
                - name: HTTP_PORT
                value: "8080"

#### service-frontend.yaml

    apiVersion: v1
    kind: Service
    metadata:
    name: frontend-service
    spec:
    selector:
        app: frontend
    ports:
        - protocol: TCP
        port: 80
        targetPort: 80
    type: ClusterIP

#### service-backend.yaml


    apiVersion: v1
    kind: Service
    metadata:
    name: backend-service
    spec:
    selector:
        app: backend
    ports:
        - protocol: TCP
        port: 80
        targetPort: 8080
    type: ClusterIP

#### ingress.yaml

    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
    name: example-ingress
    annotations:
        nginx.ingress.kubernetes.io/rewrite-target: /
    spec:
    rules:
        - http:
            paths:
            - path: /
                pathType: Prefix
                backend:
                service:
                    name: frontend-service
                    port:
                    number: 80
            - path: /api
                pathType: Prefix
                backend:
                service:
                    name: backend-service
                    port:
                    number: 80

### Проверка работоспособности

## 6. Проверка Ingress Controller

    kubectl get pods -n ingress-nginx

Скриншот 6: Вывод команды kubectl get pods -n ingress-nginx (Ingress Controller в статусе Running)
<img width="648" height="95" alt="изображение" src="https://github.com/user-attachments/assets/b606aca1-5226-426d-bde1-99626665d9c7" />

## 7. Проверка записи в /etc/hosts

    cat /etc/hosts | grep example.com

Скриншот 7: Вывод команды cat /etc/hosts | grep example.com (должна быть запись с IP Minikube)
<img width="632" height="48" alt="изображение" src="https://github.com/user-attachments/assets/c2905f78-bac6-4656-bc06-7c784541c84c" />

## 8. Проверка Ingress (путь /)

    curl -s -o /dev/null -w "Status: %{http_code}\n" http://example.com/

Скриншот 8: Вывод команды проверки Ingress (/) - ожидается Status: 200
<img width="925" height="47" alt="изображение" src="https://github.com/user-attachments/assets/1ec0050e-f0a6-4bd0-90d9-6119c6c7813f" />

## 9. Проверка Ingress (путь /api)

    curl -s -o /dev/null -w "Status: %{http_code}\n" http://example.com/api

Скриншот 9: Вывод команды проверки Ingress (/api) - ожидается Status: 200
<img width="925" height="47" alt="изображение" src="https://github.com/user-attachments/assets/1444d4d0-52ad-45bd-adbe-e02b0bbee9a3" />
