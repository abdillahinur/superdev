# Debugging

## Reproduce

```text
Expected: [behaviour]. Observed: [symptom].
Find the smallest local reproduction using synthetic data and one nearby case that works. Give exact steps, expected output and observed output. Mark anything you could not run. No source changes.
```

## Isolate

```text
Trace [unexpected value] back from [observed output] to its source. Cite the first point where actual and expected behaviour diverge. Give one check that could disprove the leading explanation. No edits.
```

## Add a regression test

```text
Add only a focused regression test for [defect]. Run it against the unchanged implementation. Show the failing assertion and explain whether it captures the reported symptom. Stop before fixing the code.
```

## Fix and verify

```text
Fix [confirmed cause] with a focused change. Preserve unrelated behaviour and existing assertions. Run the regression test and affected suite, then replay the original and control cases. Report any remaining uncertainty.
```
