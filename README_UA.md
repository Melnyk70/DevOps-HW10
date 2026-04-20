# ДЗ 10. Introduction to Containerization

## Тема

Install and configure an Nginx container with a custom HTML page.

## Варіант виконання

Середовище: Ubuntu / WSL Ubuntu.
Інструмент: Podman.
Контейнер: Nginx (nginx:alpine).
Режим: rootless.

## 1\. Встановлення Podman

```bash
sudo apt-get update
sudo apt-get install -y podman
podman --version
```

## 2\. Підготовка каталогу проекту

```bash
mkdir -p \~/podman-nginx
cd \~/podman-nginx
```

## 3\. Файл index.html

```html
<!DOCTYPE html>
<html lang="uk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>HW10 Podman Nginx</title>
</head>
<body>
  <h1>Hello from Podman!</h1>
  <p>Running Nginx without a daemon.</p>
  <p>DevOps Basic - Homework 10</p>
</body>
</html>
```

## 4\. Запуск контейнера з локальним HTML

Для Ubuntu/WSL без SELinux :

```bash
podman run -d \\
  --name nginx-podman \\
  -p 8080:80 \\
  -v "$PWD/index.html:/usr/share/nginx/html/index.html:ro" \\
  docker.io/library/nginx:alpine
```

## 5\. Перевірка роботи

```bash
podman ps
curl http://localhost:8080
```

У відповіді відображається сторінка `Hello from Podman!`

## 6\. Базові команди Podman

```bash
podman ps -a
podman images
podman logs nginx-podman
podman stop nginx-podman
podman rm nginx-podman
```

## 7\. Через Containerfile

### Containerfile

```Dockerfile
FROM docker.io/library/nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

### Збірка образу

```bash
podman build -t my-podman-site .
```

### Запуск власного образу

```bash
podman run -d --name nginx-prod -p 8081:80 my-podman-site
curl http://localhost:8081
```

## 8\. Rootless Podman

Podman за замовчуванням може працювати без `sudo`.
Для rootless-режиму у цій роботі достатньо:

* не використовувати `sudo` для `podman run`
* використовувати порт вище 1024 (`8080:80`)

## 9\. Збереження роботи контейнера після logout

```bash
sudo loginctl enable-linger $USER
loginctl show-user $USER --property=Linger
```

Очікуване значення:

```text
Linger=yes
```

## 10\. Генерація systemd unit

```bash
podman generate systemd --name nginx-podman --files
```

Це створює unit-файл для запуску контейнера як сервісу.

## 11. Очищення після перевірки

```bash
podman stop nginx-podman nginx-prod
podman rm nginx-podman nginx-prod
podman rmi my-podman-site docker.io/library/nginx:alpine
```

