# Docker

## Контейнеризация проекта

Проект полностью поддерживает запуск через Docker.

### Dockerfile (в корне проекта)

### Сборка и запуск

```bash
docker build -t happymeals .
docker run -p 33333:33333 -v $(pwd)/data:/data happymeals