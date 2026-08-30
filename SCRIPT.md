# SCRIPT.md — scriptmgr Master Template

This file is the master template for every repository in the `scriptmgr`
GitHub organization. It is copied verbatim into each repo as `AI.md`, and
governs a single-purpose bash bootstrap/installer for one service or
application (netbird, pbx, ispconfig, incus, keycloak, …).

Placeholders: `{name}` (repo/service slug, e.g. `netbird`), `{Name}`
(capitalized display form, e.g. `Netbird`), `{NAME}` (upper-snake prefix for
env vars, e.g. `NETBIRD`).

## PART 0 — Repository Identity

- GitHub org: `scriptmgr` — one repo per service; repo name is `{name}`.
- Purpose: a single `install.sh` that bootstraps `{Name}` (or another
  service) onto a fresh Linux host — package install, config, service
  enablement — runnable two ways:
  - `git clone` + `./install.sh`
  - `curl -fsSL https://raw.githubusercontent.com/scriptmgr/{name}/main/install.sh | sh`
- `project_type: script-collection` (see `project_type_conventions.md`) —
  no compiled toolchain, no Makefile-driven build, no CI/CD by default.
  Test gate substitute: `bash -n install.sh` + `script-lint`. Documentation
  gate substitute: Documentation Triple Sync (`__help()`, man page,
  completions via the `doc-sync` agent) where the repo ships one.
- **Standalone-by-default, config-enhanced-if-present**: `install.sh` must
  run to completion on a bare host with zero external config and produce a
  working install using hardcoded sane defaults. If a casjay-base-style
  config source is detected on the host (see PART 5), the script layers
  its values on top of the same defaults — it never *requires* that config
  to exist, and never fails or degrades when it doesn't.
- Two source-of-truth files, same precedence rule as every other claudemgr
  family: `AI.md` (THE HOW — this file, copied verbatim) defines structure
  and rules; `IDEA.md` (THE WHAT — per-repo) defines the actual service
  being installed, its variables, and any service-specific logic; `CLAUDE.md`
  is a loader pointing at both.

## PART 1 — Non-Negotiable Rules

1. One service per repo. `install.sh` installs exactly one thing end to end.
2. Interpreter is `bash` unless the service genuinely needs to run on a
   shell without bash (embedded/minimal images) — declare the choice in
   IDEA.md. Shebang is `#!/usr/bin/env bash` (bash) or `#!/bin/sh` (POSIX).
3. `set -euo pipefail` at the top of every bash script (`set -eu` for
   POSIX sh — no `pipefail` there). No exceptions; a script that needs a
   command to be allowed to fail wraps that one call, it does not relax
   the global flag.
4. Every function is prefixed `__` (e.g. `__detect_distro`, `__check_root`,
   `__install_pkg`). Every exported/global variable is prefixed
   `{NAME}_` (e.g. `NETBIRD_CONFIG_DIR`). This disambiguates the script's
   own symbols from anything sourced from a shared functions file.
5. Idempotency is mandatory — running `install.sh` twice must not error,
   duplicate config blocks, or re-download what's already present. Every
   destructive or one-time step is guarded by a check (package already
   installed, file already contains the block, service already enabled).
6. Never hardcode a package name inline in the main body — always go
   through the distro/package abstraction in PART 4. Never hardcode a
   distro-specific path inline — resolve it through a `__detect_distro`
   branch or a variable with a documented default.
7. No secrets committed. Any credential the script needs (admin password,
   API token) is either generated at install time (random, printed once or
   written to a root-only file) or read from an environment variable with
   a documented `{NAME}_*` name — never a literal value in the script.
8. Root check is explicit and early — the script must refuse to run
   destructive steps as a non-root, non-sudo user with a clear error, not
   fail midway with a permission-denied.
9. Output is human-readable status text via color-coded helper functions
   (`__log`/`__warn`/`__error`/`__success` — exact names may vary per
   repo, but the four roles are mandatory), with `NO_COLOR`/non-tty
   detection disabling color. Verbose/debug detail goes to a log file, not
   the terminal, unless `--debug` is passed.
