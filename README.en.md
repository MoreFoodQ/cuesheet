<p align="center">
  <img src="assets/banner.png" alt="CueSheet" width="820">
</p>

<p align="center">
  <a href="https://github.com/MoreFoodQ/cuesheet/actions/workflows/test.yml"><img src="https://github.com/MoreFoodQ/cuesheet/actions/workflows/test.yml/badge.svg" alt="test"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license">
</p>

<p align="center"><a href="README.md">繁體中文</a> | English</p>

CueSheet is a command-line tool that reports the remaining usage quota of three AI coding agents on one machine: Claude Code, Codex CLI, and the Antigravity CLI (`agy`). It prints every quota window with its reset time and writes the same data as JSON, so scripts and other agents can check quota before they hand out work. Scheduled tasks can go through `cue relay`, which picks an agent that still has quota and hands the task to the next agent if the first one runs out partway.

## What it reports

| Agent | Quota windows |
|---|---|
| Claude Code | 5-hour and weekly, plus per-model weekly limits when the plan has them |
| Codex CLI | 5-hour and weekly for the `codex` limit, and the number of free reset credits |
| Antigravity `agy` | 5-hour and weekly for the Gemini group and for the Claude/GPT group |

Each agent in `agents.json` maps to one or more of these windows. CueSheet reports the lowest remaining value among them and names the window that sets it. Neon, Hydrogen, and Carbon, for example, all follow the Gemini group's 5-hour and weekly windows, and the lower one counts.

## Requirements

- Windows 10 or later. The tests also run on Linux, but the CLI integration has only been tested on Windows.
- Python 3.10 or later. There are no third-party dependencies.
- The CLIs you want to check, installed and signed in: `claude`, `codex`, `agy`. A missing CLI is reported as unavailable and does not affect the other two.

## Installation

```powershell
git clone https://github.com/MoreFoodQ/cuesheet.git
cd cuesheet
```

## Usage

```powershell
.\cue.ps1                  # query all agents, print a table, write data\latest.json
.\cue.ps1 --json           # print JSON instead of the table
.\cue.ps1 --only codex     # query some agents only: claude, codex, gemini
.\cue.ps1 --max-age 600    # reuse data\latest.json if it is less than 600 seconds old
.\cue.ps1 --agent luna     # report one agent and set the exit code
```

`python cue.py` accepts the same options. A full query takes 10 to 20 seconds because the three CLIs run in parallel.

Example output (the table is in Traditional Chinese):

```
■ 派工參考（剩餘＝該代理相關額度裡最少的那一個）
  狀態    代理                      剩餘  卡在                          重置
  [正常]  Claude Code（主控）       61%   每週（全部模型）              11/11 04:00（4 天 6 小時後）
  [偏低]  Luna（Codex gpt-6-luna）  11%   codex 每週                    11/09 23:18（3 天 1 小時後）
  [正常]  Gemini 4 Neon（agy）      85%   Gemini 組 每週                11/09 21:25（2 天 23 小時後）
  [正常]  Gemini 4 Hydrogen（agy）  85%   Gemini 組 每週                11/09 21:25（2 天 23 小時後）
  [用完]  agy 內的 Claude           0%    Claude／GPT 組 每週           11/09 22:43（3 天 1 小時後）
```

### Exit codes

With `--agent`, the exit code gives the agent's level: `0` ok, `1` low (below 20%), `2` exhausted (1% or less), `3` unknown. The thresholds are set in `agents.json`.

```powershell
.\cue.ps1 --agent luna --max-age 600
if ($LASTEXITCODE -ge 2) { "Luna is out of quota" }
```

## JSON output

Each query writes `data/latest.json`, which Git ignores. Scripts that only need a dispatch decision can read the `agents` array:

```jsonc
{
  "schema_version": 1,
  "generated_at": "2026-11-06T13:26:00+00:00",
  "agents": [
    {
      "id": "luna",
      "remaining_percent": 11.0,
      "limiting_bucket": "codex.weekly",
      "resets_at": "2026-11-09T15:18:37+00:00",
      "level": "low",
      "data_status": "ok",
      "notes": []
    }
  ],
  "providers": { "claude": {}, "codex": {}, "gemini": {} }
}
```

