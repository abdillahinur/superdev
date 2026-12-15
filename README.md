# superdev

Copyable Markdown prompts for everyday software development. Use them to trace unfamiliar code, reproduce a bug, compare designs, or review a change before opening a pull request.

## Claude Code plugin

Keep this folder separate from the project you are working on. From that project's root, start a session with the plugin path. Adjust the path if you extracted it elsewhere.

```bash
claude --plugin-dir "$HOME/Downloads/superdev"
```

Type `/superdev:` to see the commands. Each skill runs when you explicitly invoke it.

| Command | Purpose | Access requested |
| --- | --- | --- |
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