10. `--help` is mandatory and documents every flag. `--version` prints the
    `VERSION` string. Other common flags (`--uninstall`, `--debug`,
    `--no-color`, `--force`) are added only when the service needs them.
11. Comments go above the line they describe, never inline. `grep` calls
    always use `--` before the pattern. No useless use of `cat`.
12. Commit via `gitcommit --dir {abs_path} all` only, per global
    conventions — never raw `git commit`.

## PART 2 — Standard Repository Tree

```
{name}/
├── install.sh
├── Makefile            (optional — lint/install convenience targets only, never a build gate)
├── release.txt
├── LICENSE.md
├── README.md
├── AI.md
├── IDEA.md
├── CLAUDE.md
├── .gitignore
└── .claude/
    └── settings.json
```

No `Dockerfile`, no `.github/workflows/`, no `go.mod`/`Cargo.toml` — this
family never carries a compiled toolchain.

## PART 3 — install.sh Canon

### File anatomy, in order

```bash
#!/usr/bin/env bash
# - - - - - - - - - - - - - - - - - - - - - - - - -
##@Version           :  YYYYMMDDHHMM-git
# @@Author           :  {author}
# @@Contact          :  {email}
# @@License          :  MIT or LICENSE.md
# @@ReadME           :  install.sh --help
# @@Description      :  Bootstrap installer for {Name}.
# - - - - - - - - - - - - - - - - - - - - - - - - -
set -euo pipefail

VERSION="YYYYMMDDHHMM-git"
{NAME}_CONFIG_DIR="${{NAME}_CONFIG_DIR:-/etc/{name}}"
{NAME}_LOG_FILE="${{NAME}_LOG_FILE:-/var/log/{name}/install.log}"
{NAME}_STATE_DIR="${{NAME}_STATE_DIR:-/var/lib/{name}}"

# Output helpers (color when interactive + NO_COLOR unset, plain otherwise)
__log()     { ... }
__warn()    { ... }
__error()   { ... }
__success() { ... }

__check_root()      { ... }   # exits sysexits.h EX_NOPERM (77) if not root/sudo
__detect_distro()   { ... }   # reads /etc/os-release into DISTRO / DISTRO_VERSION
__have_cmd()         { command -v -- "$1" >/dev/null 2>&1; }

# Distro/package abstraction — see PART 4
__install_pkg()     { ... }
__remove_pkg()       { ... }

# Idempotency helpers — see PART 5
__skip_if_done()     { ... }
__mark_done()         { ... }

# Optional config layering — checks for the /etc/casjaysdev/** marker
# left by casjay-base's bootstrap; if present, never clobber what's
# already at a target path — see PART 5
__load_local_config()  { ... }

__usage() { ... }   # --help text, every flag documented

main() {
  __check_root
  __detect_distro
  __load_local_config
  # service-specific install steps, from IDEA.md
}

case "${1:-}" in
  -h|--help)    __usage; exit 0 ;;
  -v|--version) printf '%s\n' "$VERSION"; exit 0 ;;
  --uninstall)  __uninstall; exit 0 ;;
esac

main "$@"
```

### Rules per section

- **Version header**: `##@Version` comment and `VERSION=` variable must
  match, and both are updated on every functional change to `install.sh`.
- **Global vars**: every path the script writes to is a variable with an
  env-var override and a hardcoded default (`"${VAR:-default}"`) — this is
  what makes the script runnable in a container/CI test as well as on a
  real host.
- **Output helpers**: exactly four roles (log/warn/error/success); color
  via ANSI codes gated on `[ -t 1 ] && [ -z "${NO_COLOR:-}" ]`.
- **`__check_root`**: uses `id -u` (or `$EUID`), not `whoami`; exits with
  a POSIX sysexits code (`EX_NOPERM`=77) and a one-line remediation
  message ("run as root or with sudo").
- **`__detect_distro`**: sources `/etc/os-release` if present (`ID`,
  `VERSION_ID`, `ID_LIKE`), falls back to `/etc/redhat-release` /
  `/etc/debian_version` when `/etc/os-release` is absent. Sets `DISTRO`
  and `DISTRO_VERSION`. Unknown distro is a hard error, not a silent
  guess — the script must not fabricate a package manager.