All times are UTC. `level` is one of `ok`, `low`, `exhausted`, `unknown`. `data_status` is `ok` for a live reading, `stale` for an old snapshot, and `unavailable` when nothing could be read. A `remaining_percent` of `null` means the value could not be read; the reason is in `notes` or in `providers.<name>.error`. `providers` holds every quota window for each agent. `unmapped_buckets` lists quota windows that no agent follows, and `models` holds the model check (same format as `cue models --json`, or `null` when model lists were not fetched).

## Claude Code skill

`skill/cuesheet/SKILL.md` tells Claude Code to check quota before it delegates work to Codex or `agy`, and gives a table for choosing an agent by task type. Install it with:

```powershell
.\install-skill.ps1
```

The script copies the skill to `~/.claude/skills/cuesheet/` and fills in the path to this repository.

## Scheduled relay (cue relay)

`cue relay` decides which agent runs a scheduled task based on quota. Tasks live in `relay.json`; each has a prompt, a working folder, and an agent order. At run time CueSheet checks quota, skips agents that are out, and gives the task to the first agent in the order that has quota. If that agent runs out partway, the next agent runs the task again. `cue relay` is not an AI and uses no quota itself.

```powershell
copy relay.example.json relay.json        # first time: copy the example and edit it
.\cue.ps1 relay --list                    # list tasks
.\cue.ps1 relay daily-notes --dry-run     # show who would run it, without running
.\cue.ps1 relay daily-notes               # run it
.\schedule-relay.ps1 -Task daily-notes -At 09:00   # add a daily 09:00 job to Windows Task Scheduler
```

A task looks like this:

```jsonc
"daily-notes": {
  "workdir": "C:\\path\\to\\project",
  "prompt": "Summarize the .md files in notes changed today into summaries/YYYY-MM-DD.md.",
  "order": ["claude", "sol", "neon"],     // who goes first; omit to use the default
  "min_remaining_percent": 20,            // agents below this move to the back
  "timeout_minutes": 30,
  "handover_on": "quota",                 // quota: hand over only when quota runs out; any_failure: on any failure
  "success_file": "summaries/latest.md"   // optional: the run counts as a success only if this file was written
}
```

Agents with at least `min_remaining_percent` left go first, in order. Agents that are low or whose quota could not be read go after them, and exhausted agents are skipped. A handover happens when the agent's output contains a quota-exhausted message, or when a failed run is followed by a quota check that shows the agent is out.

Exit codes: `0` success, `1` the task failed for a reason other than quota, `2` no agent had quota, `3` configuration error or the same task is already running. Every run is recorded in `data/relay/history.jsonl`, and each agent's full output is saved in `data/relay/logs/`.

Before and after each attempt, `cue relay` reads the agent's quota and records the difference in `data/relay/usage_samples.jsonl`, to build up how much quota each model uses per task. Each sample has a status, and only `clean` samples count toward cost: `stale_snapshot` (either reading was not live), `incomplete` (the task did not finish), `window_reset` (the quota window reset during the run), `capped` (usage reached 99% or more), and `concurrent` (another session of the same CLI wrote logs during the run, so you may have been using it at the same time). `.\cue.ps1 relay --stats` lists, for each task and model, the number of clean samples, the average quota used per run, and how many more runs the current quota allows.

### Picking models by difficulty

Instead of an `order`, a task can give a difficulty, and `cue relay` picks agents by tier (see "Tiers (cue tiers)"). This needs an AA key.

```jsonc
"weekly-research": {
  "workdir": "C:\\path\\to\\project",
  "prompt_file": "prompts/research.md",
  "difficulty": "hard",       // hard, normal, or easy
  "requires_shell": false     // optional: true keeps only platforms that can run shell commands unattended (Codex for now)
}
```

| Difficulty | Candidates | Who goes first |
|---|---|---|
| `hard` | Baseline tier or better | Highest AA score |
| `normal` | Baseline tier or better | Most runs left, once every candidate has 5 or more clean samples; otherwise `default_order` |
| `easy` | All | Weakest first, saving higher-tier quota for hard work |

The baseline is the first agent in `default_order` (Opus 5.5 medium, L3, by default); set `"baseline": "sol"` on a task to use another agent. You can also set `"min_tier": "L2"` or `"max_tier": "L4"` directly. Candidates are all agents in `runners.json`. Agents without an AA score are left out unless `tiers.local.json` gives them a tier. Agents that are out of quota are still skipped.

