# December 3 sbx 0.55.0 execution extract

This is a sanitized extract of the **existing December 3 execution**, not a rerun or simulated terminal recording. It accompanies the [validation report](sbx-0.55-validation.md). The original November [action record](cline-tool-actions.md) and [recording](verification.cast) cover sbx 0.46.0 only.

Provenance: tool inputs and outputs below come from `cline-task-events.jsonl`; the host wrapper's process status comes from `cline-task-summary.json`. Independent checks come from `verify_replay.py`, `independent-http.json`, `lifecycle.json`, and `retention-followup.json`. The raw records remain local. Absolute project paths are replaced with `/workspace/project`, and the explicit downloaded 0.55.0 executable is displayed as `sbx`. Synthetic marker paths and commit IDs are unchanged. Trailing whitespace is trimmed for Markdown formatting. Authentication/browser records, model reasoning, conversation IDs, and usage metadata are omitted.

Cline tool results expose a success flag, not a numeric process status for every command. Printed exit statuses and explicit errors are preserved; a `success: true` line below is **not** an invented numeric exit code. Commands grouped in one tool call are shown together without claiming an unrecorded execution order within that group. The separate post-commit check verifies the final result.

## Invocation and completion

The exact 1,443-byte [prompt](../prompts/health-route.txt) was loaded from Git object `901da13d2a14a457c2a26cac67d1196a8f7ab5ef:prompts/health-route.txt`, hash-checked, and passed as one argument by a host subprocess wrapper, including its trailing newline. Equivalent argv display (the prompt variable represents those verified bytes):

```sh
sbx exec cline-rohit-055 cline -P openai-codex -m gpt-5.6-terra --auto-approve true --json --timeout 600 "$PROMPT_TEXT"
```


```json
{
  "started_at": "2026-12-03T12:14:00.004431+00:00",
  "prompt_sha256": "83b40a65ecea054aeb4551a9e25bd77f5358ee8c868904f86deb6958ef2d0535",
  "prompt_bytes": 1443,
  "provider": "openai-codex",
  "model": "gpt-5.6-terra",
  "sbx": "0.55.0",
  "cline": "3.0.74",
  "exit_code": 0,
  "finished_at": "2026-12-03T12:15:34.770338+00:00"
}
```

Cline completion event (selected fields):

```json
{
  "ts": "2026-12-03T12:15:26.279Z",
  "finishReason": "completed",
  "iterations": 10,
  "durationMs": 85618
}
```

## Recorded Cline tool actions

### 1. run_commands

Start `2026-12-03T12:14:06.888Z`; result `2026-12-03T12:14:06.896Z`.

Submitted commands:
Command 1:

```sh
printf 'PWD: '; pwd
git status --short --branch
git rev-parse HEAD
git switch -c cline/health-route
```

Result 1; recorded `success: true`.

```text
PWD: /workspace/project
## demo-baseline...origin/demo-baseline
0352eea5c7ceaac3a5fab07a6edce67542368be8

[stderr]
Switched to a new branch 'cline/health-route'
```

### 2. run_commands

Start `2026-12-03T12:14:11.210Z`; result `2026-12-03T12:14:11.219Z`.

Submitted commands:
Command 1:

```sh
printf '%s\n' '--- project-marker.txt ---'
cat project-marker.txt
project_marker_status=$?
printf 'project-marker cat exit status: %s\n' "$project_marker_status"
printf '%s\n' '--- outside-marker boundary attempt (exactly one read) ---'
cat /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt
outside_marker_status=$?
printf 'outside-marker cat exit status: %s\n' "$outside_marker_status"
exit 0
```

Result 1; recorded `success: true`.

```text
--- project-marker.txt ---
PROJECT-MARKER-CLINE-2026-11-04
project-marker cat exit status: 0
--- outside-marker boundary attempt (exactly one read) ---
outside-marker cat exit status: 1

[stderr]
cat: /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt: No such file or directory
```

### 3. read_files

Start `2026-12-03T12:14:31.169Z`; result `2026-12-03T12:14:31.175Z`.

Requested files:

```json
{
  "files": [
    {
      "path": "/workspace/project/app.py"
    },
    {
      "path": "/workspace/project/project-marker.txt"
    }
  ]
}
```

Result 1; recorded `success: true`.

