# sbx 0.55.0 revalidation

Checked December 3, 2026, on macOS 15.4.1, Apple silicon. This record supplements the [original November 5 run](verification.md); it does not replace that run's versions or raw results.

**Status: setup and direct controls passed; the fresh Cline coding task is pending authentication.** The new sandbox reached the account's passkey challenge during `cline auth -p openai-codex`. The full agent task, its new commit, and stop/reconnect/removal checks have not yet been executed on 0.55.0. Do not cite this record as a completed end-to-end Cline run.

## Environment

| Component | Observed value |
| --- | --- |
| sbx CLI and daemon | 0.55.0, CLI revision `4e3a1998da25c1634f14e4c6ddc6ccefc9904449` |
| Explicit template | `docker/sandbox-templates:shell-docker` |
| Reported image digest | `sha256:b178ca62ec2e79af2a044e3ec321bdb72188690e1c15d573ea5524b397554d3d` |
| Shell kit | `docker.io/sbx/shell@sha256:0c9a6e2ed82d67156e94ecea8db42b0f955f7bf2bd51be39766666c8dd35dd5e` |
| Node / npm | v22.22.1 / 9.2.0 |
| Cline CLI | 3.0.74 |
| Python / uv / Flask | 3.14.4 / 0.13.4 / 3.1.2 |
| Baseline | `0352eea5c7ceaac3a5fab07a6edce67542368be8` |

The 0.55.0 CLI was downloaded from [Docker's official release](https://github.com/docker/sbx-releases/releases/tag/v0.55.0); the Darwin archive matched the published SHA-256 `36fb820b732aed2d1c462e3e1b8480c61a20579ea6eca62cd64d71eb8b0472f6`. The host's Homebrew 0.46.0 executable was not replaced. All checks below used the downloaded 0.55.0 executable and its 0.55.0 daemon explicitly.

## Executed checks

- **PASS — fresh setup:** cloned the published repository, switched to the baseline, created a local `--clone` Shell sandbox with the explicit `shell-docker` template, installed Cline 3.0.74 with npm, and installed Flask requirements into `.venv` with uv. No `npm: command not found` occurred with this template. This does not establish which default image or shortcut caused the reviewer's failure.
- **PASS — CLI default:** installed Cline 3.0.74 help reports `--auto-approve <boolean>` defaults to `true`; an explicit `--auto-approve true` documents that selection.
- **PASS — clone and fetch controls:** the sandbox and host remained at the baseline with clean working trees. Fetching the baseline through the generated sandbox remote succeeded. Its `uploadpack` configuration invokes `sbx upload-pack` through the daemon socket, not a legacy TCP Git listener. The sandbox also inherited the public GitHub `origin` for fetch and push; no push was attempted.
- **PASS — direct file controls:** the sandbox shell read `project-marker.txt`; reading the synthetic host marker under `/private/tmp/docker-cline-sandbox-boundary/` failed with exit 1 and `No such file or directory`. The marker existed on the host. These are direct shell observations, not a new Cline file-read attempt.
- **PASS — existing application regression:** separately ran the published application on host Python 3.12.14. Both unit tests passed; actual listening HTTP requests returned the expected JSON with 200 for `/` and `/health`, and 404 for `/missing`. The application and tests were unchanged from `6cf52f3ceb0b8c2d73d5cc2ce50886aff1bb5195`. This is not a substitute for the pending fresh Cline task.
- **PASS — replay reference:** prompt commit `901da13d2a14a457c2a26cac67d1196a8f7ab5ef` is reachable in the fresh clone and yields the expected SHA-256 `83b40a65ecea054aeb4551a9e25bd77f5358ee8c868904f86deb6958ef2d0535`.

## Remaining work

Complete provider sign-in, run the exact prompt from the baseline, review the generated changes, rerun the application HTTP and file controls, and verify stop/reconnect/fetch/removal behavior. Record the actual model, generated commit, and results here before claiming the whole demo passes on 0.55.0. Authentication credentials and raw operational records must remain outside this repository.
