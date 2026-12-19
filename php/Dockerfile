FROM php:8.6-fpm-alpine AS app
COPY php.ini /usr/local/etc/php/
RUN docker-php-ext-install pdo_mysql mysqli

# CIのチェックはアプリと同じPHPで動かすため、appから作る
FROM app AS ci
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# docker composeは最後のステージをビルドするので、composerの入っていないappを最後に置く
FROM app