- **`__usage`**: lists every flag the script accepts, with a one-line
  description each; exits 0.
- **`main()`**: the only place service-specific steps live; kept as a
  short, readable sequence of already-defined function calls — the bulk
  of service logic goes in step functions, not inline in `main`.
- **Flag parsing**: a `case` on `"${1:-}"` handles the informational flags
  (`--help`/`--version`/`--uninstall`) before `main` runs; a script needing
  more than a handful of flags uses a `while [ $# -gt 0 ]; do case "$1" in`
  loop instead — never `getopt`/`getopts` unless the service already
  depends on it, to keep the script portable.

## PART 4 — Distro & Package Abstraction

Borrowed as a convention (not literal code) from `pkmgr`'s per-distro
scripts: package names, service names, and paths differ across distro
families, so every reference to one goes through a small abstraction
layer instead of being written inline at the call site.

- `__detect_distro` classifies the host into a family: `debian`
  (debian/ubuntu/raspbian), `rhel` (rhel/centos/alma/rocky/fedora), `arch`
  (arch/manjaro), `alpine`, `suse`. Anything else is an error.
- A `{NAME}_PKG_*` variable map translates the logical package name to the
  distro-specific one where they differ, e.g.:

  ```bash
  case "$DISTRO_FAMILY" in
    debian) PKG_NGINX="nginx" ;;
    rhel)   PKG_NGINX="nginx" ;;
    arch)   PKG_NGINX="nginx" ;;
    alpine) PKG_NGINX="nginx" ;;
  esac
  ```

  When names genuinely diverge (not this trivial), the map is what
  changes — call sites always read `$PKG_NGINX`, never a literal string.
- `__install_pkg()` / `__remove_pkg()` wrap the family's native manager
  (`apt-get`/`dnf`/`pacman`/`apk`/`zypper`) behind one call each, and are
  idempotent: check-if-installed before installing, no-op if already
  present or already absent.
- `__system_service_enable()` / `__system_service_exists()` wrap
  `systemctl` the same way, so a repo targeting an init-less distro
  (containers, some embedded) can swap the implementation once.
- Optional, on request only: source a small shared-functions library with
  a three-tier fallback (local `functions/` in the repo → a system path →
  a `curl` fetch to a documented URL) rather than duplicating the same
  distro-detection code in every repo. This is an opt-in convention, not a
  requirement — a repo with no shared-library dependency is equally
  correct as long as PART 3/4's rules are met inline.

## PART 5 — Idempotency & Config Layering

Borrowed as a convention (not a literal file list) from `casjay-base`'s
sync/generation pattern: config that the script writes to a host path is
never blindly overwritten — it is written idempotently, with the same
distro-abstraction discipline as packages.

- **Backup before overwrite**: any existing file the script is about to
  replace is copied to `{file}.bak.$(date +%s)` first (or skipped if
  content is already correct — see next point). Never overwrite silently.
- **Write only if different**: before writing a config file or block,
  compare against what would be written; skip the write (and any
  service restart it would trigger) if nothing changed. This is what
  makes repeated runs cheap and safe.
- **State tracking**: a state file at `${{NAME}_STATE_DIR}/install_inventory`
  (or `${{NAME}_CONFIG_DIR}/state.json` for structured state) records
  which steps have completed, via `__skip_if_done "step-name"` /
  `__mark_done "step-name"` — a step already marked done is skipped on
  re-run instead of being re-executed from scratch, unless `--force` is
  passed.
- **Config layering (standalone-by-default, per PART 0)**:
  `__load_local_config()` checks for one marker on the live host:
  `/etc/casjaysdev/**`. That directory is created by casjay-base's own
  bootstrap/sync tooling, on the host itself, when the user's custom
  distro-specific config layout has been applied — its presence means the
  host's real `/etc/**` already holds that layout at the normal, standard
  paths (there is nothing to fetch, copy, or merge from a repo checkout;
  casjay-base already wrote its files straight to `/etc` when it ran).
  `install.sh` never reads from a casjay-base git checkout at runtime.
