# Nginx + Docker Auto-Deploy PipeLine

![Auto Deploy Site](https://github.com)

Учебный DevOps-проект: автоматическая сборка Docker-контейнера с кастомной конфигурацией веб-сервера Nginx, проверка healthcheck-эндпоинта и непрерывный деплой (CI/CD) через GitHub Actions.

## Стек технологий
-**Web Server:** Nginx ('nginx.conf' с маршрутизацией и '/health' эндпоинтом)
-**Containerization:** Docker ('nginx:alpine')
-**CI/CD:** GitHub Actions (автосборка образа, HTTP-тестирование через 'curl', деплой)
-**Environment:** Linux (Ubuntu WSL) + SSH
