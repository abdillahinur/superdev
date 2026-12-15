# superdev

Markdown prompts and a Claude Code plugin for tracing code, debugging, comparing designs and reviewing changes. You can also [use the prompts directly](#pick-a-task).

## Claude Code quick start

### Temporary setup for macOS and Linux

Open a terminal **in the project you want Claude to work on**. With Git and Claude Code installed, paste this whole block.

```bash
SUPERDEV_DIR="$(mktemp -d /tmp/superdev.XXXXXXXX)" &&
  git clone --depth 1 https://github.com/abdillahinur/superdev.git "$SUPERDEV_DIR" &&
  claude --plugin-dir "$SUPERDEV_DIR"
```

This clones Superdev into a unique folder under `/tmp` and starts Claude in your current project. The plugin loads for this session only. The setup leaves your project files and global plugin settings unchanged.

In Claude Code, type `/superdev:` to see the seven commands. Start with a read-only overview of the current project.

```text
/superdev:overview
```

The overview maps components, follows one example flow, lists startup and test commands, and recommends three files to read first. It leaves the commands unexecuted. Add a focus with `/superdev:overview API services`, then use `/superdev:trace` to follow a specific operation.

### Reuse the same clone

After exiting Claude, run this from any project in the same terminal while the temporary folder still exists.

```bash
claude --plugin-dir "$SUPERDEV_DIR"
```

If you already have a local copy, replace `"$SUPERDEV_DIR"` with its absolute path. Point to the folder containing `.claude-plugin/` and `skills/`.

### Cleanup

Exiting Claude unloads the plugin. The temporary clone may remain on disk. Run `echo "$SUPERDEV_DIR"` in the same terminal to locate it, then remove that folder when you're done. If the folder is gone, repeat the temporary setup.

If the commands are missing, check `claude --help` for `--plugin-dir` and confirm the path points to the Superdev root. See the [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference).

## Plugin commands

Each skill runs when you explicitly invoke it.

| Command | Purpose | Access requested |
| --- | --- | --- |
| [`/superdev:overview`](skills/overview/SKILL.md) | Map an unfamiliar codebase and find where to start. | Inspect files |
| [`/superdev:trace`](skills/trace/SKILL.md) | Trace a behaviour from its entry point to the result. | Inspect files |
| [`/superdev:repro`](skills/repro/SKILL.md) | Prepare a minimal local reproduction and a control case. | Inspect files |
| [`/superdev:design`](skills/design/SKILL.md) | Compare a proposed design with one viable alternative. | Inspect files |
| [`/superdev:fix`](skills/fix/SKILL.md) | Reproduce a defect in a regression test before fixing it. | Edits and local tests |
| [`/superdev:build`](skills/build/SKILL.md) | Implement one behaviour and verify it against acceptance criteria. | Edits and local tests |
| [`/superdev:review`](skills/review/SKILL.md) | Review local changes for regressions and missing evidence. | Inspect files and Git |

Try a command using a behaviour that exists in your project.

```text
/superdev:trace CSV export from the download button to the last row written
```

[Command examples and troubleshooting](guides/claude-code.md) · [Plugin manifest](.claude-plugin/plugin.json)

## Pick a task

| I want to… | Open |
| --- | --- |
| Find where a behaviour lives | [Codebase discovery](prompts/discovery.md) |
| Reproduce a bug and prove the fix | [Debugging](prompts/debugging.md) |
| Compare designs and failure modes | [System design](prompts/design.md) |
| Turn a requirement into a tested change | [Feature development](prompts/feature.md) |
| Simplify code without changing behaviour | [Refactoring](prompts/refactoring.md) |
| Check a diff and write a PR description | [Code review](prompts/review.md) |
| Get unstuck or hand work off | [Troubleshooting](prompts/troubleshooting.md) |

## Try one

Copy a block into a coding assistant with access to your project. Replace any `[placeholders]` with concrete details. Each block has its own copy button on GitHub.

```text
The CSV export drops the last row when the result has exactly 100 items.
Trace the export path from the query to the file writer. Find the first
place the row count changes. Compare 99, 100 and 101 items using synthetic
data. Cite the relevant code and propose a regression test. No edits.
```

Start with what you observed. Check the evidence before asking for a change. For prompts that run commands, confirm the target is a local development environment and keep credentials and private data out of examples.

## Optional references

The standalone Markdown prompts work without the plugin.

- [Claude Code](guides/claude-code.md) for planning, file references and diff review
- [Go](guides/go.md) for focused tests and HTTP checks
- [Podman](guides/podman.md) for local containers and logs
- [Postman](guides/postman.md) for replaying HTTP requests

## Contributing

Add a small, self-contained prompt with a clear task and an observable result. Put tool-specific instructions in `guides/` and link new pages above.
