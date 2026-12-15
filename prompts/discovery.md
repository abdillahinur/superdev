# Codebase discovery

## Trace a behaviour

```text
Trace [user action or command] from its entry point to the observable result.
Identify the code that owns the decision, any state changes and the closest existing test. Cite files and functions. Flag uncertain links. No edits.
```

## Find the local workflow

```text
Read the project docs, build configuration and CI scripts. List the working directories and commands for starting [component] and running its tests. Explain any required local dependencies or rebuild steps. Do not run commands or edit files.
```

## Establish a baseline

```text
Run the documented local tests for [component] before editing. Record commands, failures, skipped checks and missing prerequisites. Do not change configuration, reset data or print secrets.
```
