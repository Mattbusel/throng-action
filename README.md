# throng agent swarm

Runs AI coding agents in parallel on an issue. Opens a pull request only if your build and tests pass.

- Comment `/throng` on an issue, or label it `throng`. Agents work on it in parallel.
- Checks every change with your real build and tests. No pass, no pull request.
- Pushes `throng/<issue>-<title>`, opens the pull request and comments the check result, tokens and cost.
- Uses your own keys: Claude Code (`claude setup-token`), Anthropic, OpenAI, Gemini, OpenRouter or DeepSeek. No markup.
- Runs on your Actions minutes. Free and open source (MIT).

## Preview a run without a model key

Save this as `.github/workflows/throng-preview.yml` on your default branch.
Under **Actions**, choose **Preview Throng** and select **Run workflow**.

```yaml
name: Preview Throng
on: workflow_dispatch
permissions: { contents: read }
jobs:
  preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: Mattbusel/throng-action@v1
        env:
          THRONG_NO_REPORT: "1"
        with:
          version: v0.5.20
          goal: Add a test for an empty export
          dry-run: "true"
```

Open the **Run throng** log and look for `"dry_run": true`. The plan shows
the goal, proposed branch and intended GitHub operation. For example, a preview
with run ID `100` proposes `throng/run-100-add-a-test-for-an-empty-export`.
A `provider_error` is expected without credentials. The top-level `"report": null`
confirms reporting is disabled, even if the nested config shows its default.
This preview uses runner time but starts no agents, runs no project tests and
pushes nothing.

[Set up your first verified change](https://throng.tensorust.com/start?source=marketplace)
or [run a change from an issue](#run-a-change-from-an-issue). You can run the open-source Action without a
Throng subscription. Your model provider and GitHub Actions may charge for usage.

## vs the others

| | throng | Claude Code Action | Codex Action | Copilot coding agent |
| --- | --- | --- | --- | --- |
| Opens a PR only if your build and tests pass | Yes | No | No | No |
| Parallel agents on one shared build engine | Yes | No | No | No |
| Any model or your Claude plan, no markup | Yes | Claude only | OpenAI only | Copilot credits |
| Open source | MIT | Yes | Yes | No |

Full comparison with sources: https://github.com/Mattbusel/throng/blob/main/docs/compare.md

## Run a change from an issue

1. Add a repository secret, e.g. `CLAUDE_CODE_OAUTH_TOKEN` (run `claude setup-token`).
2. Turn on Settings > Actions > General > "Allow GitHub Actions to create and approve pull requests".
3. Add `.github/workflows/throng.yml`:

```yaml
name: throng
on:
  issue_comment: { types: [created] }
  issues: { types: [labeled] }
permissions: { contents: write, pull-requests: write, issues: write }
jobs:
  throng:
    if: startsWith(github.event.comment.body, '/throng') || github.event.label.name == 'throng'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: Mattbusel/throng-action@v1
        env:
          THRONG_NO_REPORT: "1"
        with:
          claude-code-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

Then comment `/throng add a --json flag to the export command` on any issue.

## Read the result

After an agent run, open the workflow summary. Check **Status** and **Check**
before following the pull request link. **False "done" caught** counts worker
claims rejected by the checks. For example, `1 of 3` means one proposed change
failed verification. The final result can still be verified if another passed.

The summary and verification result are available without cloud history.
[Set up run history](https://throng.tensorust.com/start?source=github-action)
if you want to compare results across runs. Opening the link does not change
the workflow.

When a run does not verify, the Action summary includes a recovery link.
With reported run history, [Pro recovery tools](https://throng.tensorust.com/account?source=github-action&intent=recovery&plan=pro&interval=month)
group unresolved attempts, compare the most recent verified result, and let
authorized users retry eligible failed GitHub jobs. Pro also offers monthly
reported model-spend warnings and a 1,000-run retention limit.

### Choose whether to send run history

Both examples set `THRONG_NO_REPORT: "1"`. Keep it to disable reporting.
The CLI version and the Action version are separate. In Throng v0.5.20,
reporting defaults to on for completed runs. Without a run key, that version
can send the job's GitHub token to Throng Cloud to authenticate the report.

To enable history intentionally, store your run key as an Actions secret,
set `run-key: ${{ secrets.THRONG_RUN_KEY }}` under `with`, then remove
`THRONG_NO_REPORT`. Setting `report = false` in `.github/throng.toml` also disables
reporting. The report includes the repository, event, up to 500 characters
of the goal, check results, provider, model, usage, cost, branch and run links.
Review those fields before enabling history.

## Options

Optional `.github/throng.toml`:

```toml
provider = "auto"   # or claude-code, anthropic, openai, gemini, openrouter, deepseek
model = ""          # empty: the provider's default
agents = 3
budget_usd = 5.0
autofix = false     # fix failing CI on pull request branches (add a workflow_run trigger)
review = false      # review new pull requests (add a pull_request trigger)
```

Inputs: `version`, `github-token`, `claude-code-oauth-token`, `anthropic-api-key`, `openai-api-key`, `gemini-api-key`, `openrouter-api-key`, `deepseek-api-key`, `goal`, `config`, `dry-run`, `run-key`.
Outputs: `status`, `verified`, `pr_url`, `pr_number`, `branch`, `cost_usd`, `tokens`.

A verified change, skipped task or preview can all exit with code 0.
Use `verified` to check whether a change passed. The CLI exits 3 when no
change passed and 1 on an error.

## Links

- throng: https://github.com/Mattbusel/throng
- Docs: https://throng.tensorust.com/docs
- GitHub App (no YAML, private repos): https://throng.tensorust.com/install