`--dry-run` prints each candidate's tier, score, and sample count, and why others were left out; the run history keeps the same lines. Tasks without a difficulty work exactly as before.

The models the relay uses are listed in `runners.json` in the repository. The default order uses one model from each platform, with similar Artificial Analysis scores:

| Order | Agent | Platform | Model | What it can do unattended |
|---|---|---|---|---|
| 1 | `claude` | Claude Code | `claude-opus-5-5` | Read and write files in the working folder; shell commands that need approval are denied |
| 2 | `sol` | Codex CLI | `gpt-6.2-sol` | Run commands in a sandbox that can only write the working folder |
| 3 | `neon` | Antigravity `agy` | `gemini-4-neon-medium` | Read and write files; shell commands are denied |

The three draw on separate quotas, so when one runs out the other two can still take over.

Since 2026-11-19 the third slot is Neon medium: AA 54.9 (L2) at $1.90 per task. It shares the Gemini group quota with Hydrogen and Carbon and has no quota of its own. Neon is new, and so far only AA scores it. Before that, on 2026-11-18, Argon medium (AA 47.6) was replaced by Hydrogen high: AA 50.8, Arena Agent 14.9% (Argon high: 10.0%), CursorBench 54.3% (Argon medium: 52.8%), at $1.87 per task, less than half of Argon medium ($4.31). Hydrogen draws only on the Gemini group quota. Use Hydrogen at high; at medium it scores 41.2.

`runners.json` also defines these runners. None is in the default order; difficulty-based picking uses them, or you can add them to a task's `order`. Scores are from the Artificial Analysis (AA) index as of 2026-12-16:

| Runner | Model and effort | AA | Cost per task | Use |
|---|---|---|---|---|
| `neon-high` | agy `gemini-4-neon-high` | 60 | $3.74 | first for hard tasks |
| `sol-xhigh` | Codex `gpt-6.2-sol` xhigh | 56 | $0.65 | hard tasks; shares the Codex quota with Sol |
| `hydrogen` | agy `gemini-4-hydrogen-low` | 27 | $0.37 | easy tasks; the cheapest agy option |
| `luna` | Codex `gpt-6-luna` | 18 | $0.05 | easy tasks; shares the Codex quota with Sol |
| `carbon` | agy `gemini-4-carbon-medium` | 58 | $6.59 | optional; picked only if your account has it |

Hydrogen moved from high to low: at high (51, $1.87) and xhigh (54, $3.16) it scores below Neon medium (55, $1.90), so only low is worth having, for saving quota. At the same effort Carbon trails Neon on AA, Arena Agent, Epoch ECI, and CursorBench and costs more, so it ranks behind Neon high. agy 1.5.31 (December 2026) dropped Argon and Gemini 3.8 Flash, and those runners are gone.

`carbon` is marked optional (`"optional": true`) because not every account has Gemini 4 Carbon. Without it, `cue models` shows `帳號沒有（選用）` (not in your account), with no warning or replacement suggestion, and difficulty-based picking leaves it out. With it, hard tasks try it after Neon high. Carbon draws on the Gemini group quota and has its own `carbon` agent in `agents.json`.

If a model no longer exists (renamed or retired), each CLI returns a specific error. `cue relay` recognizes these errors, records the attempt as "model missing", hands the task to the next agent, and asks you to run `cue models`.

## Changing models (runners.json and cue models)

Platforms add, rename, and retire models over time. CueSheet keeps what it reads live separate from what you decide:

| What | Where it comes from |
|---|---|
| Quota and reset times on all three platforms | Queried from each CLI on every run; quotas for new models appear automatically |
| Which models share each Gemini group | Read live from the `agy` response, for example "Gemini 組（Neon、Carbon、Hydrogen）" |
| Models each platform offers now | Queried live by `cue models`: Claude Code `initialize`, Codex `model/list`, and `agy models` |
| Which model and effort the relay uses | `runners.json`, set by you |
| Which quota windows each agent follows | `agents.json`, set by you |

### runners.json format

```json
{
  "default_order": ["claude", "sol", "neon"],
  "runners": {
    "claude": {"platform": "claude", "model": "claude-opus-5-5", "effort": "medium", "family": "opus"},
    "sol": {"platform": "codex", "model": "gpt-6.2-sol", "effort": "medium", "family": "sol"},
    "neon": {"platform": "agy", "model": "gemini-4-neon-medium", "effort": "medium", "family": "neon"},
    "carbon": {"platform": "agy", "model": "gemini-4-carbon-medium", "effort": "medium", "family": "carbon",
               "optional": true, "quota_agent": "hydrogen"}
  }
}
```

