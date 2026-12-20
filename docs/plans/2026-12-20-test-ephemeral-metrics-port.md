---
status: done
branch: prog/follow-ups/f281-ddns-controller-test-fixed-metrics-port
ticket: decisions:follow-ups/f281-ddns-controller-test-fixed-metrics-port
repos: [ddns-updater-operator]
phases: [1]
plan-id: p-01MA8PBP6BKG0PQKKEN5CJSPC3
---
# The controller test binds an ephemeral metrics port

## Review panel

none — approve if a loopback ephemeral bind is the right fix for the clash.
📍 ddns-updater-operator · 1 phase · next: Phase 1. Panel: backend, lang:go, tui, unix (sonnet-5-5).
**Changed by review:** bind narrowed to `127.0.0.1:0`; import path named; no-regression-guard noted.
**Verdicts:** 4 approve (backend approve-with-changes); 0 carried; words 203 → 230; remove 0, merge 0.

## Goal

The controller suite's manager binds a port the OS chooses for metrics, so the
suite passes while another process holds `:8080`.

## Steps

1. `controllers/suite_test.go`: pass `Metrics: metricsserver.Options{BindAddress: "127.0.0.1:0"}` (import `metricsserver "sigs.k8s.io/controller-runtime/pkg/metrics/server"`) to `ctrl.NewManager`: loopback only, port chosen by the OS (controller-runtime v0.22 defaults to `:8080`).



## Phases

- [x] Phase 1 — pass an ephemeral metrics bind address to the manager in `controllers/suite_test.go`

## Picture

```
suite manager --Metrics 127.0.0.1:0--> OS picks a free port --> no clash with :8080
```

The test manager asks the OS for its metrics port, so a process on `:8080` no longer matters.

## Non-goals

No change to `main.go` or the `:8080` production default. No regression test guards the ephemeral bind: a revert shows only when `:8080` is held.

## Code review
- ddns-updater-operator: none — one-line test fixture change; implementation-review, backend and lang:go reviewers already approved this tree (8db2645c29f0)

## Verification

1. input: a listener on `:8080`, then `KUBEBUILDER_ASSETS="$(make -s envtest-assets)" go test ./controllers/` → expected: passes → actual: `ok` in 37.3s with a dual-stack listener on `*:8080`, on the `127.0.0.1:0` build.
2. input: the same on the unchanged suite → expected: fails on the bind → actual: 3 of 3 specs failed, `listen tcp :8080: bind: address already in use`. (An IPv4-only listener on 0.0.0.0:8080 does not clash on macOS, so the listener must be dual-stack.)


## Full reviews (reference)

- backend: approve-with-changes, 3 low, 1 new low (stale timing), all applied.
- lang:go: approve; import named.
- tui: approve; no output change.
- unix: approve; loopback bind taken.

<!-- panel: repos=ddns-updater-operator -->
