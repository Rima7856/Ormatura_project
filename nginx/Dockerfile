FROM nginx:latest

RUN rm /etc/nginx/conf.d/default.conf

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY ../Ormatura_project/Ormatura_Web /usr/share/nginx/html

RUN mkdir -p /usr/share/nginx/html/.well-known/acme-challenge
