# Postgres 17 + pgBackRest cho VPS (ADR-0002). Base ghim digest (tra Docker Hub 2026-11-05: bản dựng lại có apt 3.0.4 vá CVE-2026-109518, D-157); pgBackRest ≥ 2.59.3 (bản vá mã hoá)
# lấy từ kho PGDG có sẵn trong image chính thức.
FROM postgres:19.0-trixie@sha256:4ea94de574c17f0372722806c949757050fbb1cd7648410fe45d6bba275cc00e
# D-171 (2026-11-17): `apt-get upgrade` lấy bản vá Debian khi upstream chưa dựng lại digest (zlib1g deb13u1).
RUN apt-get update \
 && apt-get -y upgrade --no-install-recommends \
 && apt-get install -y --no-install-recommends "pgbackrest=2.59.3-*" \
 && rm -rf /var/lib/apt/lists/* \
 && install -d -o postgres -g postgres -m 0750 /var/log/pgbackrest /var/spool/pgbackrest /tmp/pgbackrest
