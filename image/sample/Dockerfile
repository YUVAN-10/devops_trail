FROM nginx:latest

RUN rm -rf /usr/share/nginx/html/*

COPY . /usr/share/nginx/html/

RUN chmod -R 755 /usr/share/nginx/html


# sudo docker build -t nginx_host:latest
# sudo docker run -d -p 8080:80 --name my_nginx_container nginx_host:latest