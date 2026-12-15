# Go testing and verification

## Locate the module

```bash
go env GOMOD GOWORK
```

Run from the affected module. Replace the package path and test name below.

```bash
go test -count=1 -v -run '^TestName$' ./path/to/package
```

## Check the module

```bash
go test ./...
go vet ./...
go build ./...
```

For shared state or goroutines, target the affected package first.

```bash
go test -race ./path/to/package
```

## Review checklist

- HTTP client errors and non-2xx statuses need separate checks.
- Close response bodies after a successful client call.
- Propagate the incoming context and call cancel for derived timeouts.
- Check whether missing JSON fields can silently become false or zero.
- Return after writing an HTTP error.
- Use httptest for deterministic downstream failures.

```text
Review the changed Go path for the highest-impact failure case. Show a focused test using existing conventions and explain why it would catch the regression. No file changes.
```
