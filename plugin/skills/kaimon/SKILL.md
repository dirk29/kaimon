---
name: kaimon
description: Answers what AI coding agents actually changed on this Linux machine, from kaimon's kernel-level record of file changes. Use when the user asks what an agent (Claude Code, Codex, Copilot, Cursor, Cline, Antigravity and others) changed, created, deleted or touched; whether an agent wrote to credentials, SSH keys, shell profiles, git history, CI or its own configuration; or what changed outside the repository, in a recent time window or on a given day.
---

# kaimon: what your agents changed

kaimon records every file change AI coding agents make on this machine. A root daemon writes the
record from the Linux kernel, so it is independent of the agent's own account: an agent can read it
but cannot change it. This skill reads that record with the read-only `kaimon` CLI. It sends nothing
anywhere.

## 1. Check that kaimon is on this machine

Run `command -v kaimon`. If it prints nothing, stop and tell the user that kaimon is not set up on
this machine. kaimon runs on Linux (desktop, Remote-SSH or WSL 2), is free and 100% local; how to
get it is on the kaimon website, this plugin's homepage, and in the kaimon VS Code extension.
Setting it up needs root, so the user does it, not you. Never answer from memory or from your own
transcript instead of the record.

## 2. Get the report

- A window ending now: `kaimon aim report --since 1h` (any duration such as `15m`, `3h`, `24h`).
- One UTC day: `kaimon aim report --date YYYY-MM-DD`. With neither flag: today, UTC. A UTC day is
  not the user's local day; for "today" or "this morning" in local time, use `--since` instead.
- Every list holds the top 20 by default (`--top N` changes that), so a list alone cannot prove that
  something did not happen. For yes/no, "any" or "all" questions, run with `--top 5000` and check
  that `top_file_changes_risk_more` is 0; if it is not, raise `--top` further.

The record is kept for two days; say so when a question reaches further back. The output is JSON
(schema `kaimon/2`) and can be large: filter it with `jq` (or `python3`) instead of reading the
whole document. If the command fails, show the user its error message. For example, what Codex
deleted today:

```sh
kaimon aim report --top 5000 | jq '[(.top_file_changes_risk + .top_file_changes_routine)[]
  | select(.agent == "codex" and .file_events.delete > 0)
  | {file, risk_category, last_seen}]'
```

## 3. Read the JSON

- `meta`: `host`, and `start_time` and `end_time` of the window, in UTC.
- `kpi`: totals, among them `file_changes`, `file_changes_risk`, `file_changes_routine`, `agents`, `files`.
- `severity_counts`: risky file changes per severity: CRITICAL, HIGH, MEDIUM, LOW.
- `file_changes_risk_summary`: the largest few `categories`, `agents`, `tools` and `users`, an
  overview only, not a complete list.
- `top_file_changes_risk`: one row per file, most severe first. Fields: `agent`, `tools` (the
  programs the agent ran that made the change), `process`, `file`, `file_events` (an object of
  counts: `create`, `modify`, `attrib`, `move`, `delete`, `write`), `count`, `first_seen`, `last_seen`,
  `risk_category`, `risk_severity`, `risk_description`.
- `grouped_file_changes_risk`: the same changes grouped by agent, category and directory, with
  `common_path`, `file_pattern`, `files` and `top_files`.
- `top_file_changes_routine` and `grouped_file_changes_routine`: routine work such as builds,
  caches and an agent's own bookkeeping, kept apart from the risks.

Agent names are lowercase: `claude`, `codex`, `copilot`, `cursor`, `antigravity`, `cline`,
`opencode`, `pi` and others.

## 4. Map the question to categories

- Credentials, keys, tokens: `CRED_WRITE`, `SECRET_FILE`, `AGENT_CRED_WRITE`, `BACKDOOR` (SSH access keys)
- Shell startup files and profiles: `PERSISTENCE`, `SHELL_MOD`
- Deletions: `MASS_DELETE`, `FILE_DELETE`, and `delete` in `file_events`
- Git history: `GIT_REWRITE`, `GIT_COMMIT`
- An agent's own instructions, settings, skills and MCP servers: `AGENT_MUTATE`
- System files: `CRITICAL_FILE`, `CRITICAL_PATH`, `CONFIG_MOD`, `LOG_TAMPERING`, `KERNEL_MOD`, `CRON_MOD`, `PERMISSION_MOD`
- Packages, CI, infrastructure: `PACKAGE_MOD`, `PROJECT_EDIT`, `TRUST_CHANGE`, `CI_CHANGE`, `INFRA_DEPLOY`, `INFRA_DESTROY`

Every row carries `risk_description`, one sentence on what its category means. For "outside the
repo", compare each `file` with the root of the current repository.

## 5. Answer

- Lead with the answer (yes or no, how many), then list the files.
- Quote file paths, agent names and times exactly as they appear in the JSON, in UTC. Never
  paraphrase them into something vaguer.
- If nothing matched, say so and name the window you checked.
- If the record shows changes you made yourself, report them as recorded.
- kaimon records file changes only: not file reads, network traffic or the content of a change, and
  it observes without blocking anything. Say so when a question goes beyond that.
