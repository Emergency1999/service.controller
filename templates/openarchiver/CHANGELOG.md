# Changelog

## 2026-12-24 — search index out of the backup
- added `.borgignore` (`volumes/meilidata/`)
- service.sh: `att_post-start` queues the search index check on every `up` and `start`
- note: sync both together, without the hook the index stays empty after a restore
