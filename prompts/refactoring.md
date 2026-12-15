# Refactoring

## Capture existing behaviour

```text
Before refactoring [component], identify callers, public contracts, side effects and ordering assumptions. Which behaviour lacks test coverage? Propose a characterization test. No edits.
```

## Simplify one thing

```text
Refactor [target] to remove [specific duplication or complexity]. Preserve the public contract and error behaviour. Run the same focused tests before and after. If behaviour must change, stop and explain why.
```
