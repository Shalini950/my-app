FROM ubuntu
MAINTAINER name shalini
LABEL this is my first app
EXPOSE 80
COPY ./usr/local/apache2/htdocs/
