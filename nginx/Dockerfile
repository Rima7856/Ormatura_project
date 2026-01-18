FROM nginx:latest

RUN rm /etc/nginx/conf.d/default.conf

COPY nginx.conf /etc/nginx/conf.d/default.conf

RUN mkdir -p /etc/letsencrypt/live/ormatura.ru && \
    mkdir -p /usr/share/nginx/html

RUN ls -l /etc/nginx/conf.d/
