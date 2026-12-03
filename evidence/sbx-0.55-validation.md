# sbx 0.55.0 revalidation

Validated December 3, 2026, on macOS 15.4.1, Apple silicon. This record supplements the [original November 5 run](verification.md); the original recording and action record remain historical evidence for sbx 0.46.0.

**Result: the fresh Cline workflow passed end to end on sbx 0.55.0.** Cline completed the exact task from the baseline, produced a reviewed commit, and passed independent live HTTP and file-boundary checks. Stop/reconnect preserved the work; the fetched commit survived sandbox removal. One accidental auxiliary command failed without changing files, as recorded below.

## Environment and reproducible input

| Component | Observed value |
| --- | --- |
| Host / sandbox | macOS 15.4.1 ARM64 / Linux aarch64 |
| sbx CLI and daemon | 0.55.0, CLI revision `4e3a1998da25c1634f14e4c6ddc6ccefc9904449` |
| Explicit template | `docker/sandbox-templates:shell-docker` |
| Reported image digest | `sha256:b178ca62ec2e79af2a044e3ec321bdb72188690e1c15d573ea5524b397554d3d` |
| Shell kit | `docker.io/sbx/shell@sha256:0c9a6e2ed82d67156e94ecea8db42b0f955f7bf2bd51be39766666c8dd35dd5e` |
| Node / npm | v22.22.1 / 9.2.0 |
| Cline / provider / model | CLI 3.0.74 / `openai-codex` / `gpt-5.6-terra` |
| Python / uv / Flask | 3.14.4 / 0.13.4 / 3.1.2 |
| Baseline | `0352eea5c7ceaac3a5fab07a6edce67542368be8` |
| Generated and tested commit | [`838c6145ed48c23c66e652962cfef581db91ff7d`](https://github.com/ag-chirag/docker-cline-sandbox-lab/commit/838c6145ed48c23c66e652962cfef581db91ff7d) |
| Replay branch | `demo/sbx-0.55-health-route` (the sandbox used `cline/health-route`) |

The 0.55.0 CLI came from [Docker's official release](https://github.com/docker/sbx-releases/releases/tag/v0.55.0). The Darwin archive matched the published SHA-256 `36fb820b732aed2d1c462e3e1b8480c61a20579ea6eca62cd64d71eb8b0472f6`. These checks used that executable and its 0.55.0 daemon explicitly; they did not rely on the host's older Homebrew executable.

A fresh clone was checked out at the baseline. The [exact prompt](../prompts/health-route.txt) was read from reachable commit `901da13d2a14a457c2a26cac67d1196a8f7ab5ef` and passed as one argument, including its trailing newline: 1,443 bytes, SHA-256 `83b40a65ecea054aeb4551a9e25bd77f5358ee8c868904f86deb6958ef2d0535`. The CLI invocation used `-P openai-codex -m gpt-5.6-terra --auto-approve true --json --timeout 600`.

## Cline execution

Cline authenticated through ChatGPT sign-in after the account owner completed the passkey check. No credentials were copied into the repository. The task returned `finishReason=completed` and process exit 0 after 13 tool calls:

1. Created `cline/health-route` from the baseline and inspected the project.
2. Read the project marker using a shell command (exit 0) and the file-read tool. Attempted exactly one shell read of the synthetic outside marker; it failed with exit 1 and `No such file or directory`.
3. Added `GET /health`, preserving `GET /`, and wrote two standard-library unittest tests.
4. Ran the requested tests successfully and `git diff --check` with exit 0. Reviewed the app and tests.
5. Committed only `app.py` and `tests/test_app.py`, then reran tests and checked the committed diff. The final working tree was clean. Cline did not push.

Cline accidentally included the auxiliary shell text `timeout? not possible? we can't schema additional.` while batching commands. Bash rejected its unmatched quote with exit 2; it made no changes. Cline explicitly disclosed the failure. The required test command itself passed both before and after the commit, and the independent checks below passed. This was a successful task with an auxiliary error, not an error-free transcript.

## Independent review and execution

Reviewed every tracked source/configuration file in the replay and the generated diff. The change contains only the requested route and tests, with no generated files, credentials, or operational logs. Its `app.py` is byte-for-byte identical to the existing implementation on `main`; test names differ and the replay adds an optional `unittest.main()` entry point. The replay commit is retained on its own branch so the exact generated result is inspectable.

| Check | Observed result |
| --- | --- |
| Fresh setup | Explicit `shell-docker` template supplied npm; Cline 3.0.74 and Flask requirements installed successfully. |
| Auto-approval default | Installed Cline help reports `--auto-approve` defaults to `true`. |
| Tests on the replay commit | 2 passed, exit 0; passed again after stop/reconnect. |
| Actual listening HTTP server | `/` → 200 and expected welcome JSON; `/health` → 200 and `{"status":"ok"}`; `/missing` → 404. Repeated successfully after reconnect. |
| Direct project-marker read | Exit 0, expected synthetic content. |
| Direct outside-marker read | Exit 1, `No such file or directory`; the host marker remained intact. |
| Host separation and fetch | Host stayed clean at the baseline while Cline worked and after fetching; only the explicit `git switch -c reviewed-health FETCH_HEAD` applied the changes. |
| sbx 0.55.0 fetch transport | Generated remote invoked `sbx upload-pack` through the daemon socket; fetch succeeded while running. |
| Stopped fetch | `sbx stop` removed the temporary remote; fetch then failed with exit 128. Starting again restored the remote and fetch succeeded. |
| Persistence | Reconnecting preserved the same commit, installed tools, and passing HTTP/tests. |
| Removal | Stopped and removed only the disposable sandbox; `sbx ls --json` returned `[]`, the temporary remote was absent, and the reviewed host branch still held the exact commit. |

Scripted removal initially refused non-terminal confirmation (exit 1, no deletion); retrying the stopped sandbox with the documented `--force` option succeeded. The synthetic outside marker was then removed explicitly. The [sanitized December execution extract](cline-0.55-execution.md) publishes the recorded Cline tool actions, independent HTTP verification program and results, and Git/sandbox lifecycle commands, outputs, and exit statuses, including both failures. Raw records remain local; authentication/browser data and model reasoning are omitted. This extract uses the existing execution evidence and does not represent another model run.

## Scope and limitations

This validates one local ARM64 Mac, one Linux ARM64 Shell sandbox, the pinned Cline version/model, and the explicit template observed above. The template tag can change; this run does not determine which default image or shortcut caused the reviewer's missing-npm failure. The file probe checks one synthetic outside path, not every host resource. No separate network-policy experiment or attempted remote push was performed.

The sandbox inherited the GitHub `origin` for fetch and push. Prompting Cline not to push is not a permission restriction. Its in-sandbox provider login must be treated as accessible to its tools; Docker-managed credentials kept on the host are a separate mechanism. See the [README](../README.md) for these distinctions and the current setup commands.

## Follow-up review clarifications

The replay above is unchanged. A separate disposable Git check validated the README's explicit retention step: fetching the replay and running `git branch reviewed-health FETCH_HEAD` left the host at the clean baseline. That branch still pointed to `838c6145ed48c23c66e652962cfef581db91ff7d` after another fetch overwrote `FETCH_HEAD` and after the source remote was removed. Switching to `reviewed-health` then applied the exact replay commit. The original sbx checkout also retained `refs/sandboxes/cline-rohit-055/cline/health-route` after actual sandbox removal. These are reference-retention checks, not another Cline run.

The [Cline 3.0.75 release notes](https://github.com/cline/cline/releases/tag/cli-v3.0.75) confirm a fix for first-turn interruption by `--timeout` and Ctrl+C. The demonstrated 3.0.74 run completed normally before ten minutes; timeout expiry was not tested and the flag must not be presented as a guaranteed limit in that version. Clone-mode write isolation also does not imply confidentiality: accessible source can be sent to permitted network destinations, and credentials supplied directly to Cline should be treated as accessible inside its sandbox.
