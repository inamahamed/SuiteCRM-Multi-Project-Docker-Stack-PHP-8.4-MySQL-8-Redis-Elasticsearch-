FROM php:8.4-fpm-bookworm

# OS deps & Nginx & Supervisor
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         nginx supervisor git unzip libzip-dev libicu-dev libonig-dev libxml2-dev         libcurl4-openssl-dev libpng-dev libjpeg-dev libfreetype6-dev libkrb5-dev libc-client2007e-dev         libssl-dev libtidy-dev libxslt1-dev         && rm -rf /var/lib/apt/lists/*

# PHP extensions for SuiteCRM
RUN docker-php-ext-configure gd --with-freetype --with-jpeg      && docker-php-ext-install -j$(nproc) gd zip mbstring mysqli pdo_mysql intl bcmath soap xsl tidy exif opcache

# IMAP (optional)
RUN apt-get update && apt-get install -y --no-install-recommends libc-client2007e-dev libkrb5-dev && rm -rf /var/lib/apt/lists/*      && docker-php-ext-configure imap --with-kerberos --with-imap-ssl      && docker-php-ext-install imap || true

# Nginx base config (site configs come from mounted volume)
RUN mkdir -p /run/php /var/log/nginx /etc/nginx/conf.d
COPY docker/nginx/nginx.conf /etc/nginx/nginx.conf

# Supervisor to run php-fpm + nginx
COPY docker/supervisor/supervisord.conf /etc/supervisor/supervisord.conf

# Healthcheck file
COPY docker/health/health.php /var/www/health.php

# Align www-data to common host UID/GID 1000 (optional)
RUN usermod -u 1000 www-data && groupmod -g 1000 www-data || true      && chown -R www-data:www-data /var/www

EXPOSE 8080
CMD ["/usr/bin/supervisord","-c","/etc/supervisor/supervisord.conf"]
