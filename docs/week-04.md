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

## Facilitator demo: one checkout investigation

Predict first: what would you need to see before calling the checkout change
tested?

1. Open the pinned workflow
   [`checks.yml` at `dd698ba5`](https://github.com/msfttoler/wre-week-02/blob/dd698ba5ae19b3cf9aebface5b9639e2b7a8ca51/.github/workflows/checks.yml).
   Find `pull_request`, `contents: read`, the checkout step and
   `timeout-minutes: 5`. This file declares configuration; it does not prove
   which workflow revision an older run used.
2. Open the [failed run](https://github.com/msfttoler/wre-week-02/actions/runs/43446487760/attempts/1),
   then **Checkout tests** > **Run checkout tests**. Read the actual
   assertion for the $49 order.
3. Open the [later passing run](https://github.com/msfttoler/wre-week-02/actions/runs/43452777146/attempts/1).
   Check its event and checkout before deciding which change it covers.
   The fix is commit `26263be78b9a4e812b5a77e04299bfdba513aa5a`.

Optional CLI reads:

```bash
gh run view 43446487760 --repo msfttoler/wre-week-02 --log-failed
gh run view 43452777146 --repo msfttoler/wre-week-02 --verbose
```

## Independent practice (35-70)

Work on your own. Do not edit or rerun anything.

### 1. A build passed. Did the site publish?

Open attempt 1 of the
[Pages run](https://github.com/msfttoler/changelog-feed/actions/runs/42128928514/attempts/1).
Compare the build and deploy jobs. If a job failed, open the failed step and
record the error.

```bash
gh run view 42128928514 --attempt 1 --repo msfttoler/changelog-feed --verbose
gh run view 42128928514 --attempt 1 --repo msfttoler/changelog-feed --log-failed
```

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
[workflow syntax: `timeout-minutes`](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idtimeout-minutes).
