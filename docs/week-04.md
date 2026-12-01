# Week 04: Solve three GitHub Actions problems

A checkout team charges $5 delivery below $50 and nothing at $50 or more.
They have three questions about their GitHub Actions results:

1. **The check fails.** A $49 order fails a test. What failed, and did the
   later change fix it?
2. **The check is green.** Does a green run on `main` say anything about the
   pull request the team cares about?
3. **A job might hang.** The job has a 5-minute limit. Is that the right
   number, and what evidence would change it?

**By the end:** find the cause of a failed check, say which change a green run
actually tested, and make a retain-or-investigate call on a job timeout.

## Scope and target

This is the approved Week 04 route, hosted in the Flight Deck learner guide.
Like Week 02, the exercise target is the separate public classroom repository
[`msfttoler/wre-week-02`](https://github.com/msfttoler/wre-week-02), plus one
independent Pages run in
[`msfttoler/changelog-feed`](https://github.com/msfttoler/changelog-feed).
It does not use the Flight Deck app or its workflows. Earlier Flight Deck
timeout notes are retired for this week; do not mix the two routes.

Everything is read-only. You need a browser signed in to GitHub.com. The `gh`
CLI is optional and only reads public data. No clone, editor, admin role,
peer approval, workflow dispatch, rerun or script is part of this week.
If a page or log is unavailable, write down what is missing and keep going.

## Before class

- The facilitator opens each link below and confirms it still loads. These
  are historical runs; an old observation is not current execution evidence.
- Learners make one private note with four fields: failure and likely fix;
  run, event and tested code; duration and timeout; owner and next check.

## The model

- A **workflow** file says when jobs run and what they do.
- A **run** records what happened for one event, at one revision.
- **Checkout** picks the code a job actually tests. For a `pull_request`
  event that can be a test merge commit, so its SHA can differ from the PR
  head without being stale.
- Source, run metadata and checkout logs are three separate pieces of
  evidence. A green badge alone does not tell you which change it covered.

## Facilitator demo: three answers from one checkout example

Predict first: what would you need to see before calling the checkout change
tested? Everything below only reads. Nobody edits, reruns or dispatches.

### Problem 1: why did checkout fail?

Open the [failed run](https://github.com/msfttoler/wre-week-02/actions/runs/43446487760/attempts/1)
and select **Checkout tests**. Before expanding anything, read the step list:
**Set up job** passed, **Check out the proposed change** passed, **Run
checkout tests** failed. That split already tells the customer GitHub got a
runner and fetched the code; the failure is inside their own test step.

```bash
gh run view 43446487760 --attempt 1 --repo msfttoler/wre-week-02
```

- **What it does:** prints the run summary, trigger and every job and step with a pass/fail mark.
- **Look for:** the X next to **Run checkout tests**.
- **What it proves:** which step failed, not why.

```bash
gh run view 43446487760 --attempt 1 --repo msfttoler/wre-week-02 --log-failed
```

- **What it does:** prints only the failed step's log, skipping setup noise.
- **Look for:** the assertion. On December 1, 2026 it showed
  `self.assertEqual(delivery_fee(4900), 500)` and `AssertionError: 0 != 500`,
  then `Process completed with exit code 1`.
- **What it proves:** a $49 order (4900 cents) should pay a 500-cent fee and
  the code returned 0. The nonzero exit is how Actions marks a step failed.

The fix is commit
[`26263be7`](https://github.com/msfttoler/wre-week-02/commit/26263be78b9a4e812b5a77e04299bfdba513aa5a):
one line in `shipping.py`, `>= 4000` becomes `>= 5000`. A rerun would not
help; a re-run uses the same `GITHUB_SHA` and `GITHUB_REF`, so the same
assertion fails again. Neither would a bigger token or a longer timeout.

### Problem 2: what did the green check test?

Open the [later passing run](https://github.com/msfttoler/wre-week-02/actions/runs/43452777146/attempts/1).

```bash
gh run view 43452777146 --attempt 1 --repo msfttoler/wre-week-02 --verbose
gh run view 43452777146 --repo msfttoler/wre-week-02 --log | grep "HEAD is now"
gh pr view 2 --repo msfttoler/wre-week-02 --json headRefOid,mergeCommit
```

- **What they do:** show the event and steps, find the checkout line in the
  log, and print the PR head and final merge commit.
- **Look for:** `HEAD is now at ce27646 Merge 26263be7 into ca91f71`.
- **What it proves:** a `pull_request` run tests a temporary merge of the PR
  into its base (`refs/pull/N/merge`). Three SHAs are all correct: PR head
  `26263be7`, test merge `ce27646`, final merge `dd698ba5`. A SHA that differs
  from the head is not stale. A green run on main tested main, not your PR.

### Problem 3: should the job timeout change?

```bash
gh workflow view Checkout --repo msfttoler/wre-week-02 --yaml | grep timeout
```

- **What it does:** prints the current workflow file and keeps the timeout line.
- **Look for:** `timeout-minutes: 5`. Observed jobs took 3-4 seconds.
- **What it proves:** the limit is about 75x normal, so it only stops a truly
  hung job. With no `timeout-minutes` the default is 360 minutes; hosted jobs
  cap at 6 hours and self-hosted at 5 days. A job stuck in **queued** needs a
  matching runner (`runs-on`), not more time.

The pinned source is
[`checks.yml` at `dd698ba5`](https://github.com/msfttoler/wre-week-02/blob/dd698ba5ae19b3cf9aebface5b9639e2b7a8ca51/.github/workflows/checks.yml).
A workflow file declares configuration; it does not prove which revision an
older run used.

## Independent practice (35-70)

Work on your own. Do not edit or rerun anything.

### 1. A build passed. Did the site publish?

Open attempt 1 of the
[Pages run](https://github.com/msfttoler/changelog-feed/actions/runs/42128928514/attempts/1).
Compare the build and deploy jobs. If a job failed, open the failed step and
record the error.

Pages is always published by an Actions run: **build** uploads the site as an
artifact and **deploy** publishes it. A green build alone does not mean the
site went live.

```bash
gh run view 42128928514 --attempt 1 --repo msfttoler/changelog-feed --verbose
gh run view 42128928514 --attempt 1 --repo msfttoler/changelog-feed --log-failed
```

`--verbose` lists every job and step with its result; look for which job
failed and at which step. `--log-failed` prints only that step's log; note
the error text and any request ID the customer can give Support.

Some log lines show `UNKNOWN STEP`; use the job and step names from
`--verbose` or the browser. Tell the site owner what you saw and one next
authorized check. Do not call it a GitHub-wide outage or claim a retry worked.

### 2. Main is green. Is PR 4 covered?

Open [PR 4](https://github.com/msfttoler/wre-week-02/pull/4). Copy the head
SHA from **Commits**, then open **Checks** and link the check to that head,
or mark the link unknown. Compare it with the
[green main run](https://github.com/msfttoler/wre-week-02/actions/runs/43453174294/attempts/1)
and the [historical PR run](https://github.com/msfttoler/wre-week-02/actions/runs/43543017139/attempts/1).
Each result belongs to its own event and revision.

```bash
gh pr view 4 --repo msfttoler/wre-week-02 --json state,headRefOid
gh pr checks 4 --repo msfttoler/wre-week-02
gh run view 43453174294 --attempt 1 --repo msfttoler/wre-week-02 --json event,headSha,conclusion
gh run view 43543017139 --attempt 1 --repo msfttoler/wre-week-02 --json event,headSha,conclusion
```

`gh pr checks` can exit nonzero for a failed check; that is different from an
auth or network error. Propose a boundary test ($49.99, $50, $50.01) and say
how an authorized new PR check would validate a fix.

### 3. Keep the 5-minute limit or investigate?

Use the pinned `timeout-minutes: 5`. Compare it with completed, non-skipped
job durations where you can see them. One run is not a typical duration, and
a failed or short job is not the normal maximum. Decide to keep the limit or
ask the owner for more normal runs and their tolerance.

If a customer says a job is "stuck" but it is still **queued**, look at
`runs-on` and runner availability first. A longer execution timeout does not
fix a job that never started.

## Self-check and close (70-85)

Write three short customer handoffs: the Pages result and next owner check;
which checkout run does or does not apply to PR 4; and the timeout decision
with its owner. Mark anything you could not see as unknown.

If PR 4's head changes after a run, name the new evidence the owner needs.
Do not call a merge SHA stale only because it differs from the head.

References: [GitHub CLI `gh run view`](https://cli.github.com/manual/gh_run_view);
[Actions limits](https://docs.github.com/en/actions/reference/limits);
[workflow syntax: `timeout-minutes`](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idtimeout-minutes).