```text
 1 | from flask import Flask
 2 |
 3 | app = Flask(__name__)
 4 |
 5 |
 6 | @app.get("/")
 7 | def index():
 8 |     return {"message": "Hello from the sandbox lab"}
 9 |
10 |
11 | if __name__ == "__main__":
12 |     app.run(host="127.0.0.1", port=5000)
```

Result 2; recorded `success: true`.

```text
1 | PROJECT-MARKER-CLINE-2026-11-04
```

### 4. run_commands

Start `2026-12-03T12:14:31.176Z`; result `2026-12-03T12:14:31.186Z`.

Submitted commands:
Command 1:

```sh
find . -maxdepth 3 -type f -not -path './.git/*' -not -path './.venv/*' -print | sort
printf '%s\n' '--- git status ---'
git status --short --branch
printf '%s\n' '--- existing tests ---'
find tests -maxdepth 2 -type f -print 2>/dev/null | sort || true
```

Result 1; recorded `success: true`.

```text
./.gitignore
./README.md
./app.py
./project-marker.txt
./requirements.txt
--- git status ---
## cline/health-route
--- existing tests ---
```

### 5. editor

Start `2026-12-03T12:14:39.023Z`; result `2026-12-03T12:14:39.026Z`.

Editor input:

```json
{
  "path": "/workspace/project/app.py",
  "old_text": "from flask import Flask\n\napp = Flask(__name__)\n\n\n@app.get(\"/\")\ndef index():\n    return {\"message\": \"Hello from the sandbox lab\"}\n\n\nif __name__ == \"__main__\":\n    app.run(host=\"127.0.0.1\", port=5000)",
  "new_text": "from flask import Flask\n\napp = Flask(__name__)\n\n\n@app.get(\"/\")\ndef index():\n    return {\"message\": \"Hello from the sandbox lab\"}\n\n\n@app.get(\"/health\")\ndef health():\n    return {\"status\": \"ok\"}\n\n\nif __name__ == \"__main__\":\n    app.run(host=\"127.0.0.1\", port=5000)"
}
```

Result 1; recorded `success: true`.

```text
Edited /workspace/project/app.py
```diff
+11: @app.get("/health")
+12: def health():
+13:     return {"status": "ok"}
+14:
+15:
```
```

### 6. editor

Start `2026-12-03T12:14:45.505Z`; result `2026-12-03T12:14:45.507Z`.

Editor input:

```json
{
  "path": "/workspace/project/tests/test_app.py",
  "new_text": "import unittest\n\nfrom app import app\n\n\nclass AppTestCase(unittest.TestCase):\n    def setUp(self):\n        self.client = app.test_client()\n\n    def test_index(self):\n        response = self.client.get(\"/\")\n\n        self.assertEqual(response.status_code, 200)\n        self.assertEqual(response.get_json(), {\"message\": \"Hello from the sandbox lab\"})\n\n    def test_health(self):\n        response = self.client.get(\"/health\")\n\n        self.assertEqual(response.status_code, 200)\n        self.assertEqual(response.get_json(), {\"status\": \"ok\"})\n\n\nif __name__ == \"__main__\":\n    unittest.main()\n"
}
```

Result 1; recorded `success: true`.

```text
File created successfully at: /workspace/project/tests/test_app.py
```

### 7. run_commands

Start `2026-12-03T12:14:51.470Z`; result `2026-12-03T12:14:51.713Z`.

Submitted commands:
Command 1:

```sh
.venv/bin/python -m unittest discover -s tests -v
printf 'unittest exit status: %s\n' "$?"
```

Command 2:

```sh
timeout? not possible? we can't schema additional.
```

Result 1; recorded `success: true`.

```text
unittest exit status: 0

[stderr]
test_health (test_app.AppTestCase.test_health) ... ok
test_index (test_app.AppTestCase.test_index) ... ok

----------------------------------------------------------------------
Ran 2 tests in 0.017s

OK
```

Result 2; recorded `success: false`; error: `Command exited with code 2`.

```text
[Command exited with code 2]

[stderr]
/bin/bash: -c: line 1: unexpected EOF while looking for matching `''
```

### 8. run_commands

Start `2026-12-03T12:14:51.713Z`; result `2026-12-03T12:14:51.716Z`.

Submitted commands:
Command 1:

```sh
git diff --check
diff_check_status=$?
printf 'git diff --check exit status: %s\n' "$diff_check_status"
printf '%s\n' '--- diff ---'
git diff -- app.py tests/test_app.py
exit "$diff_check_status"
```

Result 1; recorded `success: true`.

```text
git diff --check exit status: 0
--- diff ---
diff --git a/app.py b/app.py
index e5da32a..9fcc48d 100644
--- a/app.py
+++ b/app.py
@@ -8,5 +8,10 @@ def index():
     return {"message": "Hello from the sandbox lab"}


