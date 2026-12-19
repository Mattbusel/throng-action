# throng agent swarm

Runs AI coding agents in parallel on an issue. Opens a pull request only if your build and tests pass.

- Comment `/throng` on an issue, or label it `throng`. Agents work on it in parallel.
- Checks every change with your real build and tests. No pass, no pull request.
- Pushes `throng/<issue>-<title>`, opens the pull request and comments the check result, tokens and cost.
- Uses your own keys: Claude Code (`claude setup-token`), Anthropic, OpenAI, Gemini, OpenRouter or DeepSeek. No markup.
- Runs on your Actions minutes. Free and open source (MIT).

## vs the others

| | throng | Claude Code Action | Codex Action | Copilot coding agent |
| --- | --- | --- | --- | --- |
| Opens a PR only if your build and tests pass | Yes | No | No | No |
| Parallel agents on one shared build engine | Yes | No | No | No |
| Any model or your Claude plan, no markup | Yes | Claude only | OpenAI only | Copilot credits |
| Open source | MIT | Yes | Yes | No |

Full comparison with sources: https://github.com/Mattbusel/throng/blob/main/docs/compare.md

## Use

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
        with:
          claude-code-oauth-token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

Then comment `/throng add a --json flag to the export command` on any issue.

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

The job exits 0 on a verified change, 3 when no change passed, 1 on an error.

## Run history (opt-in)

Nothing goes to throng cloud unless you set `run-key` (create one on your account page at https://throng.tensorust.com/account). With a key, after each run the job sends one run summary to https://throng.tensorust.com/api/runs: the repository name, the event and issue or pull request number, the first 500 characters of the goal, the status and check line, tests passed and failed, tokens, cost, provider and model, the pull request URL and branch, and the Actions run link. It is authenticated with the run key alone. The workflow's GitHub token is never sent to throng cloud; it is used only for the GitHub API and to push the branch.

To stop reporting while keeping a key, set `report = false` in `.github/throng.toml`. Without `run-key` the Action sets `THRONG_NO_REPORT=1`, so no throng version reports.

## Links

- throng: https://github.com/Mattbusel/throng
- Docs: https://throng.tensorust.com/docs
- GitHub App (no YAML, private repos): https://throng.tensorust.com/install
