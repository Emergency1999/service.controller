# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## ⚠️ Production environment

This is the **production environment server**. Be very sure not to break things. **Never run
system-wide commands** (package installs, systemctl, firewall changes, reboots, anything under
`/etc`, anything that touches another user's files) without **explicit user instruction**. When in
doubt, ask first. Docker / borg / git operations scoped to a service or to `$BASE_DIR` are fine.

### Working on services

- **Execute only the user's exact instructions**, and only when you are 100% sure what is meant and
  the setup is as expected. On any deviation — an unclear instruction, an unexpected state, a
  command that fails or behaves differently — stop and consult the user before doing anything else.
- **Never read `.env` files.** The user may allow access to specific keys or values; never read the
  entire file.

## Local Claude Code settings

[.claude/settings.json](.claude/settings.json) ships with the repo and is shared across all installs.
Put **local-only** changes (extra allow/deny rules, env vars, hooks) into `.claude/settings.local.json`
in `$BASE_DIR` — it is gitignored and won't conflict on `./controller.sh update`.

### How `CLAUDE.md` and `.claude/` reach `$BASE_DIR`

Both are **symlinks** created by [init.sh](init.sh) / [update.sh](update.sh):

- `$BASE_DIR/CLAUDE.md` → `$BASE_DIR/.controller/CLAUDE.md` (this file)
- `$BASE_DIR/.claude` → `$BASE_DIR/.controller/.claude`

That way Claude Code at `$BASE_DIR` automatically picks up the project doc, the shared
`settings.json`, the project commands in `.claude/commands/`, and the skills in `.claude/skills/`
straight from the controller repo. A `./controller.sh update` (which `git pull`s `.controller/` and
re-runs [update.sh](update.sh)) propagates any changes to all installs — no manual sync.

## Repository layout

`$BASE_DIR` (the outer dir, where this `CLAUDE.md` is symlinked) is **not** a git repo. It contains
the cloned controller repo at `.controller/` (this directory — remote
`github.com:Vereine-Vereint/service.controller.git`) plus one service subfolder per running service.

Code changes that ship to all installs go inside `.controller/`. The outer `controller.sh` and
`.env` are install-local and aren't versioned by the controller repo. Each service folder is its own
small git repo. It has no remote and is never pushed: it is the change log of the service, and
everything in it is committed on purpose, `.env` and plaintext secrets included, so past changes of
secrets stay visible. A secret committed in a service repo is not a finding, and secret files are
not gitignored there (`.gitignore` holds only `volumes` and `.version-history.tsv`). This does not
hold for `.controller/` and its templates, which are pushed: no real secrets there.

## Architecture

Two-layer bash dispatch on top of `docker compose` and `borgbackup`:

### Top-level controller (services-wide)

The outer `controller.sh` is a thin shim that sources the outer `.env` then
[controller.sh](controller.sh). Handles operations that span all services:
`create <name> <template>`, `import <name...>`, `remove <name...>`, `rename <old> <new>`,
`update`, `update auto-enable|auto-disable`. Also exposes `version info [name...]` (one line per service: the images with updates)
and `version upgrade [-y] [--ignore-health] [name...]` (`version upgrade` per service), `version auto-enable|auto-disable` via
[controller_versions.sh](controller_versions.sh); without names they take every service in
`$BASE_DIR/.backup`. Also exposes controller-scoped `borg` subcommands via
[controller_borg.sh](controller_borg.sh) — `borg change-passphrase`, `borg autobackup-now`
(iterates every service in `$BASE_DIR/.backup` with 5 retry rounds), `borg list-repos`
(enumerates every repo under `$BORG_REPO_BASE`, flagging orphans), `borg delete-repo <name>`
(wipes a repo after listing recent archives and asking the operator to retype the name).

### Per-service controller

Each service directory has its own `service.sh` that sources `../.controller/core.sh`
(see [../test/service.sh](../test/service.sh)). [core.sh](core.sh) wires in four
subcommand modules:

- [docker.sh](docker.sh) — `up`, `down`, `start`, `stop`, `restart`, `pull`,
  `build`, `logs`, `status`, `exec`, `delete-volumes`. All operate on `docker compose -p $SERVICE_DIR_NAME`.
- [borg.sh](borg.sh) + [borg_commands.sh](borg_commands.sh)
   — `init`, `backup`, `restore-fresh`, `restore-diff`, `export`, `list`, `prune`, `compact`, `break-lock`,
  plus `autobackup-enable/disable/now`. Each service has its own borg repo at `$BORG_REPO_BASE/<service>`.
- [git.sh](git.sh) — `git commit <message>` (commits + creates a borg backup).
- [versions/](versions/versions.sh) — `version add`, `info`, `running`, `search`, `history`, `upgrade`, `restore`. For
  services with a `.version` file, see "Image versions" below; `add`, `running`, `search` and
  `restore` work without one.

### Cross-cutting concepts

- **Command chaining with `:`** — `./service.sh up:logs` runs `up` then `logs`. Implemented in
  [core.sh](core.sh) `main()` and recursively in `cmd_docker`, `cmd_git`.
- **Global subcommands** — modules register top-level aliases via `add_global_subcommand`, so
  `./service.sh up` dispatches to `cmd_docker up`. Names must not collide across modules (enforced at load).
- **Attachment hooks** — services may define bash functions `att_setup`, `att_configure`, `att_pre-start`,
  `att_post-start`, `att_pre-stop`, `att_post-stop`, `att_post-setup`, `att_post-configure`, `att_pull`,
  `att_remove`. Called by `docker_up/down/start/stop/restart/pull` via `exec_attachment` in
  [func_exec.sh](func_exec.sh).
- **Autobackup state** — list of services enrolled in nightly cron backup lives in `$BASE_DIR/.backup`
  (one service name per line). `docker_up` auto-enables, `docker_down` auto-disables. Legacy
  `BORG_AUTOBACKUP_SERVICES` env var is auto-migrated on first read.
- **Auto-update** — when `$BASE_DIR/.autoupdate` exists (`update auto-enable`, off by default), the
  nightly `borg autobackup-now` runs `controller.sh update` in its own process once all backups are
  done, log in `$BASE_DIR/.update.log`. A failed update (failed pull, which leaves the old code,
  or a prompt without terminal) is reported: when `NTFY_URL` (topic URL) is set in the outer `.env`, posts the log tail
  there, with `NTFY_TOKEN` as bearer token if set.
- **Auto-upgrade** — when `$BASE_DIR/.autoupgrade` exists (`version auto-enable`, off by default),
  the nightly `borg autobackup-now` runs `controller.sh version upgrade -y` (every service in
  `.backup` with a `.version`) after the auto-update, in its own process under
  `flock /tmp/versioncontrol.lock`, log in `$BASE_DIR/.upgrade.log`. `version upgrade -y` exits
  non-zero when an upgrade of a service failed. When `NTFY_URL` is set, the upgrade summary is
  posted there every night, with priority high and the warning tag when an upgrade or the run
  failed.
- **Restore preserves `.git`** — `borg restore-*` moves `.git` to `$BASE_DIR/.tmp/<service>/.git` before
  wiping and restores it after, so service-level git history survives a fresh restore. Pass `--clean-git`
  to skip the move-aside dance and let the backup's `.git` win.
- **`.borgignore`** — patterns in this file of a service are left out of its borg backups, in
  [Borg's syntax](https://borgbackup.readthedocs.io/en/1.2-maint/usage/help.html#borg-patterns), not git's: `cache` does not
  match in subfolders (use `sh:**/cache`), `!` has no effect and gives no error. End a folder with a slash
  (`volumes/meilidata/`): it is then restored empty, with owner and rights. **Only list** what the service needs neither to
  start nor to work (caches), or what provably rebuilds itself completely at start. Never data, databases, uploads,
  configuration or keys; in doubt it is backed up.
- **Traefik per-service conf** — if a service has a `traefik/` subdirectory containing file-provider
  YAMLs (middlewares, routers, services beyond what compose labels can express),
  [traefik_link.sh](traefik_link.sh) bind-mounts it onto `$BASE_DIR/.traefik/<service>/` on
  `docker_up` and unmounts on `docker_down`. The traefik service mounts `$BASE_DIR/.traefik/` into
  `/etc/traefik/conf/` (watched by traefik's file provider, see
  [templates/traefik/traefik.yml](templates/traefik/traefik.yml)), so files appear at
  `/etc/traefik/conf/<service>/<file>.yml`. Uses `sudo mount --bind` rather than symlinks because
  Docker bind mounts don't follow symlinks across mount boundaries. Mounts are non-persistent across
  reboot, but the next `up` re-establishes them idempotently. Simple host-rule routing should still
  use compose labels — the `traefik/` subdir is for middlewares (e.g. authentik forwardAuth) and
  conf that labels can't express.
- **Image versions** — a service with a `.version` file pins its images by digest. The file holds
  `<NAME>_REPO`, `<NAME>_TARGET` (the tag that is followed) and `<NAME>_CURRENT` (the installed
  digest) per image, is loaded together with `.env`, and `docker-compose.yml` has to use
  `image: ${<NAME>_REPO}@${<NAME>_CURRENT}`. An empty `.version` counts as none. Digests are always
  written in full. `up` and `pull` fill every empty `CURRENT` with the digest its target points to.
  `version upgrade` (old name `auto-upgrade`) moves `CURRENT` to the digest the target points to, for all images or only the ones named: pull → `down` →
  `backup +upgrade-from-<short hashes>` → write `.version` → `up` → wait until healthy → commit of `.version`, nothing else;
  `--ignore-health` only warns "(ignored)" when the service is not healthy before or after, Ctrl+C skips the wait;
  if the service does not get healthy, the backup is restored by `version restore`: `down` →
  `restore-diff`, or `restore-fresh` where borg has no FUSE to mount the backup → `up`. It needs
  the borg repository to be reachable. Only the names of backups and commits hold short hashes, the first 12 characters of
  a digest: borg takes names of up to 255 characters. No backup is deleted: if a name is taken,
  e.g. by the backup of an upgrade that failed, the new one gets a counter (`+upgrade-from-<…>.2`).
- **Registries** — a client in [versions/registries/](versions/registries/) knows the API of a
  registry (Docker Hub only so far): the digest of a tag, the tags of a digest, the tags of a repo.
  Everything works without a client as well: the digest of a tag is asked through docker if there
  is no client or the client does not find it, which counts as a pull where pulls are limited.
  Only the tags of a digest stay unknown without a client.
- **Version history** — the service's `.version-history.tsv` holds per digest the tag that led to
  it, the tags the registry knew for it and its short hash, by which the backups of
  `version upgrade` are named. It is the only cache and is never brought up to date, it tells
  what a digest was when it was found. `up` and `pull` put it into the service's `.gitignore`: it
  changes by commands that only read, and every borg backup holds it anyway.
- **Wildcard targets** — a `TARGET` may hold `*` in place of a number (`8.*.*`, `8.*.*-rc`). It
  stands for the tag with the highest numbers, the leftmost number counting most, see
  [versions/wildcard.sh](versions/wildcard.sh). With a client the tag is picked from the tags of
  the repo. Without one it is found by counting up from the highest tag of the history, or from 0
  and 1 if there is none; a number that is missing ends the counting.
- **Protected backups** — `borg prune` skips archives whose name starts with `+`: the backups of
  `upgrade` and of `commit`. borg 1.x can only
  select archives by a glob, not exclude them, hence the single marker character.
- **Template generation** — [func_generate.sh](func_generate.sh) `generate <template> <output>`
  expands `${VAR}` references using `envsubst`; used by services that need dynamic config files written
  into `generated/` before container start.
- **Version banner** — `[CORE] $CORE_VERSION ($(git rev-parse --short HEAD))` is printed on every run.
  Bump [version.sh](version.sh) when releasing.

## Common workflows

```bash
# Run the controller (outer)
./controller.sh help
./controller.sh create <name> [template]   # template defaults to <name> if such a template exists, else "default"
./controller.sh import <name...>           # restore service(s) from latest borg backup
./controller.sh remove <name...>           # prompts for stop+backup before deleting
./controller.sh rename <old> <new>         # moves service folder + borg repo, prompts to stop+start
./controller.sh borg list-repos            # list all borg repos (incl. orphaned)
./controller.sh borg delete-repo <name>    # wipe a borg repo after confirmation
./controller.sh update                     # git pull .controller/ + run update.sh
./controller.sh version info [name...]     # images with updates, of all services in .backup without names
./controller.sh version upgrade [-y] [--ignore-health] [name...]  # version upgrade of each, asks per service unless -y
./controller.sh version auto-enable        # nightly version upgrade -y after the autobackup (auto-disable: off)

# Run a service (inside e.g. test/)
./test/service.sh help
./test/service.sh up
./test/service.sh logs
./test/service.sh up:logs                  # chain
./test/service.sh borg backup <name>
./test/service.sh borg restore-fresh latest

# Debug a service script in VSCode: use the bashdb launch config in .vscode/launch.json
# (pointed at test/service.sh; change `program` to debug other services).
```

There is no build, lint, or automated test harness — validation is manual (the dev sandbox uses a
`test/` dummy service).

## Service templates

[templates/](templates/) holds starter docker-compose stacks
`create` copies a template into a new service dir, `chmod +x service.sh`, and inits a git repo.

To research and set up brand-new software that has no template yet, use the
[create-service skill](.claude/skills/create-service/SKILL.md) — it researches official
docker-compose sources, scaffolds via `create`, writes a `SETUP.md`, and hands off to
standardize-service.

To turn a proven running service into a new template — or refresh an existing template from the
live service (version bumps, structural changes) — use the
[templatize-service skill](.claude/skills/templatize-service/SKILL.md). It copies only the
allowlisted generic files and strips all secrets and data (never `volumes/`, `generated/`, `.git/`,
or real `.env` values). On template *updates* it records the delta in the template's
`CHANGELOG.md`.

To upgrade a running service to newer upstream releases, use the
[update-service skill](.claude/skills/update-service/SKILL.md) — it checks for unapplied
template changes first, researches releases and breaking changes via the service's `UPDATE.md`
(creating it when missing), then runs a backed-up `down` → edit → `up` cycle ending in a
`commit`. To apply *template* changes to a service created from it, use the
[update-service-from-template skill](.claude/skills/update-service-from-template/SKILL.md) —
it reads the template's `CHANGELOG.md` to find the pending delta and merges it without
clobbering secrets, the real domain, or local tweaks.

When adding or editing a template, follow the conventions in
[.claude/skills/standardize-service/SKILL.md](.claude/skills/standardize-service/SKILL.md):
no `container_name`, ports commented out, two-network model (`default` + external `traefik`), traefik labels
only on the webserver, image versions in `.env`, `restart: unless-stopped`, volumes under `./volumes/`,
`env_file` only when actually needed.

## Conventions

- Bash with `set -e` at script entry; modules toggle `set +e` only around commands whose failure must be
  handled explicitly (e.g. borg restore rollback, autobackup retry loop).
- Logging prefixes: `[CONTROLLER]`, `[CORE]`, `[BORG]`, `[CRON]`, `[VERSION]`. Match the existing prefix for new output.
- All borg commands run under `sudo -E` (need root to read all service files); `BORG_RSH` has `~`
  expanded to `/home/$USER` because sudo strips `$HOME`.
- Per-service `.env` is loaded with `set -o allexport` so values become available to `docker compose`.
- The outer `.env` contains a real `BORG_PASSPHRASE` — never commit changes that move it into the
  `.controller/` repo or templates.
