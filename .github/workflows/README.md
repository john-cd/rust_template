# GitHub Actions workflows

<!-- workflow-operations-reference:start -->

<!-- TODO Reviewed ??-??-2026. -->

## Workflow operations reference

The workflow YAML files own execution behavior. Their inline comments explain the purpose and
the boundaries that must survive future refactoring. This reference records the current job map;
repository-level Actions enable/disable settings remain independent of these tracked definitions.

### Changes in this review

- container.yml: Added branch-scoped concurrency with obsolete-run cancellation.

### [Rust CI](ci.yml)

Events: `push, pull_request, workflow_dispatch, schedule`. Branch/path filters and manual defaults are defined in the linked file.

| Job           | Runs on / reuse    | Dependencies | Guard                             | Main checks or side effects                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------- | ------------------ | ------------ | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| validate      | "${{ matrix.os }}" | []           | Successful dependencies (default) | Checkout; Load shared tool versions; Install Rust toolchain; Check minimum Rust version; Install Rust formatter toolchain; Configure sccache with GitHub Actions cache; Install cargo-binstall; Install development tools; Check Rust formatting; cargo make ci-rust; Upload nextest report                                                                                                                                                                                                          |
| documentation | "ubuntu-latest"    | []           | Successful dependencies (default) | actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1; Load shared tool versions; Install project Rust toolchain; Install Rust formatter toolchain; Install cargo-binstall; Install documentation tools; Install Zola; Install cargo-generate; Smoke test generated workspace; cargo make format-check; cargo make typos; cargo make links; Validate GitHub Actions workflow; cargo make zizmor; Validate devcontainer Compose configuration; cargo make website-check; cargo make website-build |

### [Container smoke](container.yml)

Events: `workflow_dispatch`. Branch/path filters and manual defaults are defined in the linked file.

| Job        | Runs on / reuse | Dependencies | Guard                             | Main checks or side effects                                                                                                                             |
| ---------- | --------------- | ------------ | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| production | "ubuntu-latest" | []           | Successful dependencies (default) | Check out; Set up Docker Buildx; Build development image; Smoke test pinned development tools; Build production image; Smoke test production executable |

### Caches, permissions and failures

- Keep package downloads and compiler outputs separate. Match cache keys to compiler, OS, dependency locks, build profiles and features; a cache is an optimization, not a prerequisite for correctness.
- Matrix jobs start on separate machines. Build/test commands in one job reuse local outputs; moving them to separate jobs requires an explicit compatible artifact handoff.
- Read-only validation and live publication have different lifecycles. Preserve existing credentials, event/ref conditions, environments and non-cancelling deployment groups.
- Timeouts bound hung or unexpectedly expensive runs. Diagnose a timeout before increasing it; never convert a failed check into an unconditional success.
- A queued/disabled/billing-blocked run is not a passed check. Record hosted results separately from local workflow parsing/format validation.

### Local validation

```sh
actionlint
git diff --check
```

Use the repository formatter for edited YAML/Markdown. Run the commands named by the affected
jobs when their executable behavior changes; platform/container/credential-dependent checks
must be reported at the scope actually executed. Do not run publishing commands merely to test
a comment or validation-only change.

<!-- workflow-operations-reference:end -->
