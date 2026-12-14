# Troubleshooting and recovery
<!-- Modified by Vezryn Graph contributors for Graph Community v0.2.0 (2026). -->

Start with the exact symptom and the intended installation/profile. Preserve the original claim and source while gathering evidence. Do not erase a hold or replay an uncertain GitHub write to make the display appear healthy.

| Symptom | First useful check | Next step |
| --- | --- | --- |
| The local check fails | Read the exact failure from the [accounts-free check](https://github.com/Vezryn-LLC/graph-community/blob/main/QUICKSTART.md#local-check-without-accounts-or-services). | Compare intended payload/manifest and native prerequisites. A modified artifact is different from a qualified clean release. |
| Native launch refuses the working directory | Run `python3 -B graph_update.py version --json` in the runtime root. Check for `native_git_context` of `clean` and compare the commit and manifest. | Follow [native setup](https://github.com/Vezryn-LLC/graph-community/blob/main/QUICKSTART.md#prepare-for-native-work). Preserve the failed attempt and verify session ownership before retrying. |
| No issue is picked | Confirm the selected profile's enrollment and the issue's current lifecycle/dependencies. | Check [Enrollment and readiness](https://github.com/Vezryn-LLC/graph-community/wiki/Enrollment-and-Readiness) and [queue diagnostics](#ready-label-but-no-dispatch) before changing labels or claims. |
| Capabilities report available, but a task cannot run | Read the operation's diagnostic and exact native-host/client requirements. | Availability describes an implemented adapter, not authentication, trusted hooks, account entitlement or tested host support. |
| A service will not start or stop | Use the [platform-specific status and control instructions](https://github.com/Vezryn-LLC/graph-community/blob/main/PLATFORMS.md) from the same source/profile. | Resolve manager access or foreign/modified installation evidence. Never kill a surviving coordinator to bypass its ownership lock. |
| A restart reports uncertain ownership or a journal hold | Read the prior issue claim, current PR, surviving native session and source disposition. | Reconcile actual effects and resume the existing owner where verified; leave ambiguous or resumable work intact. |
| A worker exits but the issue is open | Read the issue's latest blocker, PR and operational acceptance. | An exit code is not delivery. Complete the exact next step through the existing workflow. |
| Removal is refused | Check documented idle, ownership and installation conditions. | Uninstall preserves source/state; do not delete worktrees or journals to force it through. |

The [architecture](https://github.com/Vezryn-LLC/graph-community/blob/main/ARCHITECTURE.md) explains pending scope, inherited ownership and conservative recovery. [PLATFORMS.md](https://github.com/Vezryn-LLC/graph-community/blob/main/PLATFORMS.md) distinguishes Linux, macOS arm64 and native Windows evidence. The macOS and Windows adapters remain experimental. Windows startup is manual. Windows and Linux reboot recovery remain unverified. Updates are manual.

## Report a useful problem

Include version or commit/manifest digest, OS, Python/native client versions, expected versus observed behavior and a minimal reproduction. Redact credentials, private repository contents and operational logs before posting a public issue. Follow [CONTRIBUTING.md](https://github.com/Vezryn-LLC/graph-community/blob/main/CONTRIBUTING.md) for ordinary reports and [SECURITY.md](https://github.com/Vezryn-LLC/graph-community/blob/main/SECURITY.md) for confidential vulnerabilities.

Do not publish personal paths or raw runtime state to explain a failure. Say what is unverified and retain the sensitive evidence privately.

## Ready label but no dispatch

In v0.2.0, run `python3 -B watcher.py queue --explain --json` from the runtime root with your authenticated GitHub CLI. This read-only check uses [bounded GitHub reads](https://github.com/Vezryn-LLC/graph-community/blob/main/QUICKSTART.md#look-at-current-candidates-without-dispatch). Inspect each candidate's `explanation.classification` and `explanation.reasons`.

- `candidate` means the check saw no blocker. The coordinator still verifies ownership, dependencies, source and authority before claiming work.
- `blocked` means the check found a conflict, such as an open prerequisite or closing PR. Check current labels and linked records before acting.
- `unknown` means evidence is missing or needs reconciliation. Check for an existing claim or incomplete reads. If access failed, run `python3 -B watcher.py repo check` privately.

An incomplete snapshot exits with code 1. A failed repository read leaves its candidate count unknown. The v0.1.2 source also supports `queue --explain`. For v0.1.1, which lacks it, follow the documentation for that version.

For local recovery evidence, replace `example/project#1` with the issue reference. Run `python3 -B watcher.py status --issue example/project#1`
and `python3 -B watcher.py report --issue example/project#1` with the original
private profile. Preserve the latest complete records and [check upgrade
compatibility](https://github.com/Vezryn-LLC/graph-community/blob/main/QUICKSTART.md#preserve-work-across-upgrades)
before switching readers.

## Why a claimed issue can be missing from a report

In v0.2.0 the watcher records the issues it knows about when it starts a coordinator. The coordinator can discover more work while it runs. For example, a maintainer marks an issue ready during a run, the coordinator claims it and a worker delivers the result. The row for that run can be absent from `report --issue` even when the unfiltered report shows a worker start and stop. An earlier check of the same issue can still appear.

Run `python3 -B watcher.py report --json` with the same profile to compare the time window. [Worker counts cover the whole run](https://github.com/Vezryn-LLC/graph-community/blob/v0.2.0/QUICKSTART.md#inspect-local-activity). To establish what happened, match the original claim to the native worker, checkout, branch, commit and actual GitHub result. A worker name or similar timestamp alone cannot establish that link. A missing report row never authorizes a retry.

## When a deferred issue returns for recovery

A new ready event on a previously held issue can ask Graph to check prior work. It does not grant a new claim. If there was a previous assignment, reconcile its owner, work in progress and publication before resuming it. Keep uncertain source intact.

For an operator pause on **unassigned** work, verify the original coordinator exited and there was no claim, launch, allocated source, competing PR or unmet dependency. Allow the running watcher to observe the withdrawal from readiness during the pause. Check `status --issue` and the live queue before restoring eligibility. A quick label change can leave the earlier hold in place. If any evidence is missing, keep the issue with the operator for reconciliation.