- **Behavior when the marker is present**: `install.sh` must not clobber
  what's already at its target paths — this is exactly the
  backup-before-overwrite / write-only-if-different discipline above,
  with no separate mechanism needed. If a config file the script would
  normally write already exists (because casjay-base put it there), the
  script treats it as authoritative: skip the write if content already
  differs only by what casjay-base manages, back it up before any
  genuinely-needed change, same as on any other host.
- **Behavior when the marker is absent**: nothing changes — the script
  writes its own hardcoded defaults, per PART 0's standalone-by-default
  rule. This tier is purely a "don't clobber a provisioned host" check,
  never a requirement.
- Which casjay-base distro directory (`alpine/`, `arch/`, `centos/`,
  `debian/`, `fedora/`, `raspbian/`, `ubuntu/`) produced the layout on a
  given host is decided once, by casjay-base's own bootstrap at
  provisioning time — `install.sh` does not re-derive or care which one
  it was; it only checks for the live `/etc/casjaysdev/**` marker.
- **Never** ship a generator step that rewrites file *contents* per distro
  the way `casjay-base/sync.sh` does — that pattern belongs to a
  config-repo generator, not an installer. `install.sh` never writes into
  a casjay-base checkout and never needs one present on disk.

## PART 6 — README.md Canon

Same section order and emoji-header convention as the rest of the
claudemgr family, adapted to a single-script install:

1. 🚀 Welcome / one-line description
2. 📖 Description — what `{Name}` is and what this repo installs
3. ⚡ Installation — the two invocation forms from PART 0
4. ⚙️ Configuration — every `{NAME}_*` env var, with defaults, in a table
5. 🔧 Usage — flags (`--help`, `--uninstall`, …)
6. 📁 Paths — config/log/state directories the script writes to
7. 🔒 Security — what runs as root, what credentials are generated
8. 📋 Requirements — supported distros/families
9. 👤 Author

Facts in the README (defaults, paths, flags) must match `install.sh`
exactly — verified as part of PART 7.

## PART 7 — Verification & Commit

Before every commit:

1. `bash -n install.sh` — syntax check.
2. `script-lint install.sh` (fallback: `shellcheck install.sh`) — zero
   violations.
3. Idempotency check — run `install.sh` twice in a disposable
   container/VM; second run must exit 0 with no unexpected changes.
4. Cross-check every `{NAME}_*` variable referenced in `install.sh`
   appears in the README's Configuration table, and vice versa.
5. Cross-check every flag handled in the `case`/flag-parsing block is
   documented in both `--help` output and the README.
6. Write `{dir}/.git/COMMIT_MESS` from the actual diff, re-read it against
   the diff, then `gitcommit --dir {dir} all`.

### Project Memory (`.claude/memory/`)

Same convention as other claudemgr families: one markdown file per
durable topic (e.g. `service-quirks.md` for install gotchas discovered
after shipping), YAML frontmatter, indexed from a `MEMORY.md`, committed
(never gitignored), same credential-masking rule as everywhere else.

## PART 8 — Examples (from real repos)

- **`scriptmgr/netbird`** — the lean end of the spectrum: POSIX `sh`,
  `__`-prefixed functions, `NB_`-prefixed vars, a `##@Version` header, a
  flat single-script layout, no shared-functions dependency.
- **`scriptmgr/pbx`** — the heavy end: bash, `PKG_*` package-name map,
  `skip_if_done`/`mark_done` idempotency state in
  `/var/lib/pbx/install_inventory`, 32 management scripts installed to
  `/usr/local/bin/pbx-*`, incus-container test workflow, a `/health` JSON
  endpoint.
- **`pkmgr/template/scripts/{debian,arch}.sh`** — the distro-abstraction
  reference: `test_pkg`/`install_pkg`/`remove_pkg` wrapping the native
  package manager, a three-tier shared-functions sourcing fallback
  (local → system path → remote `curl` fetch).
