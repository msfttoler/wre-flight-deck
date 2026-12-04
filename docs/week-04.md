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
actually tested, make a retain-or-investigate call on a job timeout, and advise
on runner choice from customer requirements and operating trade-offs.
The checkout screenshots introduce the questions. The presenter then uses
Flight Deck's separate booking example to show how a workflow answers them.
In practice, learners apply the same evidence decisions to unfamiliar runs.

## Scope and target

The presenter demonstrates Actions in
[`msfttoler/wre-flight-deck`](https://github.com/msfttoler/wre-flight-deck):
an existing draft PR, a manually started Preflight run, an environment approval
and cancellation of an older run. The presenter needs write access to dispatch
and must be an eligible reviewer to approve the release-candidate environment.
The example packages source; it does not deploy an application.

The slides' checkout screenshots come from the separate public classroom
repository [`msfttoler/wre-week-02`](https://github.com/msfttoler/wre-week-02).
Learners use that repository and an independent
[`msfttoler/changelog-feed`](https://github.com/msfttoler/changelog-feed)
Pages run for practice, so they must make their own decisions rather than
repeat the demo. Learner work is read-only: no dispatch, rerun,
approval, clone, editor or admin role is required. A browser signed in to
GitHub.com is recommended; the `gh` CLI is optional. If a page or log is
unavailable, record what is missing instead of guessing.

## Before class

- The facilitator opens each link below and confirms it still loads. These
  are historical runs; an old observation is not current execution evidence.
- Learners make one private note with four fields: failure and likely fix;
  run, event and tested code; duration and timeout; owner and next check.

## Slide 3: workflow model (Flash Rewind stays in narration)

- An **event** can start a workflow; the YAML defines jobs, conditions and steps.
- A **job** runs its ordered steps on a selected **runner**.
- A **run** records what happened for one event, at one revision.
- **Checkout** picks the code a job actually tests. For a `pull_request`
  event that can be a test merge commit, so its SHA can differ from the PR
  head without being stale.
- Source, run metadata and checkout logs are three separate pieces of
  evidence. A green badge alone does not tell you which change it covered.

The speaker opens with the Flash Rewind question: when a PR check is green,
what did it test? Then explain the diagram. Preflight uses `pull_request` and
`workflow_dispatch`; push and schedule are other trigger choices, not
configured in this example. Its Node matrix tests two versions for PRs and
full coverage; quick coverage selects one. `needs` orders
dependent jobs, `price-check.yml` is called as a reusable workflow at the job
level, test output is uploaded as artifacts, and the optional environment
gates source packaging rather than app deployment.

## Slide 4: choose where the job runs

The visible two-column comparison is explanatory; do not provision or change
a runner in class.

| GitHub-hosted | Self-hosted |
|---|---|
| Start with `ubuntu-latest` when the software, capacity, network and limits fit. Larger runners are also GitHub-hosted and may add capacity or private networking in supported setups. | The customer controls the machine and network, and owns patching, hardening, availability, capacity and cleanup. |
| Larger-runner availability, network features and cost vary by plan and platform; check the customer's actual options. | Prefer GitHub-hosted for untrusted public PRs. Ephemeral alone does not make self-hosted execution of untrusted code safe. |

Ask: **What must the job run or reach, which eligible option fits, and who
will operate it?** Private networking alone does not require self-hosted
compute.

## Facilitator demo: three customer questions

The screenshots frame the checkout problem. The live demonstration uses
Flight Deck's booking app and its
[Preflight workflow](https://github.com/msfttoler/wre-flight-deck/blob/86cf76096a768691edbb994e860c6c865bc450f7/.github/workflows/preflight.yml).
Results and timing below are observations from December 4, 2026, not promises
about the next run. Check access and current run state before class.

On slide 1, the presenter opens **Actions > Preflight > Run workflow** on
`main`, enters a reason and selects the package option. On slide 6, approve
only if both tests and smoke succeeded and the packaging job is waiting for
environment approval. Report a failed or unavailable check and do not approve.
Before the slide 7 concurrency pair, confirm the candidate run reached a
terminal state; approval alone does not establish completion. If checks failed
or are unavailable, or the candidate remains pending or in progress, report
the blocker and omit the pair. A newer `main` run can cancel a waiting approval.
Slides 3-4 are the workflow model and runner comparison; the live run inspection
remains with the existing demo sequence.

### Slide 5 / Problem 1: why did the check fail?

Open [draft PR 12](https://github.com/msfttoler/wre-flight-deck/pull/12)
and its [Preflight run](https://github.com/msfttoler/wre-flight-deck/actions/runs/47255336952).
The PR changes the coupon calculation to include bags, contrary to the current
contract. Read the failure annotation and test summary: the recorded test
expected a 3602-cent discount and got 5102. The smoke job also checks a quote
from the running application.

Ask what the numbers prove before proposing a fix. The failed assertion points
to the rule; the product owner must decide whether to retain or change the
contract. `fail-fast: false` lets both Node matrix jobs finish. Explicit
`shell: bash` enables pipefail, so a failed test piped through `tee` still
fails the step. The draft is a teaching example; do not merge it.

### Slide 6 / Problem 2: what did the check test, and who approves?

In the PR run, open **What is this run testing?** and compare the tested
merge's parents with the PR head and base. The recorded test merge was
`070278f5`, with parents `86cf760` and `4c1c615`. The screenshot shows a
different checkout example: do not treat its commit as Flight Deck evidence.
A merge SHA differing from the PR head is not, by itself, a stale run.

Return to the presenter-started run. If both tests and smoke succeeded and
the packaging job is waiting under **Review deployments**, the eligible
presenter can approve `release-candidate`. Inspect the actual package result
and its commit and hash only if produced. A green check is
test evidence; approval is a separate decision, and the package is not a
deployment. A [recorded branch-rule rejection](https://github.com/msfttoler/wre-flight-deck/actions/runs/47255214779)
shows that a feature branch did not reach the package steps.

### Slide 7 / Problem 3: how long should a job run?

In the [PR's Flight checks run](https://github.com/msfttoler/wre-flight-deck/actions/runs/47255336883),
the successful Browser journeys job took 10 minutes 20 seconds; browser
installation took 9 minutes 40 seconds. Its 15-minute timeout allowed that
slow run to finish. Use a representative history and the team's tolerance,
not only three short runs, to choose a limit. Queued work has not started;
check runner availability rather than increasing the execution timeout.

Only after the successful test and smoke checks and the candidate's terminal
result, the presenter can dispatch Preflight twice on `main`, a few seconds
apart. Report the actual candidate result, including a packaging failure.
If either check failed or is unavailable, or the candidate remains unresolved,
omit the pair. The concurrency group identifies runs that can
cancel each other; this workflow is configured to cancel an older run in the
same group. Observe the actual statuses; do not assume the timing or result.
For a deployment, use an appropriate separate group so newer CI work does not
cancel a run awaiting approval. Learners do not dispatch these runs.

## Slide 15: independent practice

Work on your own. Do not edit or rerun anything.

### 1. A build passed. Did the site publish?

Open attempt 1 of the
[Pages run](https://github.com/msfttoler/changelog-feed/actions/runs/42128928514/attempts/1).
Compare the build and deploy jobs. If a job failed, open the failed step and
record the error.

In this repository's Actions-based Pages deployment, **build** uploads the
site as an artifact and **deploy** publishes it. A green build alone does not
mean the site went live.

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

For a job that needs a private service and accepts public-fork PRs, recommend
which eligible runner option to investigate and name the missing plan,
network, cost, trust and operating details. Consider separating untrusted PR
validation from privileged access. This is a recommendation, not a runner
configuration exercise.

## Slide 16: self-check and debrief

Write three short customer handoffs: the Pages result and next owner check;
which checkout run does or does not apply to PR 4; and the timeout and runner
decisions with their owners. Mark anything you could not see as unknown.

If PR 4's head changes after a run, name the new evidence the owner needs.
Do not call a merge SHA stale only because it differs from the head.

## Slide 17: close

Save the evidence, owner and next authorized check for each customer answer.

References: [GitHub CLI `gh run view`](https://cli.github.com/manual/gh_run_view);
[Actions limits](https://docs.github.com/en/actions/reference/limits);
[workflow syntax: `timeout-minutes`](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idtimeout-minutes).
