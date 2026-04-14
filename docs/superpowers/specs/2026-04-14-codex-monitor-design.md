# Codex Monitor Design

## Goal

Extend the existing Agent Monitor so it can show running `Codex` work alongside existing `Claude` entries in the same `ACTIVE` and `HISTORY` sections.

Scope for this iteration:

- Include `Codex` desktop main threads
- Include `Codex` automation threads
- Mix `Claude` and `Codex` rows in the same lists
- Do not split out Codex sub-agents or worker jobs
- Do not write into `~/.codex`; read-only integration only

## Data Sources

### Claude

Keep the current behavior:

- Read `~/.claude/agent-status.json`
- Recover active sessions from running `claude` processes

### Codex

Read metadata from:

- `~/.codex/state_5.sqlite`
- `threads` table only for this iteration

Use the following fields:

- `id`
- `title`
- `updated_at`
- `created_at`
- `archived`
- `cwd`
- `tokens_used`
- `model`
- `rollout_path`

Treat titles beginning with `Automation:` as automation rows.

## Active-State Detection

Codex should not be treated as active based on recent thread metadata alone.

Active Codex rows are detected by combining:

- recent thread metadata from `threads`
- recent per-thread activity from `~/.codex/logs_2.sqlite`

Matching strategy for the first version:

- read recent unarchived threads from `threads`
- read thread ids with recent activity from the `logs` table
- treat threads with recent log activity as `running`
- treat recent non-running, unarchived threads as `history`

This avoids false positives from stale thread history while keeping the integration read-only.

Tightening rule for the current iteration:

- do not show every recently touched Codex thread in `ACTIVE`
- keep at most two non-automation Codex main threads in `ACTIVE`
- keep at most one Codex automation thread in `ACTIVE`
- use a stricter recent-activity window for main threads than for automation
- any other recent Codex thread falls back to `HISTORY`

Thresholds:

- main thread active window: 40 seconds
- automation active window: 60 seconds

This still biases toward hiding just-finished work quickly, but is slightly more permissive for recently active main threads than the stricter single-thread mode.

## Display Model

The UI keeps the existing structure:

- one `ACTIVE` section
- one `HISTORY` section

Each displayed row is normalized into the same shape the UI already expects, with one added field:

- `source`: `claude` or `codex`

Display rules:

- active rows remain two-line rows
- history rows remain one-line rows
- Claude rows use a visible source prefix `A`
- Codex rows use a visible source prefix `X`
- Claude and Codex both use compact theme-style names instead of raw execution labels
- Codex automation rows use the automation title directly as the visible theme name
- Claude keeps its internal raw `name` for sorting and recovery, while visible text comes from `display_name`

## Unified Thread Naming

Visible names should be short, readable, and stable across refreshes.

Rules:

- Claude names render as `A <theme>`
- Codex names render as `X <theme>`
- the theme should read like a compact topic, not a raw imperative sentence
- Codex derives the theme from the first non-empty title line
- Claude derives the theme from the most recent plain-text user message in the transcript
- normalize Git repository URLs to repository names such as `cc_agent_monitor`
- strip filler phrasing such as skill lists, "帮我", and "告诉我"
- compress common action phrases into a stable suffix such as `试跑`, `优化`, `分析`, `规划`, `安装`, `修复`, or `检查`
- combine the clearest object with the action suffix to form a compact theme
- fall back to a trimmed compact phrase when no structured object can be extracted
- ignore tool-result-only Claude user entries when building the theme
- fall back to the original Claude label when no suitable user text is available

Examples:

- `克隆 git@github.com:lmx0412/cc_agent_monitor.git...` -> `X cc_agent_monitor 试跑`
- `用 frontend-design 和 teach-impeccable 检查并优化这个网站前端` -> `X 网站前端优化`
- `用last 30 days skill告诉我最近的热点` -> `X 近期热点分析`
- recent Claude transcript about frontend cleanup -> `A 网站前端优化`

Stability rules:

- automation rows keep the same visible theme unless the automation title changes
- generated names are deterministic from the title text, not from timestamps
- minor wording noise should not produce large visible name changes

## Status Mapping

### Claude

No change.

### Codex

- running process + matched thread -> `running`
- recently ended/unarchived thread placed in history -> `done`
- archived Codex threads are excluded from active recovery

For the first version:

- show `tokens_used` for Codex rows when available from `threads`
- prefer `rollout-*.jsonl` token usage breakdowns when available for Codex cost estimation
- compute a high-confidence Codex cost range from uncached input, cached input, and output token classes
- render Codex cost in compact UI form such as `~$13-15`
- only fall back to a coarse single-price approximation when no rollout usage breakdown is available
- mark Codex cost as approximate in the UI
- detail text comes from thread title only
- history population can be based on recent non-running unarchived threads

## Sorting

Mixed sorting rules:

- `running` before non-running
- Claude active rows with `wN tM` labels keep their current window-based ordering
- Codex rows sort by most recent `updated_at`
- history rows sort by most recent end/update time

## Failure Behavior

If Codex data cannot be read:

- the monitor must still work for Claude
- Codex rows are silently omitted

If SQLite is locked or malformed:

- catch and ignore the failure for that refresh cycle

## Validation

Validation for this implementation:

1. Load mixed Claude and Codex rows without breaking the current UI
2. Show a running Codex desktop thread in `ACTIVE`
3. Show a running Codex automation thread in `ACTIVE`
4. Keep Codex rows out of `ACTIVE` when there is no recent log activity
5. Keep Claude behavior unchanged
