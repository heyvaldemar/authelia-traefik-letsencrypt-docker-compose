# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.8.29] - 2026-12-19

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:6b645a37f49b…` to `sha256:19f8c410eb39…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a58e0deb74f7…` to `sha256:ecbbbb045309…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.28] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.27] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:07abc3f43c93…` to `sha256:a58e0deb74f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.26] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.25] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.24] - 2026-12-06

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

- **The command-line check no longer fails on a Redis that is only starting.** CI watches every process's command line for the Redis password. Redis overwrites its own arguments a moment after it starts, and that moment is one process under three names (the image's entrypoint script, `setpriv`, then `redis-server`, each an `exec` of the one before, the same pid with the same arguments). The check excused only the last name, so a read that landed on the first two failed the run, now and then. It now recognises the process by the program its arguments ask for, still only when it is under two seconds old; an older one, or any process that is not starting `redis-server`, fails as before. Found by reading the failing run, not by raising a timeout.

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [1.8.23] - 2026-11-25

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:2e3eb11462c4…` to `sha256:6b645a37f49b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:3950ad7c3148…` to `sha256:07abc3f43c93…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.22] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.21] - 2026-11-20

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:63e83b5a3dc3…` to `sha256:3950ad7c3148…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.20] - 2026-11-14

### Fixed

- **The Redis health check was green with any password.** `redis-cli ping` exits 0 on an error reply, so against `requirepass` the check passed with no password (NOAUTH) and with a wrong one (WRONGPASS), measured on redis 7.4.11. The check now reads the mounted secret inside its own shell, hands it to redis-cli in `REDISCLI_AUTH`, never in its arguments, and passes only on PONG. CI plants a wrong password in the secret file and waits for Docker to mark Redis unhealthy, and watches every process's command line for the password through the whole run.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.19] - 2026-11-14

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:f9a7b9ebf6f5…` to `sha256:63e83b5a3dc3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.18] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.8.17] - 2026-11-07

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:933463a6c8eb…` to `sha256:f9a7b9ebf6f5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.16] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.15] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.14] - 2026-11-06

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:b6b6e3dc0c09…` to `sha256:2e3eb11462c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:5db6dac2ef5d…` to `sha256:933463a6c8eb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.13] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.12] - 2026-11-01

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:1beaa3084eee…` to `sha256:5db6dac2ef5d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.11] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.10] - 2026-10-28

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:bd28fff4b665…` to `sha256:b6b6e3dc0c09…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:9e2cf6287f25…` to `sha256:1beaa3084eee…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.9] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:44960b3100c4…` to `sha256:bd28fff4b665…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.8] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.7] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a902560563d3…` to `sha256:9e2cf6287f25…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.6] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:4fa24486b8bc…` to `sha256:44960b3100c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:ca0bd484cb98…` to `sha256:a902560563d3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.8.4] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-10-08

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:65b16a8b326e…` to `sha256:ca0bd484cb98…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.1] - 2026-10-06

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:c6eabf748fc7…` to `sha256:4fa24486b8bc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:1a6ab3f5345e…` to `sha256:65b16a8b326e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.8.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.7.13] - 2026-09-25

### Security

- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:a3b7f434b2dc…` to `sha256:1a6ab3f5345e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.12] - 2026-09-23

### Fixed

- **CI had never run the restore script.** It carried the database name, user
  and backup directory as literals, wrong for any `.env` that sets them
  differently, and found its containers with a name filter that misses them
  under any `-p` but the default. It now takes every path, name and credential
  from the running backups container, accepts the backup file name as an
  argument, stops the application while it works and starts it again whatever
  happens, and CI runs it: a marker written after a backup must be gone once
  that backup is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.7.11] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.10] - 2026-09-19

### Security

- **`redis:7.4` was rebuilt upstream**; the pin moved from `sha256:71da9275c5f3…` to `sha256:c6eabf748fc7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:16` was rebuilt upstream**; the pin moved from `sha256:f1c3376c26f2…` to `sha256:a3b7f434b2dc…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.9] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.8] - 2026-09-17

### Changed

- **`authelia/authelia:4.39.27` moved to `authelia/authelia:4.39.28`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.7] - 2026-09-17

### Security

- **`authelia/authelia:4.39.27` was rebuilt upstream**; the pin moved from `sha256:40005803cd4e…` to `sha256:ea6ddce05111…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.7.6] - 2026-09-15

### Changed

- **`authelia/authelia:4.39.26` moved to `authelia/authelia:4.39.27`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.5] - 2026-09-13

### Changed

- **`authelia/authelia:4.39.25` moved to `authelia/authelia:4.39.26`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.4] - 2026-09-11

### Changed

- **`authelia/authelia:4.39.24` moved to `authelia/authelia:4.39.25`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.3] - 2026-09-10

### Changed

- **`authelia/authelia:4.39.23` moved to `authelia/authelia:4.39.24`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.2] - 2026-09-08

