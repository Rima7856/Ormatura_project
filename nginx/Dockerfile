FROM nginx:latest

RUN rm /etc/nginx/conf.d/default.conf

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY html ..Ormatura_Web

RUN mkdir -p /usr/share/nginx/html/.well-known/acme-challenge
