# CI Troubleshooting Quick Reference

Common CI failure patterns and how to diagnose them from the logs.

## Reading CI Logs

```bash
# With gh
gh run view <RUN_ID> --log-failed

# With curl — download and extract
curl -sL -H "Authorization: token $GITHUB_TOKEN" \
  https://api.github.com/repos/$GH_OWNER/$GH_REPO/actions/runs/<RUN_ID>/logs \
  -o ~/.hermes/cache/scratch/ci-logs.zip && unzip -o ~/.hermes/cache/scratch/ci-logs.zip -d ~/.hermes/cache/scratch/ci-logs
```

## Common Failure Patterns

### Test Failures

**Signatures in logs:**
```
FAILED tests/test_foo.py::test_bar - AssertionError
E       assert 42 == 43
ERROR tests/test_foo.py - ModuleNotFoundError
```

**Diagnosis:**
1. Find the test file and line number from the traceback
2. Use `read_file` to read the failing test
3. Check if it's a logic error in the code or a stale test assertion
4. Look for `ModuleNotFoundError` — usually a missing dependency in CI

**Common fixes:**
- Update assertion to match new expected behavior
- Add missing dependency to requirements.txt / pyproject.toml
- Fix flaky test (add retry, mock external service, fix race condition)

---

### Lint / Formatting Failures

**Signatures in logs:**
```
src/auth.py:45:1: E302 expected 2 blank lines, got 1
src/models.py:12:80: E501 line too long (95 > 88 characters)
error: would reformat src/utils.py
```

**Diagnosis:**
1. Read the specific file:line numbers mentioned
2. Check which linter is complaining (flake8, ruff, black, isort, mypy)

**Common fixes:**
- Run the formatter locally: `black .`, `isort .`, `ruff check --fix .`
- Fix the specific style violation by editing the file
- If using `patch`, make sure to match existing indentation style

---

### Type Check Failures (mypy / pyright)

**Signatures in logs:**
```
src/api.py:23: error: Argument 1 to "process" has incompatible type "str"; expected "int"
src/models.py:45: error: Missing return statement
```

**Diagnosis:**
1. Read the file at the mentioned line
2. Check the function signature and what's being passed

**Common fixes:**
- Add type cast or conversion
- Fix the function signature
- Add `# type: ignore` comment as last resort (with explanation)

---

### Build / Compilation Failures

**Signatures in logs:**
```
ModuleNotFoundError: No module named 'some_package'
ERROR: Could not find a version that satisfies the requirement foo==1.2.3
npm ERR! Could not resolve dependency
```

**Diagnosis:**
1. Check requirements.txt / package.json for the missing or incompatible dependency
2. Compare local vs CI Python/Node version

**Common fixes:**
- Add missing dependency to requirements file
- Pin compatible version
- Update lockfile (`pip freeze`, `npm install`)

---

### Permission / Auth Failures

**Signatures in logs:**
```
fatal: could not read Username for 'https://github.com': No such device or address
Error: Resource not accessible by integration
403 Forbidden
```

**Diagnosis:**
1. Check if the workflow needs special permissions (token scopes)
2. Check if secrets are configured (missing `GITHUB_TOKEN` or custom secrets)

**Common fixes:**
- Add `permissions:` block to workflow YAML
- Verify secrets exist: `gh secret list` or check repo settings
- For fork PRs: some secrets aren't available by design

---

### Timeout Failures

**Signatures in logs:**
```
Error: The operation was canceled.
The job running on runner ... has exceeded the maximum execution time
```

**Diagnosis:**
1. Check which step timed out
2. Look for infinite loops, hung processes, or slow network calls

**Common fixes:**
- Add timeout to the specific step: `timeout-minutes: 10`
- Fix the underlying performance issue
- Split into parallel jobs

---

### Docker / Container Failures

**Signatures in logs:**
```
docker: Error response from daemon
failed to solve: ... not found
COPY failed: file not found in build context
```

**Diagnosis:**
1. Check Dockerfile for the failing step
2. Verify the referenced files exist in the repo

**Common fixes:**
- Fix path in COPY/ADD command
- Update base image tag
- Add missing file to `.dockerignore` exclusion or remove from it

---

## Auto-Fix Decision Tree

```
CI Failed
├── Test failure
│   ├── Assertion mismatch → update test or fix logic
│   └── Import/module error → add dependency
├── Lint failure → run formatter, fix style
├── Type error → fix types
├── Build failure
│   ├── Missing dep → add to requirements
│   └── Version conflict → update pins
├── Permission error → update workflow permissions (needs user)
└── Timeout → investigate perf (may need user input)
```

## Verify a one-time private run

