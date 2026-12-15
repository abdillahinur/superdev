# Using superdev with Claude Code

Extract or clone the full repository. Keep the hidden `.claude-plugin` directory. Start Claude Code from your target project using the absolute path to the extracted folder.

```bash
claude --plugin-dir "$HOME/Downloads/superdev"
```

The plugin loads for this session. It includes no hooks, external servers or preapproved tool permissions. The skills guide Claude's actions. Keep normal permissions enabled and review commands and diffs.

## Debug a local API

Change the example to match your project. Run one command at a time.

```text
/superdev:trace GET /orders from query parsing through pagination
```

```text
/superdev:repro GET /orders returns an empty second page with 101 orders and a page size of 100
```

Run the generated request only after checking its host and payload. Confirm the expected behaviour before requesting edits.

```text
/superdev:fix With 101 orders and page size 100, page 2 should return the final order exactly once
```

## Plan and implement a change

```text
/superdev:design Add an optional status filter to the orders list without breaking existing clients
```

```text
/superdev:build Filter orders by status before pagination. Omitted status preserves existing behaviour. Unknown values return HTTP 400.
```

## Check changes

```text
/superdev:review Check pagination boundaries and backwards compatibility
```

## If commands are missing

Check `claude --help` for `--plugin-dir` and confirm the folder contains `skills/` and `.claude-plugin/plugin.json`. If available, run `claude plugin validate "$HOME/Downloads/superdev"`. If plugins are unavailable, use the [standalone prompts](../README.md#pick-a-task).

[CLI reference](https://code.claude.com/docs/en/cli-reference) · [Skill format](https://code.claude.com/docs/en/skills)

## Claude Code shortcuts

Start `claude` at the project root. Type `/` to see available commands.

| Control | Use |
|---|---|
| /plan | Investigate before edits |
| Shift+Tab | Cycle back to Manual for implementation |
| @path | Point to a particular file |
| Esc | Interrupt a mistaken approach |
| /diff | Inspect changes |
| Ctrl+B | Background a running command |
| /tasks | Check background work |
| /context | Check available context |

## Optional parallel discovery for a large repo

```text
Use two Explore subagents if available. One should trace [operation] from input to output. The other should find startup commands and test fixtures. Return a combined eight-line summary with file references. Read only.
```

## Narrow the scope

```text
Focus only on the function I referenced and its direct callers. Explain the behaviour in five lines with code evidence. No edits.
```

[Commands](https://code.claude.com/docs/en/commands) · [Shortcuts](https://code.claude.com/docs/en/interactive-mode)
