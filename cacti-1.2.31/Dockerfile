FROM debian:12

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    apache2 php php-cli php-mysql php-gd php-curl php-xml \
    php-mbstring php-intl php-ldap php-snmp php-zip php-bcmath \
    php-gmp rrdtool snmp cron git unzip curl procps \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html
RUN rm -f /var/www/html/index.html
COPY cacti/ /var/www/html/

RUN chown -R www-data:www-data /var/www/html
RUN a2enmod rewrite
RUN for f in /etc/php/8.2/apache2/php.ini /etc/php/8.2/cli/php.ini; do \
      sed -i -e 's/^memory_limit.*/memory_limit = 512M/' \
             -e 's/^max_execution_time.*/max_execution_time = 60/' \
             -e 's/^;\?date.timezone.*/date.timezone = UTC/' "$f"; \
    done
EXPOSE 80
CMD ["apachectl", "-D", "FOREGROUND"]
