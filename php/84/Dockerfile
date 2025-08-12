FROM php:8.4.11-fpm-bookworm

# Labels
LABEL raweb_enable="true"
LABEL raweb_app_php="8.4.11"
LABEL raweb_type="php"
LABEL raweb_version="8.4.11"
LABEL raweb_img="https://dt-cdn.net/hub/php.png"

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    net-tools \
    wget \
    curl \
    libssl-dev \
    libnss3 \
    nano \
    procps \
    nodejs \
    gcc \
    g++ \
    make \
    yarn && \
    rm -rf /var/lib/apt/lists/*

# Install Composer
RUN curl -sS https://getcomposer.org/installer -o /tmp/composer-setup.php && \
    HASH=`curl -sS https://composer.github.io/installer.sig` && \
    php -r "if (hash_file('SHA384', '/tmp/composer-setup.php') === '$HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('/tmp/composer-setup.php'); } echo PHP_EOL;" && \
    php /tmp/composer-setup.php --install-dir=/usr/local/bin --filename=composer && \
    rm -rf /tmp/composer-setup.php

# Install PHP extensions using mlocati's script
RUN curl -sSLf -o /usr/local/bin/install-php-extensions https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions && \
    chmod +x /usr/local/bin/install-php-extensions && \
    install-php-extensions gd bz2 zip redis pdo_mysql mysqli fileinfo exif bcmath intl soap sockets

WORKDIR /srv
USER root
