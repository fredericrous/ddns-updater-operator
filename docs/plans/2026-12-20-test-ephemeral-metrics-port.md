---
status: active
branch: prog/follow-ups/f281-ddns-controller-test-fixed-metrics-port
ticket: decisions:follow-ups/f281-ddns-controller-test-fixed-metrics-port
repos: [ddns-updater-operator]
phases: [1]
---
# The controller test binds an ephemeral metrics port

## Goal

The controller suite's manager binds a port the OS chooses for metrics, so the
suite passes while another process holds `:8080`.

## Steps

1. `controllers/suite_test.go`: pass `Metrics: metricsserver.Options{BindAddress: ":0"}` to `ctrl.NewManager` (controller-runtime v0.22 defaults to `:8080`).

## Non-goals

No change to `main.go` or the `:8080` production default.

## Verification

1. input: a listener on `:8080`, then `KUBEBUILDER_ASSETS="$(make -s envtest-assets)" go test ./controllers/` → expected: passes → actual: recorded after the run.
2. input: the same on the unchanged suite → expected: fails on the bind → actual: recorded after the run.
