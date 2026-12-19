# Tooling Standards

## Addresses

- Prefer configured DNS, then Tailscale IP, then local hostname, then raw IP,
  honouring explicitly supplied endpoints and what the client can reach.
- Keep the real scheme, port and path; prefer HTTPS only where it is supported.
  Use absolute URLs where a browser or credential field needs them and keep
  host fields in their required format.

## Containers

- Start Dockerfiles with `# syntax=docker/dockerfile:1`.
- Take OCI labels from `docker/metadata-action`.
- Add a `.dockerignore` only where context size or cache busting matters.

## GitHub Actions

- Keep checks fast and single-layered: run independent jobs in parallel, group
  concurrency by workflow and ref (cancelling superseded runs, never release
  tag runs), and never run a validator both directly and through a nested task.
- Scope secrets to the steps that need them and set `persist-credentials: false`
  on checkout.
- Prefer always building or `paths-ignore` over custom change detection.
- Split jobs or shard suites only when they take more than a few minutes.
- Gate image publication by building with `load` and smoke-testing, then
  pushing from the builder cache; push no candidate tags and add no image
  vulnerability scan.
- Build multi-architecture images without QEMU, by cross-compiling from
  `--platform=$BUILDPLATFORM` or using native runners.
- Add caches only where they measurably shorten runs, keyed on the version that
  determines their contents.
- Add no CodeQL default setup or other per-push scanners unless requested; they
  use runner time without gating merges. Identify required checks before
  enabling auto-merge.

## Hk

- Use Hk for Git hooks in `hk.pkl`, with builtins where they exist; Mise
  provides the tools they run. Skip hooks in small static repositories unless
  they prevent a realistic error.
- Match step file patterns to formatter coverage, checking ignore files first.
- Schema validators and semantic linters complement each other.

## Ignore Rules

- Ignore only generated, secret, cache, state or local-configuration paths the
  project actually produces, with narrow patterns and trailing slashes for
  directories. Skip anything global excludes already cover.
- Do not ignore an artefact the project should not produce; leaving it visible
  exposes the problem.

## Mise

- Prefer Mise for tasks and npm for package-specific operations. Inherit global
  Mise tools and tasks, declaring only project-specific tools; override a
  global tool only for real compatibility, preferring a compatible system
  install (`system`).
- Use Oxfmt with defaults for supported formats, configured only for a real need
  such as ignoring generated files.
- Keep single-command `run` values inline; write several commands as a multiline
  string, one per line, not chained with `&&` or `;`.
- Use a small task vocabulary such as `check`, `fmt` and `setup`. Add a task
  only for several commands or one the shared tasks lack. Sort dependency tasks
  within their lifecycle section.

## Renovate

- `dotfiles/renovate/default.json5` owns the shared presets and the pin comment
  format.
- Pin fetched source without a suitable release to an immutable revision,
  without checksums.
- Rely on native and shared managers. Add a local regex manager only for a
  value they cannot update with its version, such as a required checksum. Group
  pins that must change together and keep compatibility holds and release-age
  policies.
- Use the hosted Renovate app and shared presets. Add no local Renovate or Mise
  update tasks.
- `check:updates` validates the configuration; confirm on the Dependency
  Dashboard that each dependency is detected and resolves the expected version.

## Tests & Dependencies

- Use the smallest test framework the actual tests need; keep a larger one only
  for concrete value such as fixtures or integration tests.
- Trace a vulnerable transitive dependency to the tool that needs it; remove an
  unnecessary tool rather than maintaining its tree.
- A tool's footprint includes its declarations, lockfiles and CI setup; check
  the resolved graph after removing one.

## Versions & Pinning

- Use major tags for GitHub Actions (or an Action's default branch where it
  publishes no major tag), `latest` for CI and Mise tools unless one must be
  held back (say why in a one-line comment), and exact versions for deployed
  images, charts and providers.
- Provider compatibility ranges are fine when a committed lockfile pins exact
  versions. Never pin digests or Action SHAs, except `latest@sha256:` for an
  image that publishes only `latest`. Keep lockfiles and let Renovate update
  pins.