- `platform`: `claude`, `codex`, or `agy`. CueSheet builds the unattended command for that platform.
- `model`: the model id, exactly as `cue models` lists it.
- `effort`: reasoning effort, optional. `agy` model ids already include an effort, such as `-medium`.
- `family`: the model family, which `cue models` uses to find newer versions.
- `optional`: skip quietly, with no warning, when your account does not have the model.
- `quota_agent`: which agent in `agents.json` holds this runner's quota; defaults to the runner id.
- Your `relay.json` can also contain `runners`. List only the fields to change; the rest comes from `runners.json`. For example, to run one task on Fable: `"runners": {"claude": {"model": "claude-fable-5-2"}}`.

### Checking and updating

```powershell
.\cue.ps1 models            # list models on all three platforms and check each model in runners.json
.\cue.ps1 models --update   # write newer versions from the same family back to runners.json
.\cue.ps1 models --json     # print JSON
```

Each relay model gets one of four states: `正常` (ok), `可升級` (a newer version of the same family exists), `不存在` (missing; the newest version of the same family is shown), and `未知` (the platform's model list could not be read). For Codex models, the reasoning effort is checked against the efforts the model supports.

`--update` only moves to a newer version of the same family, for example `gpt-6-sol` to `gpt-6.2-sol` or `claude-opus-4-8` to `claude-opus-5-5`. The family and version come from the model id (`claude-<family>-<version>`, `gpt-<version>-<family>`, `gemini-<version>-<family>-<effort>`), and the highest version wins. The changes are printed, and `runners.json` is in Git, so a wrong change can be reverted.

### Alerts during normal quota checks

Each `cue` run also fetches the model lists in the background, at no quota cost and in parallel with the quota check. The "需要注意" (needs attention) section at the end lists:

- Quota windows that no agent follows, usually a new model's own quota (such as Claude's weekly Fable quota).
- New models. CueSheet records the models it has seen in `data/models_seen.json` and flags a model for 7 days after it first appears. The first run only records the baseline.
- Relay models that are missing, can be upgraded, or do not support the configured effort.
- New versions of the three CLIs. New models often need a newer CLI; for example, Codex CLI 0.164.0 did not list GPT-6.2 Sol and 0.170.0 does. The check only compares version numbers and never installs anything: Codex and Claude Code are compared against the npm registry (Claude Code on your update channel, stable or latest), and agy checks for updates itself at startup, so CueSheet reads its last result. `cue models` also lists the three versions at the top.

Add `--no-models` to skip the model lists. They are also skipped with `--agent` or `--only`.

### Updating CueSheet yourself

1. Run `.\cue.ps1 models` and look for relay models marked `不存在` or `可升級`.
2. For a newer version of the same family, run `.\cue.ps1 models --update`.
3. To switch to a different family (for example Hydrogen to Carbon), edit `model` and `family` in `runners.json`, copying the model id from `cue models`.
4. If a new model has its own quota, add an agent to `agents.json` with the quota id from `providers` in `cue --json`. To make a relay runner follow that quota, add `"quota_agent": "<agent id>"` to its entry in `runners.json`.
5. Run `.\cue.ps1 relay <task> --dry-run` to check the command.

### Not done yet

`cue models` only finds newer versions within a family. `cue tiers` shows which models across families are in the same tier; to have the relay pick by tier, give the task a `difficulty` (see "Picking models by difficulty").

Things to keep in mind when writing tasks:

- The agent that takes over does not know how far the previous one got and starts again. Tasks that write their result to a file are safe to run twice.
- Nobody is there to approve tools, so tools that need approval are denied. `agy` still exits with code 0 when this happens; `cue relay` recognizes the message and records a permission problem. Tasks that only read and write files are the most reliable.
- Scheduled jobs run only while you are signed in to Windows, because each CLI keeps its sign-in under your user account.

## Comparing models (cue rank)

`cue rank` answers: where does my model stand on each leaderboard, which models are as good or better and cost less, and can I use them?

