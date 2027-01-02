# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository contains Docker base images for the Speedpuzzling.cz project. Images are automatically built via GitHub Actions and pushed to GitHub Container Registry (ghcr.io).

## Architecture

Images:
- `web-base-php86/` - PHP 8.6 based on FrankenPHP (Caddy), Debian 13 (trixie). The app uses this one since 2027-01
- PHP 8.5 (`web-base-php85`) was removed on 2027-01-02 when production ran 8.6; its last image stays in the registry, no longer rebuilt
- `postgres-pgvector/` - official `postgres:18.7-trixie` (pinned by digest) + pgvector from PGDG apt (pinned version). Must stay Debian trixie: glibc 2.41 = production's collation version (lily.srv D100). No scheduled rebuild

Contains:
- `Dockerfile` - Main image definition
- `php.ini` - PHP configuration overrides
- `bin/docker-entrypoint.sh` - Container entrypoint script
- `bin/wait-for-it.sh` - Utility for waiting on services
- `Caddyfile` - Caddy/FrankenPHP server configuration
- `imagemagick-policy.xml` - ImageMagick security policy

## FrankenPHP Worker Mode

The entrypoint script constructs FrankenPHP config from environment variables:

- Workers go in the global `frankenphp {}` block via `FRANKENPHP_CONFIG`
- File watching is supported for development via `FRANKENPHP_WATCH`

Key env vars: `FRANKENPHP_WORKER`, `FRANKENPHP_WORKER_NUM`, `FRANKENPHP_MAX_WAIT_TIME`,
`FRANKENPHP_MAX_REQUESTS` (thread restart after N requests — the guard against native/extension
memory leaks that the Symfony worker-script restart cannot free; production uses `500`)

## Building Images Locally

```bash
docker build -t web-base-php86 ./web-base-php86
```

## CI/CD

GitHub Actions workflows in `.github/workflows/` automatically build and push images on:
- Push to `main` branch
- Version tags (`v*.*.*`)

Images are published to:
- `ghcr.io/myspeedpuzzling/web-base-php86` (`web-base-php85`: old images only, no longer built)
- `ghcr.io/myspeedpuzzling/postgres-pgvector` (tags `18.7-pgvector1.0.0`, `18`, `sha-…`)
- `ghcr.io/myspeedpuzzling/redis:7.2.17`, `ghcr.io/myspeedpuzzling/buildkit:buildx-stable-1`, `ghcr.io/myspeedpuzzling/node:24.21.0-trixie-slim` - unchanged copies for the app's CI (`mirrors.yml`)

## Key Components

- **FrankenPHP**: Application server on port 8080, worker mode
- **PHP 8.6 differences** (web-base-php86): `mbstring` is installed explicitly (8.6 images no longer bundle it), `opcache` is not in the list (always built in), and the 8.6 images have no `pecl`, so extensions come from Packagist through install-php-extensions. imagick and xdebug are forced at exact versions until the installer's support table lists 8.6 for them (see the Dockerfile)
- **PHP Extensions**: bcmath, intl, pcntl, zip, uuid, pdo_pgsql, opcache, apcu, gd, exif, redis, xdebug (disabled by default, opt-in via XDEBUG_MODE), excimer, xsl, imagick
- **libheif**: Debian's, with the codec plugins to read and write HEIC and AVIF (checked at the end of the build)
- **Node.js**: LTS version included for frontend tooling
