FROM ghcr.io/openconext/openconext-basecontainers/php82-apache2:latest

COPY --from=composer:2   /usr/bin/composer /usr/bin/composer
COPY --from=node:20-slim /usr/local/bin /usr/local/bin
COPY --from=node:20-slim /opt /opt
COPY --from=node:20-slim /usr/local/lib/node_modules /usr/local/lib/node_modules

ENV DEBIAN_FRONTEND=noninteractive
RUN \
    apt-get update && \
    apt-get -y install \
        git \
        unzip \
        vim \
        zip  \
    && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt /var/log/alternatives.log /var/log/apt /var/log/dpkg.log
RUN npm install -g yarn --force

# install and enable xdebug
RUN pecl install -f xdebug && docker-php-ext-enable xdebug && rm -rf /tmp/pear
COPY ./conf/xdebug.ini /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini

RUN mkdir -p /var/www/html/public

RUN rm -rf /etc/apache2/sites-enabled/*
COPY ./conf/appconf.conf /etc/apache2/sites-enabled/
