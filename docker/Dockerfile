FROM dunglas/frankenphp:php8.3-alpine

# Installation des dépendances système
RUN apk add --no-cache \
    git \
    unzip \
    libpq-dev \
    postgresql-dev \
    rabbitmq-c-dev

# Installation des extensions PHP
RUN install-php-extensions \
    pdo_pgsql \
    intl \
    zip \
    opcache \
    amqp

# Installation de Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Configuration du répertoire de travail
WORKDIR /var/www/html

# Configuration PHP
RUN echo "memory_limit=512M" > /usr/local/etc/php/conf.d/memory.ini
RUN echo "opcache.enable=1" > /usr/local/etc/php/conf.d/opcache.ini
RUN echo "opcache.memory_consumption=256" >> /usr/local/etc/php/conf.d/opcache.ini

# Copie du code source
COPY . .

# Permissions
RUN chown -R www-data:www-data /var/www/html

EXPOSE 8000

COPY docker/Caddyfile /etc/caddy/Caddyfile

CMD ["frankenphp", "run", "--config", "/etc/caddy/Caddyfile"]