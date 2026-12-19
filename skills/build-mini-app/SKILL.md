---
name: build-mini-app
description: Build and publish small self-hosted apps through Kubelab, from Simon Willison-style browser tools to apps with shared persistent data, APIs and secret links. Choose a simple stack and handle backend, DNS and access as needed.
---

# Build Mini Apps

Turn a requested tool into a working app and, when authorised, a verified URL.
Read `minilab/AGENTS.md` and `kubelab/AGENTS.md` first—they own app layout,
routing, storage, secrets and delivery.

## Stack

Choose the simplest stack for the behaviour and audience; do not add a backend
to a tool that works in the browser.

- **Minilab browser-only:** follow Add An App in `minilab/README.md`. Related
  static tools can share a site; apps with separate data or access stay
  separate.
- **Minilab backend:** start from the closest app in `minilab/apps`, copying
  only what it needs. Use Minilab's shared PocketBase
  (`pocketbase.mini.excloo.com`) as documented in `minilab/README.md` when it
  fits.

| Recipe          | Useful When                                                                    |
| --------------- | ------------------------------------------------------------------------------ |
| Browser storage | Data can stay on one device.                                                   |
| PocketBase      | Built-in accounts, collection APIs, uploads, realtime or admin replace code.   |
| PostgreSQL      | Several replicas or concurrent writers; use the existing CloudNativePG setup.  |
| Small server    | Custom validation, integrations or transformations; Node.js, Go or Python fit. |
| SQLite          | One instance needs transactional persistence.                                  |

Keep UI and API on one origin and credentials server-side. For standalone
PocketBase outside Minilab, use an app-scoped instance and commit migrations.
In all PocketBase apps, keep administration private and define collection rules
explicitly—sign-in alone does not restrict record access.

## Access

Reachability and authorisation are separate decisions. Keep existing choices;
otherwise default to private.

- **Account:** the backend's built-in auth, or Pocket ID for shared sign-in.
  Protect API routes as well as pages; never trust headers without a verified
  authenticating proxy.
- **Public:** anonymous access is deliberate; define what is public. Public DNS
  does not imply anonymous data access.
- **Secret Link:** a random high-entropy editing URL grants access; keep this
  model where it exists without adding an account gate. Isolate records by
  link, never list them, suppress referrers and caching, keep real links out of
  logs/monitoring/reports and use dummy links in tests.

## Verify & Deliver

- Exercise the requested behaviour, including denied access. For persistent apps,
  check two clients, data isolation, concurrent edits and persistence across a
  restart.
- Render changed Kustomizations and Helm releases and inspect routes, storage,
  probes and secret references.
- Do not report a local app as deployed. After merge, verify DNS, TLS, Flux,
  workload health and the main workflow from the intended network (including
  confirming public access is gone when moving private). Report only the
  landing URL, never an editing link.
