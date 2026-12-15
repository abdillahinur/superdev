# Troubleshooting

## The fix had no effect

```text
Stop editing. For [symptom], check whether the running code includes the change and whether the test exercises the same path. Identify the next check that distinguishes a stale build from a faulty assumption.
```

## A claim lacks evidence

```text
Verify [claim] against the source and available output. Cite the exact branch or test supporting it. Separate observations from assumptions. What evidence would rule it out? No edits.
```

## The patch keeps growing

```text
Compare the diff with [acceptance criteria]. Identify changes that can be omitted and the smallest remaining step that would verify the core behaviour. Do not edit or revert anything.
```

## Hand off unfinished work

```text
Summarize the current work for another developer. Include the goal, current diff, last reproducible result, hypotheses ruled out and next diagnostic step. Keep it concise and omit sensitive data.
```
