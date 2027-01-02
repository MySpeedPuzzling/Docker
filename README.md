# [MySpeedPuzzling.com](https://myspeedpuzzling.com) Docker base images

Images are built automatically using Github actions and pushed to Github Container Registry (ghcr.io).

## web-base-php86

PHP 8.6 base image using FrankenPHP (Caddy). Until 2027-01-02 there was `web-base-php85` (PHP 8.5); its last image stays in the registry, no longer rebuilt.

**Features:** FrankenPHP worker mode, Mercure hub, full-duplex HTTP/1.1, PHP extensions (bcmath, intl, pcntl, zip, uuid, pdo_pgsql, opcache, apcu, gd, exif, redis, excimer, xsl, imagick, xdebug — disabled unless XDEBUG_MODE is set), libheif with AVIF, Node.js LTS.

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `FRANKENPHP_WORKER` | `""` | Set to `1` to enable worker mode |
| `FRANKENPHP_WORKER_FILE` | `/app/public/index.php` | Worker script path |
| `FRANKENPHP_WORKER_NUM` | auto | Number of workers (2x CPUs) |
| `FRANKENPHP_WATCH` | `""` | Set to `1` for file watching (dev) |
| `FRANKENPHP_WATCH_PATHS` | `./src/**/*.php ./config/**/*.{yaml,yml} ./templates/**/*.twig` | Watch patterns |
| `FRANKENPHP_MAX_WAIT_TIME` | `""` | Max queue wait before 504 (e.g. `30s`) |
| `FRANKENPHP_MAX_REQUESTS` | `""` | Restart a PHP thread after N requests (leak guard for native/extension memory that outlives the worker-script restart; e.g. `500`) |
| `MERCURE_PUBLISHER_JWT_KEY` | `""` | JWT secret for Mercure publishers |
| `MERCURE_SUBSCRIBER_JWT_KEY` | `""` | JWT secret for Mercure subscribers |
| `PHP_OPCACHE_VALIDATE_TIMESTAMPS` | `1` | Set `0` for production |

### Usage

```yaml
# Production
services:
  app:
    image: ghcr.io/myspeedpuzzling/web-base-php86
    environment:
      FRANKENPHP_WORKER: "1"
      FRANKENPHP_WORKER_NUM: "32"
      FRANKENPHP_MAX_WAIT_TIME: "30s"
      FRANKENPHP_MAX_REQUESTS: "500"
      PHP_OPCACHE_VALIDATE_TIMESTAMPS: "0"

# Development
services:
  app:
    image: ghcr.io/myspeedpuzzling/web-base-php86
    environment:
      FRANKENPHP_WORKER: "1"
      FRANKENPHP_WATCH: "1"
    volumes:
      - ./:/app
```

**Symfony:** 7.4+ has native worker mode support. For older versions: `composer require runtime/frankenphp-symfony` and set `APP_RUNTIME=Runtime\FrankenPhpSymfony\Runtime`

**Extensibility:** Mount Caddyfile snippets to `/etc/frankenphp/Caddyfile.d/*.caddyfile`

**Compression:** brotli or gzip for Caddy's own list of types and for `application/vnd.live-component+html` (Symfony UX Live Components, which Caddy does not know). The whole list stands in the `Caddyfile`, because a `match` in `encode` replaces Caddy's: compare the two when Caddy gets a new minor version.

**Missing static files:** `/build`, `/bundles`, `/css`, `/fonts` and `/img` are served without PHP. A person who opens a missing one gets the app's `public/404.html` (status 404), everything else the text `404 Not Found`. Never cached.

**Init scripts:** Place `.sh` files in `/docker-entrypoint.d/`

## postgres-pgvector

PostgreSQL 18.7 (official Debian trixie image, pinned by digest) + [pgvector](https://github.com/pgvector/pgvector) 1.0.0 from the PGDG apt repository. Nothing else changes: same binaries, same glibc 2.41 (collations), same entrypoint and environment variables as `postgres:18.7`.

```yaml
services:
  db:
    image: ghcr.io/myspeedpuzzling/postgres-pgvector:18.7-pgvector1.0.0   # pin the digest in production
```

Enable it per database with `CREATE EXTENSION vector;`. Built for `linux/amd64` and `linux/arm64`. No scheduled rebuilds: the base digest and the pgvector package version are pinned, so bump both deliberately.

## Mirrors

`redis:7.2.17`, `buildkit:buildx-stable-1` and `node:24.21.0-trixie-slim` are unchanged copies (same digest, every platform) of the official images for the app's CI, because Docker Hub and Amazon's public registry refuse GitHub's shared runners at times. Bump the digest in `.github/workflows/mirrors.yml`.
