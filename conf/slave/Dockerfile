FROM mysql:8.0

COPY slave.cnf /etc/mysql/conf.d/
COPY slave.sql /docker-entrypoint-initdb.d/

ENV MYSQL_ROOT_PASSWORD=rootpass \
    MYSQL_DATABASE=test_db

EXPOSE 3306
