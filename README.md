# 🤖 claudemgr/mgr

Template specification for `scriptmgr` bootstrap-installer repositories.
Copied verbatim into a `scriptmgr/{name}` repo as `AI.md` — defines the
repo's structure, `install.sh` conventions, distro/package abstraction,
idempotency rules, and commit workflow.

## Templates

| File | Repo family | When to use |
|------|-------------|-------------|
| `SCRIPT.md` | `scriptmgr/{name}` | single-service bash bootstrap installers (netbird, pbx, ispconfig, incus, keycloak, …) |

## Files

| File | Purpose |
|------|---------|
| `SCRIPT.md` | Bootstrap-installer template — source of truth for `scriptmgr` repos (PARTs 0–8) |
| `README.md` | This file |
| `LICENSE.md` | Repository license (WTFPL) |

## Highlights

- Standalone by default: `install.sh` runs to a working install on a bare
  host with zero external config, using hardcoded defaults — never
  requires anything else to be present
- Optional config layering: `install.sh` checks the live host for
  `/etc/casjaysdev/**`, the marker casjay-base's own bootstrap/sync
  leaves behind when the user's custom distro-specific layout has been
  applied to that host. There is no repo checkout to read from — the
  layout is already sitting at its normal `/etc` paths. When the marker
  is present, `install.sh` simply never clobbers what's already there
  (existing backup-before-overwrite / write-only-if-different rules);
  when absent, nothing changes
- Distro/package abstraction borrowed as a convention from `pkmgr`'s
  per-distro scripts (`test_pkg`/`install_pkg`/`remove_pkg`,
  three-tier shared-functions fallback), never as literal shared code
- Idempotency and config-layering discipline borrowed as a convention
  from `casjay-base`'s sync/generation pattern (write-only-if-different,
  backup-before-overwrite, state-file step tracking) — never as a literal
  file list or full config-overlay dependency
- `project_type: script-collection` — no compiled toolchain, no
  Makefile-driven build, no CI/CD by default; test gate is
  `bash -n install.sh` + `script-lint`
- Examples PART excerpted from real repos: `scriptmgr/netbird` (lean,
  POSIX sh), `scriptmgr/pbx` (heavy, bash, 32 management scripts),
  `pkmgr/template/scripts/{debian,arch}.sh` (distro abstraction reference)

## License

This repository (the template itself) is licensed under **WTFPL** — see
[LICENSE.md](LICENSE.md).

Installers generated from this template carry the license declared in
each repo's own `LICENSE.md`.