0. Before staging a new workflow, validate the exact file with a workflow syntax and expression checker such as actionlint, not a generic YAML parser or a security-only scan. Record each tool’s coverage separately. For a narrowly revised untracked draft with no old copy, undo the claimed edits in memory and compare the reconstructed bytes to the previous verified SHA-256. Only carry forward checks for unchanged code and inputs when that digest matches; otherwise recheck those paths. For generated files nested in a `run` block, validate the Dockerfile and embedded scripts independently: valid YAML and `bash -n` only see an uninterpreted heredoc and can miss an illegal instruction after its terminator. On the actual saved Dockerfile text, check that the base-image SHA-256 has exactly 64 lowercase hex characters and equals the independently verified registry digest byte-for-byte. Trace stateful build instructions in order: create any writable timing file inside a Git checkout only after the clone and pinned checkout succeed, and before switching to the non-root test UID. Otherwise the parent path may be missing or Git may refuse a nonempty destination. A Dockerfile instruction-keyword check or GitHub YAML lint cannot establish any of these properties. For a new shell-form `RUN` preflight, syntax-check the extracted payload separately from the surrounding heredoc, compile any inline Python, and exercise success plus individual filesystem failures with invented inputs. Check the saved shell fallback independently: a denied create, rename or cleanup must emit only the intended fixed failure marker from that fallback and return nonzero. Label modeled permissions as such; this is not a Docker build or Linux isolation result. Count existing networkless `RUN` checks in the extracted Dockerfile before reviewing an additive change. Require the original checks to remain byte-identical and derive the expected total from the original plus the scoped addition; do not let a stale summary count cause a check to be dropped or folded in silently. Check each expression against GitHub's [context availability table](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts#context-availability): `runner.temp` is available in a step's `env` or `run`, not the job-level `env`. Do not use the one approved dispatch to test workflow syntax. If no checker is installed and a portable official release is permitted, select the exact platform archive by name in the publisher's release metadata before taking its SHA-256. Search excerpts can pair an adjacent asset's digest with the requested name. Verify the archive before executing it; if another agent already unpacked the checker, compare the executable byte-for-byte with the expected member of the verified ZIP before an independent rerun. Lint only the approved file, and record the checker version, exit code, diagnostics, and workflow SHA-256 before and after. If scratch writes are restricted to a drive, set process-local temporary paths before download, extraction, and any version or lint invocation, not only before lint. This directs task temp writes; it does not prove the operating system itself never writes elsewhere. For an actionlint-only approval, pass `-shellcheck= -pyflakes=` to prevent discovery and execution of optional external linters; record that coverage separately. Download approval is not workflow upload or dispatch approval.
1. Use manual dispatch only. Check the branch and workflow commit before dispatch: a matching file hash proves the workflow is staged, not that it ran. For an approved single-file upload, calculate the local SHA-256 and `git hash-object --no-filters` before staging. Read back the exact path on the intended branch and compare its Git blob ID or the SHA-256 of its decoded bytes, then verify the commit added only that path. Keep the commit ID and the blob ID distinct; this guards against line-ending conversion or accidentally pushing the rest of a working tree. Do not treat a PowerShell `NativeCommandError` wrapper around Git’s ordinary stderr progress as proof that a clone, fetch, or push failed. Check the native exit code and the resulting state separately; for a push, use the authenticated remote commit and file read-back as decisive evidence. If the authenticated GitHub tool cannot show a commit diff, compare directory entries at both immutable commit IDs. Descend through changed tree IDs only and require every sibling path and object ID to match; for a small repo, reconstruct the Git tree hashes to confirm file modes and completeness too. Verify the repository's visibility from authenticated metadata (`private: true` for a private target); an anonymous HTTP 401 only shows that request needed authentication. For an upload-only gate, check every workflow on the destination branch for push triggers before recommending a push. The changed file's `workflow_dispatch` cannot trigger itself on push, but unrelated workflows can; do not claim zero manual runs from the commit listing because that requires Actions history. If you lack an approved authenticated dispatch route, give the owner the workflow link and verified branch for one manual run. Do not rerun it without approval. If the dispatch-enabled workflow already exists at the same path on the default branch, prefer a separately approved test branch for a one-off revision: verify the immutable default-branch base and the absence of the exact proposed ref with authenticated reads, validate all triggers on the selected branch, read back the exact one-file commit and verify the default branch stayed unchanged. If commit listing returns a generic Not Found for the proposed branch, check the known workflow directory at that ref for an explicit missing-ref response while confirming the base is readable. A name collision or moved base is a stop, not permission to reuse another branch or force-push. Dispatch the selected branch only after separate run approval. Before clicking Run workflow, inspect Actions history for the exact ref and revision; a missing history tool or a manual-only trigger is not proof that no run exists. If an existing run matches, verify it rather than submitting another. Keep the budget proof to the current applicable Actions row (scope, $0, hard-stop state), not the full billing page or last run’s budget screenshot. After a reviewed workflow fix, use a fresh manual dispatch of the new revision if approved: GitHub's Re-run jobs button preserves the original commit SHA and ref and will not exercise the newly uploaded fix.
2. Use `gh run view <RUN_ID> --json workflowName,event,headBranch,headSha,attempt,status,conclusion,jobs,url` (or equivalent authenticated read) to match the approved workflow, revision and attempt. When looking for an upstream precedent, don't treat a green check attached to the right commit as proof of a named test: look for the exact test in the relevant job's output. If the log is unavailable, mark the test result unconfirmed; even an upstream pass does not verify a new runner's isolation. Check that the intended job and test step executed, not only that the workflow turned green; steps can be skipped or allowed to fail. Read the test's summary or logs for its own pass evidence. For a private failed run, discover the active GitHub MCP's actual Actions tools (`actions_get`, `get_job_logs`) separately from repo-content and pull-request status tools. A working repository read or a capability in the upstream server's README does not establish that this connection exposes Actions logs. If missing, use the owner's already signed-in browser when the target is selected, or ask for the single relevant line. Do not send the private URL or logs to public extraction services; do not expand the connector or grant more permissions without approval. If owner activity takes the browser off the target, stop desktop input and ask for the first failed step and its actual error, not another run-list screenshot. Elapsed time and a generic exit code do not identify the failed stage. If a private workflow redirects inner test output to a runner-only file, distinguish a failed step from a diagnosed cause. If the container was removed and neither the raw output nor the result file was forwarded to the job log or uploaded, do not ask the owner to download the ordinary job log to recover those files. Preserve the available labels and diagnose the exact source or improve the scrubbed labels before another approved run. Ask for the scrubbed job summary as a fallback when only a generic code is visible; preserve bounded, allowlisted failure-category markers in a future approved revision rather than dumping raw logs or rerunning just to retrieve them. Trace those markers through the outer runner: if container stdout and stderr are redirected, printing a marker inside the container is not enough. Match only exact approved lines from the capture and emit fixed labels to the visible job log or summary; never echo the matching data or the raw capture. Test both visibility and non-disclosure with a synthetic failed step. Feed the publisher’s actual filtered output into the exact summary step in the same fixture; separately passing a pre-cleaned summary fixture doesn't verify the relay between the steps. Keep the fake Docker output separate and never invoke Docker just to check the filter. Map each emitted failure label to all producer branches in the exact run revision. If a runner nonzero exit and a rejected structured test report share a label, the receipt cannot distinguish them; use separate fixed categories with synthetic negative cases before another approved run. Label only what the report proves: in pytest JUnit XML a `failure` is a failed test call, whereas `error` can mean setup, teardown, or collection. Require the exact testcase’s failure element and consistent counters before a test-call failure label; counter-only, skipped, and error-only reports must not trigger it. Audit the failure-path classifier separately from the success validator: reproducing the wrong output under a test does not make that output semantically correct. A structurally clean report plus a nonzero wrapper exit still fails and does not prove which post-test operation failed. Suppress redundant missing-receipt diagnostics only for exact allowlisted specific failure labels after filtering; an unknown `fail:` line must not hide the fallback. Demonstrating that an expected dependency is pinned or that a timeout is long does not rule out import or immediate startup failures. Distinguish the shell script echoed in GitHub Actions logs from lines the program actually emitted; a highlighted conditional in the echoed script is not evidence that its branch ran. For a pre-start environment mismatch, check the public base image config by digest against both the Docker inspection and in-container allowlists. Replay the exact predicate on synthetic data to prove it rejects the discrepancy and still rejects invented unexpected proxies and mounts. If editing the inspector's parsing, reject malformed entries instead of filtering them out before validation; include bare unexpected names and a valid checksum paired with a second malformed checksum entry in the negative fixtures. Treat a mismatch reproduced against the current tag as a lead until matched to the failed run's build-log digest; never relax checks for an entire name prefix. If the signed-in browser's accessibility tree omits the body of an expanded log, capture just the target tab and crop the relevant lines for the digest. Resolve an OCI image index to the runner's platform manifest, verify the hashes of the index, manifest and config, and inspect only metadata without pulling layers or starting a container.
3. Keep a short receipt with the verified commit, run link and attempt, test outcome, and what the run did not prove. A missing or mismatched receipt is unconfirmed, not a reason to trigger another run.

## Re-running After Fix

```bash
git add <fixed_files> && git commit -m "fix: resolve CI failure" && git push

# Then monitor
gh pr checks --watch 2>/dev/null || \
  echo "Poll with: curl -s -H 'Authorization: token ...' https://api.github.com/repos/.../commits/$(git rev-parse HEAD)/status"
```