```powershell
.\cue.ps1 rank opus                    # Opus (effort from runners.json, or medium)
.\cue.ps1 rank opus --effort high
.\cue.ps1 rank gemini-4-neon-medium     # agy model ids include the effort
.\cue.ps1 rank hydrogen --all           # also list models outside your subscriptions
.\cue.ps1 rank opus --margin 5          # count models up to 5 points below as close (default 3)
.\cue.ps1 rank opus --limit 40          # show up to 40 models per leaderboard (default 15)
.\cue.ps1 tiers                         # group your models into L1–L5 by AA index
.\cue.ps1 boards --refresh              # fetch leaderboard data again
```

Each leaderboard gets its own table; scores from different leaderboards are never added or converted. Each table shows:

- The baseline (★), higher-scoring models (↑), and models slightly below but within range (≈).
- Cost, and how much more or less it is than the baseline. Each leaderboard defines cost differently; the definition is in the table header.
- Whether you can use it: `已設定 <agent>，<quota>` (configured), `平台有（<platform>），未設定` (on the platform, not configured), `平台有，但沒有這個強度` (effort not offered), or `無訂閱` (not in your subscriptions).
- Source and data date.

When a leaderboard has more than 15 matches, models cheaper than the baseline are kept first, then those closest in score. The table ends with how many were left out.

When a leaderboard lacks the requested effort (Arena has no Opus 5.5 medium, for example), the nearest effort is used and the header says so. Leaderboards that do not split by effort are marked too.

