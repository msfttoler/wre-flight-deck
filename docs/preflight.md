# Preflight workflow tour

`Preflight` (`.github/workflows/preflight.yml`) is a real CI workflow for
Flight Deck. It is written to be read: every block answers a question a
customer asks about GitHub Actions. It calls one reusable workflow,
`.github/workflows/price-check.yml`, which starts the app on the runner and
prices a real quote through the API.

It does not deploy anything. The optional package job builds a source
tarball behind an approval gate and uploads it as a short-lived artifact.

## What each job shows

| Job | Customer question it answers | Actions features |
|---|---|---|
| What is this run testing? | "Which commit did that green check test?" | `fetch-depth: 2`, `github.sha`, PR head SHA, job summary, `::notice` |
| Tests (Node 24 / 26) | "Why did the check fail, and where?" | matrix from `case()` + `fromJSON`, `fail-fast: false`, step `id` + `outcome`, `::error file=,line=`, artifact with `if: ${{ !cancelled() }}` |
| Smoke test / Quote SEA to DEN | "Does the running app still price correctly?" | reusable workflow with typed inputs and an output, `background: true` + `cancel:`, step `timeout-minutes` |
| Package release candidate | "Does green mean we can ship?" | `if: inputs.package`, `environment` with a required reviewer, YAML anchor reuse |
| Preflight result | "Which one check do we require?" | `if: ${{ !cancelled() }}`, `toJSON(needs)`, `contains(needs.*.result, ...)`, `permissions: {}` |

Workflow-level settings show the rest: `run-name`, `workflow_dispatch`
inputs (string, choice, boolean), `paths-ignore`, least-privilege
`permissions`, `concurrency` with `cancel-in-progress`, and
`defaults.run.shell: bash` (which turns on `pipefail`).

## Run it

From the **Actions** tab, choose **Preflight**, then **Run workflow**. Pick the
branch, a reason, `full` or `quick` coverage, and whether to package. Or use
the GitHub CLI:

```bash
gh workflow run preflight.yml --repo msfttoler/wre-flight-deck \
  -f reason="Class demo" -f coverage=quick -f package=false
gh run watch --repo msfttoler/wre-flight-deck
```

Opening a pull request that changes anything outside `docs/` also runs it.

## Recreate it in your own fork

1. Fork the repository. Forks do not run workflows until you open the
   **Actions** tab and enable them.
2. For the package job, create an environment named `release-candidate` in
   **Settings > Environments**. Add yourself as a required reviewer and set
   **Deployment branches and tags** to the `main` branch only.
   Required reviewers on Free, Pro and Team plans work on public repositories.
3. Run **Preflight** from the Actions tab.

`background:` steps and the `case()` function are available on GitHub.com and
GitHub Enterprise Cloud. Check your GitHub Enterprise Server release notes
before copying them there.
