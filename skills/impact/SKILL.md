---
name: impact
description: Plan declaration changes using Shore Guard baseline reports.
---
Use this before you edit a declaration. It asks Shore what to read first, based on an indexed baseline commit.


Run from the repository root. For example, use `shore-guard impact --json --path src/main.ts --symbol main --kind implementation`.
Use `--kind signature` for a signature change. Select by name, `--symbol-id <id>` or baseline `--lines a-b`. The baseline defaults to HEAD. Use `--base <sha>` for another commit.
Read `data.report` and `data.planning`. Exit 0 includes partial and unsupported reports. Exit 2 means unavailable or pending. Check inputs on exit 3 and service access on exit 1.
If `shore-guard` is off PATH, use `node "${CLAUDE_PLUGIN_ROOT}/bin/shore-guard"` with the same arguments.

## Rules

- Run `shore-guard impact --json` for each declaration you plan to change before editing.
- Query again when the target or change kind changes.
- Read every cited span in the top items at the reported revision before editing.
- Treat the report as advisory baseline evidence. Reason locally about uncommitted edits, new files and new symbols the report cannot see.
- Respect gaps and partial coverage. A missing relation never means “no dependency”.
- Never send your own reasoning to Shore as fact, including through report or feedback commands.
- Ask the user before running `--prepare`. It queues work that may be charged. Show the cost Sight returns.
- Validate afterwards with the existing `shore-guard:check` and `shore-guard:verify` workflows.
