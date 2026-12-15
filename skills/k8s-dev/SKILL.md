---
name: k8s-dev
description: >
  Use when the same build/test/analyze command will be run more than once in a
  session — iterating on a fix, checking before every push, or working through
  a failing test. k8s-dev keeps ONE pod warm and execs into it, so the
  toolchain is set up once instead of on every run. For a single one-off
  command, use k8s-run instead.
---

# k8s-dev — a warm pod for repeated checks

`k8s-run` is one-shot: every invocation starts a cold pod. That is right for a
single build and wrong for a check you want to run before every push, because
the setup cost is paid every time. For a Flutter project that meant minutes of
SDK preparation to save seconds of analysis — so in practice the check got
skipped, and CI found the mistakes instead.

`k8s-dev` keeps one pod alive and runs commands inside it.

## When to use which

| | |
|---|---|
| **k8s-run** | one command, once — a release build, a full suite before merging |
| **k8s-dev** | the same command repeatedly — analyze before each push, iterating on a failure |

If you would stop the pod right after one command, you wanted `k8s-run`.

## Usage

```sh
k8s-dev start --image IMAGE [--dir RELDIR] [--ttl SEC] [--setup CMD]
k8s-dev exec  'command'
k8s-dev stop
k8s-dev status
```

`start` is idempotent — if the pod is already running it is reused, so it is
safe to call again without checking.

## Idle timeout — leave the pod running

PID 1 is a watchdog, not a `sleep`. Each `exec` touches a heartbeat, so an
active session keeps the pod alive and an abandoned one exits on its own after
`--ttl` seconds of no `exec` (default 3600).

**Do not `k8s-dev stop` after a check.** The whole point is that the next
check finds the pod warm; stopping it means the next `start` pays the full
setup again. An idle pod costs almost nothing — it is a shell loop sleeping —
so let the TTL clean it up. Stop it only when the user asks, or when you need
a fresh pod (different image, broken state).

Don't pass a shorter `--ttl` than the default either; an hour of idle covers
a review break or a long think between edits.

## Keep the toolchain inside the pod

Install SDKs into the pod's own filesystem (`/opt/...`), not into
`/data/workspace`. The workspace PVC is shared and network-backed, which causes
two distinct problems:

- **Lock contention.** Some toolchains lock their install directory — Flutter
  does. `flock` misbehaves over that filesystem, so a lock left by a killed pod
  is never released and every later pod waits on a holder that no longer
  exists.
- **Per-file latency.** Copying an SDK as loose files is dominated by file
  count, not size. Best is an image that already carries the SDK at the
  version you need. Failing that, cache it on the PVC as a **tarball** and
  extract it into the pod: 315MB extracts in ~6s where the same tree copied
  loose took 41s and grew worse as its cache filled.

## Unpacking archives as root

If a toolchain fails extracting its own artefacts with
`tar: Cannot change ownership to uid ...`, set `TAR_OPTIONS=--no-same-owner`.
GNU tar reads it from the environment, so it applies to tar calls made by the
toolchain itself, which you cannot otherwise reach.

## Worked example — Flutter analyze on Stitches

Use the homelab Flutter image, `ghcr.io/sm-merlot/flutter:<version>` (built
by sm-merlot/ci-images for every stable release). It carries the SDK at
`/opt/flutter`, already in the pod's own filesystem, so there is no SDK to
copy or unpack. Take the version from the repo's pin (Stitches:
`FLUTTER_VERSION` in `.github/workflows/test.yml`, the same tag its CI jobs
use as `container:`).

```sh
k8s-dev start --image ghcr.io/sm-merlot/flutter:3.50.0 --dir stitches

k8s-dev exec 'export TAR_OPTIONS=--no-same-owner; flutter pub get --enforce-lockfile'

k8s-dev exec 'flutter analyze lib'
```

The first exec must run `pub get`: `.dart_tool/package_config.json` on the
PVC may point at another SDK, and `analyze` then "succeeds" fast with
thousands of bogus `Undefined class` errors.

No `stop` at the end: the pod stays warm for the next check and expires
itself after an hour idle.

Measured with the older tarball setup: 29s of setup once, then analyze in 20s and 12s as the analysis server
warms — against roughly 80s of CI that also requires a push first.
