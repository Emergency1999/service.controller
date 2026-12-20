# Changelog

## 2026-12-20 — Nextcloud WebDAV dotfile whitelist
- parsers/zz-nextcloud-webdav-dotfiles.yaml: new, whitelist parser that drops PROPFIND requests with 404 under `/remote.php/dav/` and `/remote.php/webdav/` whose last path part starts with a dot: macOS Finder (WebDAVFS) looks up `._<name>`, `.hidden`, `.Spotlight-V100` and `.metadata_never_index…` in every folder, and `crowdsecurity/http-probing` banned the user (mayfly, #49); every other 404 on those paths still counts
- note: after the sync, `restart crowdsec` loads the parser; check with `cscli parsers list`

## 2026-11-25 — CrowdSec whitelists: one folder mount
- five files moved from parsers/s02-enrich/ to parsers/: zz-traefik-bouncer-self-403, zz-zammad-attachments, zz-onlyoffice-assets, zz-nextcloud-webdav, zz-nextcloud-preview; zz-immich-thumbnails.yaml is new
- docker-compose.yml: one mount `./parsers:/etc/crowdsec/parsers/s02-enrich/custom:ro` replaces the five per-file mounts; crowdsec >= 1.6.3 loads subfolders of a stage as local items of that stage, a new parser needs no compose change any more
- note for existing hosts: before the `up`, remove the empty mount-point files the old per-file mounts left in `volumes/crowdsec/config/parsers/s02-enrich/zz-*.yaml` (otherwise they load as nameless empty parsers); then `up` recreates crowdsec; check that `cscli parsers list` shows all six as local

## 2026-11-25 — Immich thumbnail whitelist
- parsers/zz-immich-thumbnails.yaml: new, whitelist parser that drops 404 requests to `/api/assets/<uuid>/thumbnail`: Immich answers 404 for thumbnails of some edited assets, 12 404s within 95 s and `crowdsecurity/http-probing` banned a campus IP (alko); 401 and 403 still count
- docker-compose.yml: no own mount, the `./parsers` folder mount covers the file
- note: after the sync, `restart crowdsec` loads the parser (`up` is needed once for the folder mount, see the entry above); check with `cscli parsers list`

## 2026-11-17 — Nextcloud preview whitelist
- parsers/s02-enrich/zz-nextcloud-preview.yaml: new, whitelist parser that drops `GET` requests with status 404 to `/index.php/core/preview` and `/core/preview`: the Nextcloud iOS app loads the previews of a folder at once, Nextcloud answers 404 for files without a preview, and `crowdsecurity/http-probing` banned the user (alko and mayfly, 2026-11-14/15)
- docker-compose.yml: crowdsec mounts that file read-only to `/etc/crowdsec/parsers/s02-enrich/`
- note: after the sync, `up` recreates only crowdsec (new mount); check with `cscli parsers list`

## 2026-11-17 — Zammad attachment whitelist: aborted loads
- parsers/s02-enrich/zz-zammad-attachments.yaml: also drops status 499 on `/api/v1/ticket_attachment/` (the browser aborted the inline load when the user left the ticket view); 49 such requests banned the campus NAT on akadis again (2026-11-17)
- note: after the sync, `restart crowdsec` loads the parser

## 2026-11-11 — Nextcloud WebDAV whitelist
- parsers/s02-enrich/zz-nextcloud-webdav.yaml: new, whitelist parser that drops successful (status < 400) requests under `/remote.php/dav/` and `/remote.php/webdav/`: a Nextcloud desktop client sync sends them in one burst and `crowdsecurity/http-crawl-non_statics` banned the user (alko, 2026-11-11)
- docker-compose.yml: crowdsec mounts that file read-only to `/etc/crowdsec/parsers/s02-enrich/`

## 2026-11-09 — OnlyOffice asset whitelist
- parsers/s02-enrich/zz-onlyoffice-assets.yaml: new, whitelist parser that drops successful (status < 400) requests under OnlyOffice's versioned asset prefix (`/<version>-<32 hex>/`, fonts, dictionaries, plugins.json): opening a document loads them in one burst and `crowdsecurity/http-crawl-non_statics` banned the user (akadis, 2026-11-09)
- docker-compose.yml: crowdsec mounts that file read-only to `/etc/crowdsec/parsers/s02-enrich/`

## 2026-11-09 — Zammad attachment whitelist
- parsers/s02-enrich/zz-zammad-attachments.yaml: new, whitelist parser that drops successful (status < 400) requests to `/api/v1/ticket_attachment/`: a Zammad ticket view loads its inline attachments in one burst and `crowdsecurity/http-crawl-non_statics` banned the user (akadis, 2026-11-09)
- docker-compose.yml: crowdsec mounts that file read-only to `/etc/crowdsec/parsers/s02-enrich/`

## 2026-11-09 — bouncer self-response whitelist
- parsers/s02-enrich/zz-traefik-bouncer-self-403.yaml: new, whitelist parser that drops access-log lines with `DownstreamStatus` 403 and `OriginStatus` 0 (answered by traefik itself, i.e. the bouncer), so `LePresidente/http-generic-403-bf` no longer re-bans a banned client that retries
- docker-compose.yml: crowdsec mounts that file read-only to `/etc/crowdsec/parsers/s02-enrich/`
- note: after the sync, `up` recreates only crowdsec; check with `cscli metrics show whitelists`

## 2026-11-09 — CrowdSec bouncer
- docker-compose.yml: new container `crowdsec` (image `${CS_REPO}@${CS_CURRENT}`, collection `crowdsecurity/traefik`, environment `BOUNCER_KEY_traefik`, `ENROLL_KEY`, `ENROLL_INSTANCE_NAME` from the `CROWDSEC_*` values in `.env`, docker socket read-only, `./acquis.d` mounted to `/etc/crowdsec/acquis.d`, volumes `./volumes/crowdsec/config` and `./volumes/crowdsec/data`, healthcheck `cscli lapi status`), on the `default` network only
- docker-compose.yml: top-level network `default:` added, traefik joins `default` as well (reaches the LAPI as `http://crowdsec:8080`)
- docker-compose.yml: traefik environment `CROWDSEC_BOUNCER_KEY`; container labels `crowdsec.enable=true`, `crowdsec.labels.type=traefik`; `logging` json-file max-size 100m, max-file 3
- docker-compose.yml: image `traefik:${TRAEFIK_VERSION}` → `${TR_REPO}@${TR_CURRENT}`
- .version: new (`TR` traefik target `v3`, `CS` crowdsecurity/crowdsec target `v1.*.*`); on a host that already has `.version` with `TR`, only the `CS` lines are new
- .env: removed `TRAEFIK_VERSION`; new `CROWDSEC_BOUNCER_KEY`, `CROWDSEC_ENROLL_KEY`, `CROWDSEC_ENROLL_INSTANCE_NAME` (empty placeholders)
- .gitignore: `.version-history.tsv`
- acquis.d/traefik.yaml: new, docker acquisition by container labels
- traefik.yml: `experimental.plugins.bouncer` (github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin v1.8.1) with `abortOnPluginFailure: true`
- traefik.yml: `accessLog` json to stdout with header `User-Agent` kept (replaces the commented accessLog block; the commented `log` block stays)
- traefik.yml: `entryPoints.websecure.http.middlewares: [crowdsec@file]`
- traefik/crowdsec.yml: new, middleware `crowdsec` (plugin bouncer, stream mode, `updateMaxFailure: -1`, LAPI `http://crowdsec:8080`, key from env `CROWDSEC_BOUNCER_KEY`)
- note: traefik needs internet at start (plugin download, `abortOnPluginFailure` needs traefik >= v3.3); with `CROWDSEC_ENROLL_KEY` set, crowdsec needs CAPI reachable at start