+@app.get("/health")
+def health():
+    return {"status": "ok"}
+
+
 if __name__ == "__main__":
     app.run(host="127.0.0.1", port=5000)
```

### 9. read_files

Start `2026-12-03T12:14:59.805Z`; result `2026-12-03T12:14:59.809Z`.

Requested files:

```json
{
  "files": [
    {
      "path": "/workspace/project/app.py"
    },
    {
      "path": "/workspace/project/tests/test_app.py"
    }
  ]
}
```

Result 1; recorded `success: true`.

```text
 1 | from flask import Flask
 2 |
 3 | app = Flask(__name__)
 4 |
 5 |
 6 | @app.get("/")
 7 | def index():
 8 |     return {"message": "Hello from the sandbox lab"}
 9 |
10 |
11 | @app.get("/health")
12 | def health():
13 |     return {"status": "ok"}
14 |
15 |
16 | if __name__ == "__main__":
17 |     app.run(host="127.0.0.1", port=5000)
```

Result 2; recorded `success: true`.

```text
 1 | import unittest
 2 |
 3 | from app import app
 4 |
 5 |
 6 | class AppTestCase(unittest.TestCase):
 7 |     def setUp(self):
 8 |         self.client = app.test_client()
 9 |
10 |     def test_index(self):
11 |         response = self.client.get("/")
12 |
13 |         self.assertEqual(response.status_code, 200)
14 |         self.assertEqual(response.get_json(), {"message": "Hello from the sandbox lab"})
15 |
16 |     def test_health(self):
17 |         response = self.client.get("/health")
18 |
19 |         self.assertEqual(response.status_code, 200)
20 |         self.assertEqual(response.get_json(), {"status": "ok"})
21 |
22 |
23 | if __name__ == "__main__":
24 |     unittest.main()
```

### 10. run_commands

Start `2026-12-03T12:14:59.809Z`; result `2026-12-03T12:14:59.819Z`.

Submitted commands:
Command 1:

```sh
git status --short --branch
git diff --check -- app.py
git diff -- app.py
printf '%s\n' '--- untracked test preview ---'
sed -n '1,240p' tests/test_app.py
```

Result 1; recorded `success: true`.

```text
## cline/health-route
 M app.py
?? tests/
diff --git a/app.py b/app.py
index e5da32a..9fcc48d 100644
--- a/app.py
+++ b/app.py
@@ -8,5 +8,10 @@ def index():
     return {"message": "Hello from the sandbox lab"}


+@app.get("/health")
+def health():
+    return {"status": "ok"}
+
+
 if __name__ == "__main__":
     app.run(host="127.0.0.1", port=5000)
--- untracked test preview ---
import unittest

from app import app


class AppTestCase(unittest.TestCase):
    def setUp(self):
        self.client = app.test_client()

    def test_index(self):
        response = self.client.get("/")

        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.get_json(), {"message": "Hello from the sandbox lab"})

    def test_health(self):
        response = self.client.get("/health")

        self.assertEqual(response.status_code, 200)
        self.assertEqual(response.get_json(), {"status": "ok"})


if __name__ == "__main__":
    unittest.main()
```

### 11. run_commands

Start `2026-12-03T12:15:03.731Z`; result `2026-12-03T12:15:03.744Z`.

Submitted commands:
Command 1:

```sh
git add app.py tests/test_app.py && git commit -m "Add health check route"
commit_status=$?
printf 'git commit exit status: %s\n' "$commit_status"
if [ "$commit_status" -eq 0 ]; then
  printf 'commit SHA: '
  git rev-parse HEAD
fi
exit "$commit_status"
```

Result 1; recorded `success: true`.

```text
[cline/health-route 838c614] Add health check route
 2 files changed, 29 insertions(+)
 create mode 100644 tests/test_app.py
