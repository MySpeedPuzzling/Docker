# PostgreSQL for MySpeedPuzzling: the official image + pgvector, nothing else.
#
# The base is pinned by its multi-arch index digest, so production, the sandbox, dev and CI run byte-identical
# server binaries; bump it deliberately (lily.srv D58). Debian trixie keeps glibc 2.41 = the collation version
# production has used since the 16 -> 18 pg_upgrade (lily.srv D100) - never switch to alpine or another Debian.
FROM postgres:18.7-trixie@sha256:64c8b0d31e4ab6ea665e8426ea406a94bf52de3c05b3a4a8bf713704eefa9328

# pgvector from the PGDG apt repository the official image already uses. Exact package version, so a rebuild
# never picks up a newer extension by surprise.
ARG PGVECTOR_VERSION=1.0.0-1.pgdg13+1

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends "postgresql-${PG_MAJOR}-pgvector=${PGVECTOR_VERSION}"; \
    rm -rf /var/lib/apt/lists/*; \
    test -f "/usr/share/postgresql/${PG_MAJOR}/extension/vector.control"
