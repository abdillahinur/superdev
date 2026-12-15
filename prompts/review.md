# Code review

## Review a diff

```text
Review [diff or branch range] against [intended behaviour]. Check affected callers and tests. Prioritize concrete regressions, broken contracts and data loss. For each issue give the file, trigger, impact and smallest useful test. If none are supported, say so. No edits.
```

## Verify changes

```text
Run relevant local checks for [change]. Report the exact commands, outcomes and skipped checks. Use baseline evidence to distinguish existing failures from new ones. Leave source files unchanged.
```

## Draft a pull request

```text
Draft a concise PR description from [diff] and available test results. Explain the problem, change, verification and remaining risk. Include rollout or rollback steps only where relevant. Do not publish or commit.
```