### Changed

- **`authelia/authelia:4.39.22` moved to `authelia/authelia:4.39.23`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.7.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.

exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for PostgreSQL and Redis.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

### Changed

- `authelia/authelia` 4.39.20 to 4.39.22.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **A `backups` service**: the compose file had declared the backup
  volumes since day one but never ran anything against them. The new
  service dumps PostgreSQL on a loop (`pg_dump | gzip` under `pipefail`,
  logging `Database backup OK: <file> (<bytes> bytes)` or `FAILED` per
  cycle, keeping a failed dump as `<file>.failed`, pruning only its own
  files). It reads the database password from the same secret file
  PostgreSQL uses, so nothing about backups lives in `.env`; the
  schedule knobs (`AUTHELIA_BACKUP_INIT_SLEEP`, `AUTHELIA_BACKUP_INTERVAL`,
  `AUTHELIA_POSTGRES_BACKUP_PRUNE_DAYS`, path and name) have defaults
  listed in `.env.example`.
- **`authelia-restore-database.sh`**: interactive restore: lists dumps,
  stops Authelia, drops and recreates the database from the selected
  dump, starts Authelia again.
- **`tests/e2e-backup-restore.sh`**: seven scenarios against the live
  stack, run by CI on every push: backup produced, readable, valid
  content, failure detected when the database is down, **restore
 replaces database state**, prune keeps recent files.

## [1.2.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.1.0] - 2026-09-02

### Added

- **`update.sh`**: unattended updates to the newest tagged release,
  and nothing else: a tag is cut only after CI has booted the pinned
  images and passed the smoke tests, so "update to the latest tag" means
  "update to a combination a machine has already run". It refuses to
  cross a major version on its own (`--allow-major` after reading the
  notes), refuses a checkout with local modifications, and supports
  `--dry-run`. Put it on a cron timer for hands-off minor/patch updates.

## [1.0.0] - 2026-09-01

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security (act on this)

- **The six secret files under `config/secrets/` were tracked in git**:
  session secret, storage encryption key, database and Redis passwords,
  JWT secret. Any deployment that used them as shipped was running on
  publicly known secrets. They are now gitignored;
  `./generate-authelia-secrets.sh` creates a fresh set per deployment.
  ❗ If your deployment reused the tracked values, regenerate all six and
  restart: note that changing the storage encryption key requires
  resetting the storage (see the release notes).

### Changed

- **Authelia 4.38 → 4.39.20**, Traefik 3.2 → 3.7 (3.2's Docker client
  cannot talk to Docker Engine 29), PostgreSQL 16 digest-pinned, and
  **Redis moved from the frozen `bitnami/redis` image to the official
  `redis:7.4`** (Bitnami's public images stopped updating with Broadcom's
  2025 catalog change). All pins live in the compose `x-images` block.
- **The notifier defaults to the filesystem provider** so the stack works
  without an SMTP relay: reset links land in `/config/notification.txt`.
  The SMTP block is commented in `config/configuration.yml` for
  production mail.
- `config/configuration.yml` now uses `example.com` placeholders and
  info-level logging.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all four pinned images; weekly `check-pin-freshness`; and a
  deploy-and-test job that generates fresh secrets, boots the stack, and
  requires `/api/health` to answer `OK` through Traefik.

[Unreleased]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.29...HEAD
[1.8.29]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.28...v1.8.29
[1.8.28]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.27...v1.8.28
[1.8.27]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.26...v1.8.27
[1.8.26]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.25...v1.8.26
[1.8.25]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.24...v1.8.25
[1.8.24]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.23...v1.8.24
[1.8.23]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.22...v1.8.23
[1.8.22]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.21...v1.8.22
[1.8.21]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.20...v1.8.21
[1.8.20]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.19...v1.8.20
[1.8.19]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.18...v1.8.19
[1.8.18]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.17...v1.8.18
[1.8.17]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.16...v1.8.17
[1.8.16]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.15...v1.8.16
[1.8.15]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.14...v1.8.15
[1.8.14]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.13...v1.8.14
[1.8.13]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.12...v1.8.13
[1.8.12]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.11...v1.8.12
[1.8.11]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.10...v1.8.11
[1.8.10]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.9...v1.8.10
[1.8.9]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.8...v1.8.9
[1.8.8]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.8.7
[1.8.6]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.13...v1.8.0
[1.7.11]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.10...v1.7.11
[1.7.10]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.9...v1.7.10
[1.7.9]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.8...v1.7.9
[1.7.8]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.7...v1.7.8
[1.7.7]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.6...v1.7.7
[1.7.6]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.5...v1.7.6
[1.7.5]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.4...v1.7.5
[1.7.4]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.3...v1.7.4
[1.7.3]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.2...v1.7.3
[1.7.2]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.1...v1.7.2
[1.7.1]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/authelia-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