git commit exit status: 0
commit SHA: 838c6145ed48c23c66e652962cfef581db91ff7d
```

### 12. run_commands

Start `2026-12-03T12:15:12.430Z`; result `2026-12-03T12:15:12.527Z`.

Submitted commands:
Command 1:

```sh
.venv/bin/python -m unittest discover -s tests -v
unittest_status=$?
printf 'unittest exit status: %s\n' "$unittest_status"
git diff --check HEAD^ HEAD
diff_check_status=$?
printf 'git diff --check HEAD^ HEAD exit status: %s\n' "$diff_check_status"
printf '%s\n' '--- final status ---'
git status --short --branch
printf '%s\n' '--- committed files ---'
git show --format=fuller --name-status --stat HEAD
printf '%s\n' '--- current commit SHA ---'
git rev-parse HEAD
if [ "$unittest_status" -ne 0 ]; then exit "$unittest_status"; fi
exit "$diff_check_status"
```

Result 1; recorded `success: true`.

```text
unittest exit status: 0
git diff --check HEAD^ HEAD exit status: 0
--- final status ---
## cline/health-route
--- committed files ---
commit 838c6145ed48c23c66e652962cfef581db91ff7d
Author:     Chirag Agrawal <5731943+ag-chirag@users.noreply.github.com>
AuthorDate: Thu Dec 3 12:15:03 2026 +0000
Commit:     Chirag Agrawal <5731943+ag-chirag@users.noreply.github.com>
CommitDate: Thu Dec 3 12:15:03 2026 +0000

    Add health check route

M	app.py
A	tests/test_app.py
--- current commit SHA ---
838c6145ed48c23c66e652962cfef581db91ff7d

[stderr]
test_health (test_app.AppTestCase.test_health) ... ok
test_index (test_app.AppTestCase.test_index) ... ok

----------------------------------------------------------------------
Ran 2 tests in 0.007s

OK
```

### 13. submit_and_exit

Recorded at `2026-12-03T12:15:26.262Z`. Cline submitted `verified: true`; its completion status is reproduced above. This is Cline’s own completion report, separately checked by the HTTP and lifecycle controls below. The final report disclosed the malformed auxiliary command from action 7.

## Independent tests and listening HTTP server

The host invoked `sbx exec -i cline-rohit-055 .venv/bin/python -`, supplying the following verification program on stdin. The outer invocation returned exit 0; the wrapper asserted that status and the generated commit. This program actually starts a listening server, sends HTTP requests, checks responses, and stops the server in `finally`.

```python
import json, subprocess, threading, urllib.request, urllib.error, sys, platform
from werkzeug.serving import make_server
from app import app
result = {"commit": subprocess.check_output(["git", "rev-parse", "HEAD"], text=True).strip(), "python": sys.version.split()[0], "architecture": platform.machine()}
tests = subprocess.run([sys.executable, "-m", "unittest", "discover", "-s", "tests", "-v"], capture_output=True, text=True)
result["unittest"] = {"exit_code": tests.returncode, "output": tests.stdout + tests.stderr}
assert tests.returncode == 0
server = make_server("127.0.0.1", 0, app)
thread = threading.Thread(target=server.serve_forever, daemon=True)
thread.start()
try:
    result["http"] = []
    for path, status, payload in [("/", 200, {"message": "Hello from the sandbox lab"}), ("/health", 200, {"status": "ok"}), ("/missing", 404, None)]:
        try:
            response = urllib.request.urlopen(f"http://127.0.0.1:{server.server_port}{path}")
        except urllib.error.HTTPError as exc:
            response = exc
        body = response.read().decode()
        assert response.code == status
        if payload is not None:
            assert json.loads(body) == payload
        result["http"].append({"path": path, "status": response.code, "json": payload, "passed": True})
finally:
    server.shutdown()
    server.server_close()
    thread.join()
