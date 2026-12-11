# kaimon: ask your agent what your agents changed

Ask your coding agent in plain words what AI agents actually changed on this Linux machine: "Did
Claude change credential files in the last hour?", "What did Codex delete today?", "What did you
change outside this repo?". The agent answers from kaimon's record of file changes, which a root
daemon writes from the Linux kernel, not from its own account of the session.

## Requirements

The kaimon daemon on the same Linux host: your Linux desktop, a Remote-SSH machine or WSL 2. It is
free and 100% local, with no signup. Installation instructions are on
[kaimon.co](https://kaimon.co). Without the daemon, the skill says so and points there.

## What the skill runs

Two read-only commands, `command -v kaimon` and `kaimon aim report`, and `jq` to filter the JSON
report. It writes nothing, stores nothing and sends nothing anywhere itself. Your agent passes what
it reads to its model provider, like any other file it reads.

## License

[Apache License 2.0](LICENSE).
