# Very convenient PHP extensions installer: https://github.com/mlocati/install-php-extensions
# (successor of the discontinued docker-php-extension-installer; it also installs from Packagist).
# Pinned by digest: it runs as root in an image that is rebuilt daily with nobody looking, so a new
# version comes in only through a pull request (.github/dependabot.yml). A stage of its own, because
# Dependabot updates FROM lines.
FROM ghcr.io/mlocati/install-php-extensions:0.14.3@sha256:1940fd9adb27098f7bae8d3073d42bceda1de7869707f5b5d67aab08c1bef90b AS php-extension-installer


FROM dunglas/frankenphp:php8.6-trixie

ENV COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_MEMORY_LIMIT=-1 \
    COMPOSER_HOME="/.composer" \
    PHP_OPCACHE_VALIDATE_TIMESTAMPS=1 \
    PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 \
    PHP_ZEND_ASSERTIONS=1 \
    PHP_OPCACHE_MEMORY_CONSUMPTION=192 \
    PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10 \
    SERVER_NAME=:8080 \
    FRANKENPHP_WORKER="" \
    FRANKENPHP_WORKER_FILE="/app/public/index.php" \
    FRANKENPHP_WORKER_NUM="" \
    FRANKENPHP_WATCH="" \
    FRANKENPHP_WATCH_PATHS="./src/**/*.php ./config/**/*.{yaml,yml} ./templates/**/*.twig" \
    FRANKENPHP_CONFIG="" \
    FRANKENPHP_MAX_WAIT_TIME="" \
    FRANKENPHP_MAX_REQUESTS=""

COPY bin/wait-for-it.sh /usr/local/bin/wait-for-it

# The PHP extensions installer, see the first stage
COPY --from=php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/

# Layer 1: System dependencies - runtime only, no compilers or -dev headers:
# install-php-extensions installs the -dev packages it needs and removes them in
# its own layer.
# libheif (HEIC and AVIF, also the photos people upload) is Debian's, so its
# security fixes arrive with the daily rebuild. Its codecs are plugins, listed
# explicitly: read and write of both formats (checked at the end of this file).
# procps (ps, top, free, pgrep) is listed for debugging inside the container -
# it used to arrive only as a dependency of the tools below.
# No wkhtmltopdf, inkscape or librsvg2-bin (2026-10): the app never called them
# - inkscape was only ImageMagick's SVG delegate, and no upload accepts SVG and
# no stored image is one. Their Qt/GTK stacks and fonts went with them; every
# text the app draws uses the TTF files bundled in the app.
RUN chmod +x /usr/local/bin/wait-for-it \
    && mkdir -p /.composer /usr/tmp /docker-entrypoint.d /etc/frankenphp/Caddyfile.d /data \
    && apt-get update && apt-get install -y \
        git \
        zip \
        ca-certificates \
        curl \
        lsb-release \
        gnupg \
        wget \
        nano \
        procps \
        imagemagick \
        libmagickwand-7.q16-10 \
        libmagickcore-7.q16-10-extra \
        libheif1 \
        libheif-plugin-libde265 \
        libheif-plugin-x265 \
        libheif-plugin-aomdec \
        libheif-plugin-aomenc \
        libjpeg62-turbo \
        libpng16-16t64 \
        libwebp7 \
        libtiff6 \
        libtiffxx6 \
        libexif12 \
        libpng-tools \
        libcairo-script-interpreter2 \
        gir1.2-rsvg-2.0 \
        libgdk-pixbuf-2.0-0 \
        brotli \
        zstd \
    && rm -rf /var/lib/apt/lists/*

# Layer 3: PHP extensions (the installer adds the -dev packages it needs and
# purges them, with everything they pulled in, before the layer is committed).
# No versions here on purpose: the daily rebuild runs without the build cache and takes the latest
# ones, and the app's CI tests them inside this image before a release.
RUN install-php-extensions \
        @composer \
        mbstring \
        bcmath \
        intl \
        pcntl \
        zip \
        uuid \
        pdo_pgsql \
        apcu \
        gd \
        exif \
        redis \
        excimer \
        xsl

# PHP 8.6: the installer's support table does not list 8.6 for imagick and xdebug yet, so these two are
# forced, each at an exact version (a forced install takes what is asked for, so it must never float):
# - imagick 3.8.2 (2027-01-01) is the first release that builds on 8.6 (Imagick/imagick#804).
# - xdebug has no stable 3.6 yet; 3.5 stops at 8.5. Dev only, it ships disabled (below).
# Back to plain names in the list above once the installer lists 8.6 for both.
RUN install-php-extensions --unsupported-extensions=force \
        imagick-3.8.2 \
        xdebug-3.6.0alpha1

# Xdebug stays installed but ships disabled: the entrypoint enables it only
# when XDEBUG_MODE is set (dev compose does). Merely loading the extension
# costs significant performance, so no derived image can run it by accident.
# The installer names its file xx-php-ext-xdebug.ini; the entrypoint expects the name below.
RUN mv "$PHP_INI_DIR/conf.d/xx-php-ext-xdebug.ini" "$PHP_INI_DIR/conf.d/docker-php-ext-xdebug.ini.disabled"

# Layer 4: Node.js and Sentry CLI
# Sentry CLI: pinned, bump it on purpose. Unpinned, a nightly rebuild moved every app from v3 to v4 on its own
# (2026-12), and a later v4 drops the v3 syntax (`sentry-cli monitors run`) that the apps' cron jobs use.
# No update check: it calls api.github.com on every run, and each cron run is a fresh container, so the jobs of one
# server used up its 60 anonymous GitHub calls per hour.
ARG SENTRY_CLI_VERSION=4.8.0
ENV SENTRY_CLI_NO_UPDATE_CHECK=1
RUN curl -fsSL https://deb.nodesource.com/setup_lts.x | bash - \
    && apt-get install -y nodejs \
    && curl -fsSL https://sentry.io/get-cli/ | SENTRY_CLI_VERSION="$SENTRY_CLI_VERSION" bash \
    && sentry --version | grep -qF "$SENTRY_CLI_VERSION" \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

COPY imagemagick-policy.xml /etc/ImageMagick-7/policy.xml

# The formats the app needs must be readable and writable (a missing codec plugin fails the build here, not an upload
# later), and the closed ones really closed (a policy that is not loaded would allow everything)
RUN php -r 'foreach (["heic", "avif", "jpeg", "png", "webp", "gif"] as $format) { \
        $image = new Imagick(); $image->newImage(64, 48, "red"); $image->setImageFormat($format); \
        $read = new Imagick(); $read->readImageBlob($image->getImageBlob()); \
        if ($read->getImageWidth() !== 64) { exit(1); } } \
    foreach (["svg", "mvg", "msl", "pdf", "tiff", "bmp", "miff", "text"] as $format) { \
        try { $image = new Imagick(); $image->newImage(8, 8, "red"); $image->setImageFormat($format); $image->getImageBlob(); } \
        catch (ImagickException) { continue; } \
        fwrite(STDERR, "$format is open\n"); exit(1); }'
COPY Caddyfile /etc/caddy/Caddyfile

WORKDIR /app

COPY php.ini /usr/local/etc/php/conf.d/99-php-overrides.ini

COPY bin/docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/docker-entrypoint.sh"]
CMD ["frankenphp", "run", "--config", "/etc/caddy/Caddyfile"]
