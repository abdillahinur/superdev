# Feature development

## Define scope

```text
Feature: [requirement]. Acceptance criteria: [examples].
Inspect existing patterns and propose the smallest complete change. List affected files, contract changes, test cases and work that can wait. No edits.
```

## Implement one path

```text
Implement [agreed behaviour] following the nearest existing pattern. Add a focused test that exercises the public behaviour. Keep unrelated files untouched. Run the test and summarize the diff.
```

## Cover an edge case

```text
Add a test for [boundary or failure case]. Verify the caller sees [expected outcome] and check for unintended state changes. Fix only gaps exposed by this case. Run affected tests.
```

## Verify acceptance

```text
Map [acceptance criteria] to tests or reproducible local checks. Include required rebuilds and exact commands. Separate verified results from suggested checks. No edits.
```
