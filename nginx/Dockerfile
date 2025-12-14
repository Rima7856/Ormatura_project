FROM nginx:latest

# Копируем конфиг
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Опционально: создаём папку для сертификатов, чтобы контейнер не падал при отсутствии
RUN mkdir -p /etc/letsencrypt/live/ormatura.ru