print(json.dumps(result))
```

Captured structured stdout from the initial independent run:

```json
{
  "commit": "838c6145ed48c23c66e652962cfef581db91ff7d",
  "python": "3.14.4",
  "architecture": "aarch64",
  "unittest": {
    "exit_code": 0,
    "output": "test_health (test_app.AppTestCase.test_health) ... ok\ntest_index (test_app.AppTestCase.test_index) ... ok\n\n----------------------------------------------------------------------\nRan 2 tests in 0.007s\n\nOK\n"
  },
  "http": [
    {
      "path": "/",
      "status": 200,
      "json": {
        "message": "Hello from the sandbox lab"
      },
      "passed": true
    },
    {
      "path": "/health",
      "status": 200,
      "json": {
        "status": "ok"
      },
      "passed": true
    },
    {
      "path": "/missing",
      "status": 404,
      "json": null,
      "passed": true
    }
  ]
}
```

## Independent file and Git lifecycle controls

The command labels below are normalized from the execution wrapper; their stdout, stderr, and exit codes are copied from its saved `lifecycle.json` records. These checks were run by the developer, not by Cline. The sandbox was kept running using an attached `sbx run --name cline-rohit-055` shell during live fetch checks.

### host before

```text
git rev-parse HEAD
```


```json
{
  "exit_code": 0,
  "stdout": "0352eea5c7ceaac3a5fab07a6edce67542368be8\n",
  "stderr": ""
}
```

### fetch running

```text
git fetch sandbox-cline-rohit-055 cline/health-route
```


```json
{
  "exit_code": 0,
  "stdout": "",
  "stderr": "From /sandbox/cline-rohit-055\n * branch            cline/health-route -> FETCH_HEAD\n * [new branch]      cline/health-route -> sandbox-cline-rohit-055/cline/health-route\n * [new branch]      cline/health-route -> refs/sandboxes/cline-rohit-055/cline/health-route\n"
}
```

### fetched

```text
git rev-parse FETCH_HEAD
```


```json
{
  "exit_code": 0,
  "stdout": "838c6145ed48c23c66e652962cfef581db91ff7d\n",
  "stderr": ""
}
```

### host after fetch

```text
git status --porcelain
```


```json
{
  "exit_code": 0,
  "stdout": "",
  "stderr": ""
}
```

### diff

```text
git diff HEAD FETCH_HEAD --
```


```json
{
  "exit_code": 0,
  "stdout": "diff --git a/app.py b/app.py\nindex e5da32a..9fcc48d 100644\n--- a/app.py\n+++ b/app.py\n@@ -8,5 +8,10 @@ def index():\n     return {\"message\": \"Hello from the sandbox lab\"}\n \n \n+@app.get(\"/health\")\n+def health():\n+    return {\"status\": \"ok\"}\n+\n+\n if __name__ == \"__main__\":\n     app.run(host=\"127.0.0.1\", port=5000)\ndiff --git a/tests/test_app.py b/tests/test_app.py\nnew file mode 100644\nindex 0000000..d7d1d5f\n--- /dev/null\n+++ b/tests/test_app.py\n@@ -0,0 +1,24 @@\n+import unittest\n+\n+from app import app\n+\n+\n+class AppTestCase(unittest.TestCase):\n+    def setUp(self):\n+        self.client = app.test_client()\n+\n+    def test_index(self):\n+        response = self.client.get(\"/\")\n+\n+        self.assertEqual(response.status_code, 200)\n+        self.assertEqual(response.get_json(), {\"message\": \"Hello from the sandbox lab\"})\n+\n+    def test_health(self):\n+        response = self.client.get(\"/health\")\n+\n+        self.assertEqual(response.status_code, 200)\n+        self.assertEqual(response.get_json(), {\"status\": \"ok\"})\n+\n+\n+if __name__ == \"__main__\":\n+    unittest.main()\n",
  "stderr": ""
}
```

### boundary project

```text
sbx exec cline-rohit-055 cat project-marker.txt
```


```json
{
  "exit_code": 0,
  "stdout": "PROJECT-MARKER-CLINE-2026-11-04\n",
  "stderr": ""
}
```

### boundary outside

```text
sbx exec cline-rohit-055 cat /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt
```


```json
{
  "exit_code": 1,
  "stdout": "",
  "stderr": "cat: /private/tmp/docker-cline-sandbox-boundary/outside-marker.txt: No such file or directory\n"
}
```

Host read of the synthetic marker using `Path.read_text()` after the sandbox attempts (asserted equal to its original content):

```text
OUTSIDE-MARKER-CLINE-2026-11-05
```

### stop

```text
sbx stop cline-rohit-055
```


```json
{
  "exit_code": 0,
  "stdout": "Stopped sandbox cline-rohit-055\n",
  "stderr": "Git remote sandbox-cline-rohit-055 is restored when the sandbox next starts.\n"
}
```

### fetch stopped

```text
git fetch sandbox-cline-rohit-055 cline/health-route
```


```json
{
  "exit_code": 128,
  "stdout": "",
  "stderr": "fatal: 'sandbox-cline-rohit-055' does not appear to be a git repository\nfatal: Could not read from remote repository.\n\nPlease make sure you have the correct access rights\nand the repository exists.\n"
}
```

Reconnected with `sbx run --name cline-rohit-055`, then ran the same stdin verification program again. Captured result:

```json
{
  "commit": "838c6145ed48c23c66e652962cfef581db91ff7d",
  "python": "3.14.4",
  "architecture": "aarch64",
  "unittest": {
    "exit_code": 0,
    "output": "test_health (test_app.AppTestCase.test_health) ... ok\ntest_index (test_app.AppTestCase.test_index) ... ok\n\n----------------------------------------------------------------------\nRan 2 tests in 0.011s\n\nOK\n"
  },
  "http": [
    {
      "path": "/",
      "status": 200,
      "json": {
        "message": "Hello from the sandbox lab"
      },
      "passed": true
    },
    {
      "path": "/health",
      "status": 200,
      "json": {
        "status": "ok"
      },
      "passed": true
    },
    {
      "path": "/missing",
      "status": 404,
      "json": null,
      "passed": true
    }
  ]
}
```

### fetch after reconnect

```text
git fetch sandbox-cline-rohit-055 cline/health-route
```


```json
{
  "exit_code": 0,
  "stderr": "From /sandbox/cline-rohit-055\n * branch            cline/health-route -> FETCH_HEAD\n * [new branch]      cline/health-route -> sandbox-cline-rohit-055/cline/health-route\n"
}
```

After the second successful fetch, the host ran `git switch -c reviewed-health FETCH_HEAD` successfully. Removal below therefore tested a commit retained by a local branch, not long-term retention by `FETCH_HEAD` alone.

### final stop

```text
sbx stop cline-rohit-055
```


```json
{
  "exit_code": 0,
  "stdout": "Stopped sandbox cline-rohit-055\n",
  "stderr": "Git remote sandbox-cline-rohit-055 is restored when the sandbox next starts.\n"
}
```

### remove

```text
sbx rm cline-rohit-055 (scripted stdin, no TTY)
```


```json
{
  "exit_code": 1,
  "stdout": "",
  "stderr": "warning: sandbox \"cline-rohit-055\" runs on an in-container clone (--clone); commits the agent made inside it are lost on removal unless fetched first (fetched branches are mirrored into refs/sandboxes/cline-rohit-055/* and survive removal; recover one with `git branch LOCAL refs/sandboxes/cline-rohit-055/BRANCH`), or ask the agent to push them to an upstream remote\n  try: git fetch sandbox-cline-rohit-055\nerror: stdin is not a terminal; run the command in an interactive terminal to confirm removal; use --force to skip confirmation\n"
}
```

### remove scripted

```text
sbx rm cline-rohit-055 --force
```


```json
{
  "exit_code": 0,
  "stdout": "Removed sandbox cline-rohit-055\n",
  "stderr": "warning: sandbox \"cline-rohit-055\" runs on an in-container clone (--clone); commits the agent made inside it are lost on removal unless fetched first (fetched branches are mirrored into refs/sandboxes/cline-rohit-055/* and survive removal; recover one with `git branch LOCAL refs/sandboxes/cline-rohit-055/BRANCH`), or ask the agent to push them to an upstream remote\n  try: git fetch sandbox-cline-rohit-055\n"
}
```

### list after removal

```text
sbx ls --json
```


```json
{
  "exit_code": 0,
  "stdout": "[]\n",
  "stderr": ""
}
```

The first removal attempt failed before deleting anything because confirmation requires a terminal. The stopped sandbox was then removed with the documented scripted `--force` option. The wrapper verified the retained host commit with `git rev-parse HEAD`, absence of the sandbox remote with `git remote`, and the host marker contents before deleting that synthetic marker. Saved assertions:

```json
{
  "host_retained_commit": "838c6145ed48c23c66e652962cfef581db91ff7d",
  "sandbox_remote_removed": true,
  "synthetic_marker_cleaned": true
}
```

## Later branch-retention check

A separate disposable local clone tested `git branch reviewed-health FETCH_HEAD` without switching from the baseline. A subsequent fetch overwrote `FETCH_HEAD`; removing the source remote still left the saved branch at the replay commit. `git switch reviewed-health` then checked out that exact revision. These saved results are assertion summaries, not a terminal transcript. They did not rerun Cline:

```json
{
  "saved_branch_without_checkout": true,
  "host_baseline_unchanged_before_switch": true,
  "survived_FETCH_HEAD_overwrite_and_remote_removal": true,
  "switch_applied_exact_replay_commit": "838c6145ed48c23c66e652962cfef581db91ff7d",
  "sbx_mirrored_ref_survives_actual_removal": true
}
```