Two summaries follow: models that are as good or better and cheaper on some leaderboards (by the leaderboard's cost per task, not subscription quota), and API list prices.

Current sources (no account or key needed, except AA):

| Leaderboard | Measures | Per effort | Cost | Source |
|---|---|---|---|---|
| Artificial Analysis Intelligence Index | General intelligence (knowledge work, coding, scientific reasoning, general knowledge) | Yes | Average cost per task | Artificial Analysis official API (your own free key) |
| Arena Agent | Relative improvement on real user agent tasks | Yes | Median cost per task | LMArena (CC BY 4.0) |
| Epoch Capabilities Index | Combined capability across benchmarks | No | None | Epoch AI (CC BY 4.0) |
| CursorBench (via Epoch) | Real coding work in Cursor | Yes | Cost per task | Epoch AI (CC BY 4.0) |
| SciCode (via Epoch) | Scientific programming | Yes | None | Epoch AI (CC BY 4.0) |
| CritPt (via Epoch) | Research-level physics reasoning | Yes | None | Epoch AI (CC BY 4.0) |
| GPQA Diamond (OpenRouter) | Graduate-level science questions | No | Cost per task | OpenRouter (CC BY 4.0) |
| API list prices | Price per million tokens | | | models.dev (MIT) |

Leaderboard data is refreshed once a day and stored in `data/boards/`, which Git ignores. If a source fails, its last data is kept and marked as old; the other sources still update. `cue boards` shows each source's status.

New models usually take a few days to appear on the no-key leaderboards (on 2026-11-18, GPT-6.2 Sol was not listed yet). Artificial Analysis is the fastest: it had GPT-6.2 Sol at every effort on the same day.

### Connecting Artificial Analysis (optional)

The AA website terms forbid automated scraping, so CueSheet uses only the official API, with your own key.

1. Sign up at [artificialanalysis.ai](https://artificialanalysis.ai/) and request a free API key.
2. Put it in `config.json` in the repository (ignored by Git): `{"aa_api_key": "your key"}`. Or set the environment variable `CUESHEET_AA_KEY`; it wins when both are set.
3. Run `.\cue.ps1 boards --refresh`.

The free key allows 100 requests a day. Each refresh uses 4 (the list has 4 pages). Data refreshes automatically once a day; `--refresh` fetches again. Without a key, AA is shown as disabled and the other leaderboards still work. AA data stays on your machine. The terms require attribution and forbid redistributing the raw data, so CueSheet shows scores but offers no export.

When a model disappears from AA (for example, after it is deprecated), its last score is kept and marked `已下榜` (dropped).

### Tiers (cue tiers)

`cue tiers` groups each model and effort into five tiers by AA index, listing only models in your subscriptions. It answers questions like "which models around 50 can I use?":

| Tier | AA index | For |
|---|---|---|
| L1 frontier | 55 and up | Research and the hardest problems |
| L2 high-end | 50 and up | Hard work |
| L3 everyday | 45 and up | Most work |
| L4 light | 35 and up | Well-defined work |
| L5 quick chores | below 35 | Many simple chores |

The bands live in `tiers.json`. They are fixed ranges rather than "within N points of another model", so A and B, and B and C, can't end up in the same tier while A and C are far apart. Models without an AA score are shown as unranked and are never estimated from other leaderboards. To change the bands or assign a tier by hand, use `tiers.local.json` (ignored by Git):

```json
{"overrides": {"gemini-3-8-flash:low": "L5", "some-model": "L4"}}
```

The AA table in `cue rank` also shows each model's tier, and the header gives the baseline's tier. When AA changes its index version (`index_version`), the bands need recalibrating.

Model names are aligned with fixed rules: lowercase, `.` and spaces become `-`, and the effort in parentheses or after an underscore is split off, so `Claude Opus 5.5 (Max)`, `claude-opus-5-5_medium`, and `anthropic/claude-opus-5.5` all become `claude-opus-5-5`. Exceptions go in `model_map.json`; your own overrides and names to hide go in `model_map.local.json` (ignored by Git), in the same format:

```json
{"aliases": {"arena_agent": {"hy4": "some-model-key"}}, "ignore": {"*": ["model-to-hide"]}}
```

## How quota is read

Each agent is queried through a read-only command of its own CLI. These commands do not start a model turn and do not use quota. CueSheet does not read, store, or send credentials; each CLI handles its own sign-in. [SECURITY.md](SECURITY.md) lists everything CueSheet reads and writes.

| Agent | Command | Limitations |
|---|---|---|
| Claude Code | `claude -p --input-format stream-json` with a `get_usage` control request | The control protocol is internal and undocumented, so a Claude Code update can change it. The query runs with `--no-session-persistence` and leaves no session file. |
| Codex CLI | `codex app-server`, method `account/rateLimits/read` | The app server is marked experimental. If the call fails, CueSheet reads the last `rate_limits` entry in `~/.codex/sessions` and marks the result `stale`. A window whose reset time has passed since that snapshot is reported as unknown. |
| Antigravity `agy` | `agy -p "/usage" --output-format json` | Reports remaining fractions only. Older `agy` versions send `/usage` to the model as a prompt; CueSheet detects this from `num_turns` and reports the agent as unavailable. |

In Git Bash, running `agy -p "/usage"` by hand sends a prompt to the model. MSYS path conversion rewrites `/usage` to `C:/Program Files/Git/usage` before `agy` sees it. Run the command from PowerShell instead. CueSheet passes arguments directly and is not affected.

The Codex app server also has a method, `account/rateLimitResetCredit/consume`, that spends a reset credit. CueSheet never calls it.

In local Codex session logs, every model, including `gpt-6-luna`, reports against the `codex` limit. OpenAI does not document this.

Last tested with Claude Code 2.1.311, codex-cli 0.170.0, and agy 1.5.11 on 2026-11-18.

## Configuration

`agents.json` maps agents to quota windows and sets the low and exhausted thresholds. The included agents are `claude`, `sol`, `luna`, `neon`, `hydrogen`, `carbon`, and `agy-3p`. Windows listed under `buckets` must exist in the provider's output; windows under `optional_buckets` count only when present.

`runners.json` sets the relay models and the default order; see "Changing models" above.

If a CLI is not on `PATH`, copy `config.example.json` to `config.json` and set its location. Git ignores `config.json`.

## Development

```powershell
python -m unittest discover -s tests
```

The tests parse recorded CLI responses and model lists, and the relay tests simulate exhausted quota with fake agents. No AI CLI is called. Each agent has its own module in `cuesheet/` (`claude.py`, `codex.py`, `gemini.py`), so a change in one CLI's output usually needs a fix in one file.

## Related projects

[CodexBar](https://github.com/steipete/CodexBar) is a macOS menu bar app covering many providers. [caut](https://github.com/Dicklesworthstone/coding_agent_usage_tracker) is a cross-platform Rust CLI. [cclimits](https://github.com/cruzanstx/cclimits) is a CLI for macOS and Linux. [Token Monitor](https://github.com/Javis603/token-monitor) is a desktop widget. Several of these read OAuth tokens or browser cookies and call provider APIs directly. CueSheet runs each CLI's own read-only command and reports which quota window limits each agent.

## License

[MIT](LICENSE)
