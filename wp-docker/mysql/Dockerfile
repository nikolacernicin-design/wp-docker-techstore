FROM mysql:8.0
COPY my.cnf /etc/mysql/conf.d/my-custom.cnf
HEALTHCHECK --interval=10s --timeout=5s --retries=6 \
  CMD mysqladmin ping -h localhost -u root -p$MYSQL_ROOT_PASSWORD || exit 1
