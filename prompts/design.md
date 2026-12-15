# System design

## Locate ownership

```text
Map [requirement] onto the current architecture. Identify the owner of the behaviour and any contract or state changes. Ask only questions whose answers would change the design. No edits.
```

## Compare alternatives

```text
Proposal: [design]. Constraints: [known facts].
Compare this with one simpler option on compatibility, latency, reliability and operating cost. Which constraint drives your recommendation? What would change it? No edits.
```

## Walk through a failure

```text
For [design], trace success, a timeout after a write, and a duplicate request. Describe what the caller observes, what persists and whether retrying is safe. Identify the smallest safeguard needed. No edits.
```

## Record a decision

```text
Draft a short decision record for [decision]. Include context, alternatives considered, consequences and a measurable reason to revisit it. Label assumptions and return Markdown only.
```
