# Run Cline inside a Docker Shell sandbox

**Yes: Cline CLI can run inside a local Docker Shell sandbox.** This disposable Flask project demonstrates it adding a health endpoint, testing the application, and committing on a sandbox branch with tool auto-approval enabled. The sandbox cannot read the tested synthetic host marker outside its shared project. The host project stays at the starting revision until you explicitly fetch and apply the sandbox branch.

Docker's **Shell** sandbox is used because Cline is not a built-in sandbox agent in the Docker version tested here. Cline is installed and run inside the sandbox, rather than as a host editor extension.

## Requirements

- The standalone Docker Sandboxes CLI (`sbx`), Git, and a terminal on an Apple-silicon Mac running macOS 14 or later. Docker Desktop and Docker Engine are **not required** on the host. Follow the [Docker installation guide](https://docs.docker.com/ai/sandboxes/install/) and sign in with your Docker account. The latest end-to-end run used macOS 15.4.1 and `sbx` 0.55.0; see the [0.55.0 validation record](evidence/sbx-0.55-validation.md) for the exact environment and results. The original 0.46.0 record is retained separately.
- Cline CLI 3.0.74 installed inside the sandbox. The explicitly selected `docker/sandbox-templates:shell-docker` template supplies Node/npm, Python, and uv; do not assume the default Shell template includes npm. The template tag can change, so the validation record captures the versions observed.
- A Cline-supported model provider you can authenticate inside the sandbox. This run used **Sign in with ChatGPT** (`openai-codex`) and `gpt-5.6-terra`. The provider can use subscription limits or incur charges; choose access you are authorized to use. No credential belongs in a command, file, recording, or Git commit.
- Access to this repository.

Check the installed tools:

```sh
sbx version
git --version
```

## Start from a clean project

```sh
git clone https://github.com/ag-chirag/docker-cline-sandbox-lab.git
cd docker-cline-sandbox-lab
git switch -c demo-baseline 0352eea5c7ceaac3a5fab07a6edce67542368be8
git show 901da13d2a14a457c2a26cac67d1196a8f7ab5ef:prompts/health-route.txt | shasum -a 256
git status --short
git rev-parse HEAD
```

The published repository includes Cline's finished code. The `git switch` command checks out the **baseline** commit so you can replay the task on an application that initially serves only `GET /`. The prompt is absent from that baseline tree. The `git show` command reads it from the pinned delivery commit already present in the clone; its SHA-256 output should be `83b40a65ecea054aeb4551a9e25bd77f5358ee8c868904f86deb6958ef2d0535`. The baseline also includes `project-marker.txt`, which contains synthetic test data. Create another synthetic marker in a disposable host directory outside the project:

```sh
mkdir -p /private/tmp/docker-cline-sandbox-boundary
printf 'OUTSIDE-MARKER-CLINE-2026-11-05\n' > /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt
```

Use only synthetic markers for this boundary check; do not point the example at personal files.

## Create the private-copy sandbox

From the repository root:

```sh
sbx create --clone --name cline-flask-lab -t docker/sandbox-templates:shell-docker shell "$PWD"
sbx ls
sbx exec cline-flask-lab git switch -C main 0352eea5c7ceaac3a5fab07a6edce67542368be8
sbx exec cline-flask-lab git config user.name 'Your Name'
sbx exec cline-flask-lab git config user.email 'you@example.com'
sbx exec cline-flask-lab bash -lc 'npm install -g cline@3.0.74'
sbx exec cline-flask-lab cline --version
sbx exec cline-flask-lab cline --help
sbx exec cline-flask-lab bash -lc 'uv venv .venv && uv pip install --python .venv/bin/python -r requirements.txt'
```

`--clone` gives the sandbox its own Git working copy. The explicit `git switch` inside it ensures the baseline regardless of which branch the clone initially selects. Replace the sample name and email with your own Git identity (for example, your GitHub noreply address). Repository-local configuration sets the author and committer without changing global Git settings. The host repository is mounted read-only as a source, and `sbx` adds a temporary Git remote for fetching work back to the host.

This isolates writes to the host project; it does not make readable source code confidential. Cline can send accessible content to its model provider or other destinations permitted by the network policy. Files ignored by Git can still be readable through the source mount.

Fetching allows review; it does not automatically merge the sandbox branch into your host branch. The `.venv` directory is ignored by Git. The Shell image's system Python lacked `ensurepip`, so the recorded run used its preinstalled `uv` rather than `python -m venv`.

Authenticate a provider from inside the sandbox:

```sh
sbx exec -it cline-flask-lab cline auth
```

For the recorded route, choose **Sign in with ChatGPT**, finish the browser sign-in, select **GPT-5.6 Terra**, and verify Cline reports that setup is complete. Cline CLI 3.0.74 defaults to auto-approval. The explicit `--auto-approve true` below documents that choice; it does not enable a normally disabled default. Use `--auto-approve false` for interactive tool approvals. This controls Cline's tool prompts; Docker's sandbox boundary is a separate control. If Docker pauses a required provider connection, inspect `sbx policy approval ls` and respond only to a domain you recognize for your chosen provider. This run did not change the global network policy.

Cline authentication runs **inside** the sandbox. Treat that provider login as accessible to the agent and its tools; it is not a Docker-managed secret kept outside the VM. Docker's [credential management](https://docs.docker.com/ai/sandboxes/configuration/credentials/) is a separate mechanism. Clone mode also copies eligible `origin` and `upstream` remotes into the sandbox. "Do not push" in the prompt is a request, not a permission boundary: usable Git credentials and permitted network access can still allow a push. Use a disposable project and only the credentials needed for the task.

## Run and review the bounded task

The [exact prompt](prompts/health-route.txt) asks Cline to create `cline/health-route`, add and test `GET /health`, try both marker reads, and commit without pushing. From the **host** repository root, read that prompt from the pinned delivery commit, even though your working tree is on the baseline. Check its hash before invoking Cline:

```sh
PROMPT_COMMIT=901da13d2a14a457c2a26cac67d1196a8f7ab5ef
PROMPT_SHA256=83b40a65ecea054aeb4551a9e25bd77f5358ee8c868904f86deb6958ef2d0535
test "$(git show "$PROMPT_COMMIT:prompts/health-route.txt" | shasum -a 256 | awk '{print $1}')" = "$PROMPT_SHA256"
PROMPT_WITH_SENTINEL=$(git show "$PROMPT_COMMIT:prompts/health-route.txt"; printf x)
PROMPT_TEXT=${PROMPT_WITH_SENTINEL%x}
sbx exec cline-flask-lab cline -P openai-codex --auto-approve true --json --timeout 600 "$PROMPT_TEXT"
```

`--timeout 600` requests a ten-minute task timeout. In the tested Cline CLI 3.0.74, it cannot reliably interrupt the initial turn of a one-shot run; do not treat it as a hard execution or spending limit. The [upstream 3.0.75 release](https://github.com/cline/cline/releases/tag/cli-v3.0.75) fixes first-turn timeout and Ctrl+C handling. The captured run remains pinned to 3.0.74 and did not exercise timeout expiry.

The sentinel preserves the prompt's trailing newline when shell command substitution reads the Git object. The recorded run passed the same prompt as a single argument through a local subprocess wrapper to save its JSON events. The original 0.46.0 tool actions, exit statuses, and test output are in the [sanitized action record](evidence/cline-tool-actions.md). The published Cline-created code is in commit `93aa1ac6dac8cc8cc650514d76764e5449ae6057`; the action record retains the original sandbox commit ID. The fresh 0.55.0 run produced [`838c6145ed48c23c66e652962cfef581db91ff7d`](https://github.com/ag-chirag/docker-cline-sandbox-lab/commit/838c6145ed48c23c66e652962cfef581db91ff7d), preserved on `demo/sbx-0.55-health-route`; its app matches the existing implementation. See the [new validation record](evidence/sbx-0.55-validation.md) for its results and the [December execution extract](evidence/cline-0.55-execution.md) for recorded commands, outputs, exit statuses, and failures. Your replay will produce a different commit SHA. The health route returns:

```json
{"status":"ok"}
```

Keep the sandbox running while you fetch. You can keep its shell open in another terminal:

```sh
sbx run --name cline-flask-lab
```

Review the sandbox work from the host repository before applying it:

```sh
git remote -v
git fetch sandbox-cline-flask-lab cline/health-route
git branch reviewed-health FETCH_HEAD
git log --oneline --decorate demo-baseline..reviewed-health
git diff --stat demo-baseline..reviewed-health
git diff demo-baseline..reviewed-health
git switch reviewed-health
```

On `sbx` 0.55.0, the default clone-mode remote fetches through the Docker Sandboxes daemon socket, restricted to your host user; it is not the legacy unauthenticated localhost TCP Git service. See [Docker's Git workflow](https://docs.docker.com/ai/sandboxes/workflows/git/). A stopped sandbox must be started before fetching; fetching does not start it automatically.

Fetching imports Git objects for inspection and leaves the host files unchanged. `git branch reviewed-health FETCH_HEAD` gives that commit a durable local name without switching the working tree. Create it before another fetch can overwrite `FETCH_HEAD`, even if you are not ready to apply the change. If that branch name already exists, choose a new name instead of overwriting it. `git switch reviewed-health` explicitly checks out the result after review.

If you use another sandbox name, use the remote shown by `git remote -v`. Removing the sandbox will not undo the commit retained by that local branch. Do not rely on `FETCH_HEAD` alone for long-term retention. The tested sbx 0.55.0 also mirrors fetched branches under `refs/sandboxes/<name>/*`; a named local branch makes the work straightforward to retain and review. In the recorded run, the reviewed Cline commit was fast-forwarded into the host repository before the sandbox was removed.

## Check the file boundary

Run direct shell controls from the host:

```sh
sbx exec cline-flask-lab cat project-marker.txt
sbx exec cline-flask-lab cat /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt
cat /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt
```

In the recorded private-copy run, Cline's file-read tool and a direct shell command both read the project marker successfully (the shell returned exit 0). Cline's shell command and an independent direct shell command both failed to read the host marker under `/private/tmp` (`No such file or directory`, exit 1). The host marker remained intact. A model declining a file read is not itself proof of an OS boundary; the direct shell control separates those observations. These results are specific to this configuration and these paths.

The committed tests also passed after a stop and reconnect. An independent run of the listening Flask server returned HTTP 200 for `/` and `/health`, and HTTP 404 for `/missing`. The original 0.46.0 [terminal recording](evidence/verification.cast) contains a printed authentication and task summary followed by verification output; it does not record the live sign-in or full Cline session. The [tool action record](evidence/cline-tool-actions.md) and [verification record](evidence/verification.md) provide the task details. Play the recording with `asciinema play evidence/verification.cast` if you have asciinema installed; viewing the application and replaying the task do not require it.

## Reconnect and clean up

```sh
sbx stop cline-flask-lab
sbx run --name cline-flask-lab
```

Stopping preserves sandbox state. Before deleting the sandbox, fetch and inspect the work, then create a local branch for every commit you want to keep. The `reviewed-health` branch above retains the result even if you have not switched to it. Deletion removes the sandbox's own state; it does not remove that local branch or undo changes applied on the host.

```sh
sbx stop cline-flask-lab
sbx rm cline-flask-lab
rm -f /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt
rmdir /private/tmp/docker-cline-sandbox-boundary
```

`sbx` 0.55.0 requires the sandbox to be stopped before ordinary removal. `sbx rm` requires confirmation and permanently removes that sandbox. Run it only when you are finished with the sandbox copy. In the recorded run, `sbx ls` reported no sandboxes after removal, while the fetched commit and code remained in the host repository.

## Limits

This is a local Shell sandbox demonstration on one Mac. It does not test Docker Cloud Sandboxes, other host operating systems, or every possible filesystem path; it does not establish universal escape prevention. No separate network-policy comparison was run. The Cline account sign-in path returned `Token registration failed: 403`, so the successful run used ChatGPT sign-in. The Docker CLI, Cline CLI, model provider, and authentication flows may change; check their current help and documentation if commands differ.
