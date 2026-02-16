FROM mysql:8.0

COPY master.cnf /etc/mysql/conf.d/
COPY master.sql /docker-entrypoint-initdb.d/

ENV MYSQL_ROOT_PASSWORD=rootpass \
    MYSQL_DATABASE=test_db \
    MYSQL_USER=app_user \
    MYSQL_PASSWORD=app_pass

EXPOSE 3306
