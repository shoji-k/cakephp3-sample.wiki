```yml
version: '2'
services:
  web:
    image: shojik/php
    ports:
      - "50080:80"
    volumes:
      - ./src:/var/www/html
      - ./php.ini:/usr/local/etc/php/php.ini
    depends_on:
      - db
  db:
    image: shojik/mysql
    volumes:
      - ./initdb:/docker-entrypoint-initdb.d
      - ./datastore/mysql:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=password
      - MYSQL_DATABASE=cake_cms
      - MYSQL_USER=user
      - MYSQL_PASSWORD=password
```