Thank you for taking the time to report an issue! Following these guidelines helps us resolve problems faster.

## Before Opening an Issue

1. **Search existing issues** — your problem may already be reported or resolved
2. **Try the latest version** — run `npm update -g autoshell` to ensure you're up to date
3. **Check the FAQ** — common problems and solutions are documented in the [FAQ wiki page](https://github.com/vocweb/autoshell-cli/wiki/FAQ)

## Bug Reports

When filing a bug report, please include:

- **OS and version** (e.g., macOS 15.2, Ubuntu 24.04, Windows 11)
- **Node.js version** (`node --version`)
- **AutoShell version** (`autoshell --version`)
- **Steps to reproduce** — minimal steps to trigger the bug
- **Expected behavior** — what you expected to happen
- **Actual behavior** — what actually happened
- **Config file** (with secrets redacted) — replace real values with `${PLACEHOLDER}`
- **Log output** — run `autoshell logs <task-name> -n 100` and include the relevant portion

### Bug Report Template

```
**Environment:**
- OS:
- Node.js:
- AutoShell:

**Steps to reproduce:**
1.
2.
3.

**Expected:**

**Actual:**

**Config (redacted):**
```yaml
# paste here
```

**Logs:**
```
# paste here
```
```

## Feature Requests

We welcome feature ideas! When proposing a new feature:

- **Describe the problem** — what pain point does this solve?
- **Describe the solution** — how do you envision it working?
- **Alternatives considered** — what else did you try or consider?
- **Use case** — who benefits and how?

## Questions & Ideas

Not sure if it's a bug or a feature? Have an idea you want to discuss first?

Join [GitHub Discussions](https://github.com/vocweb/autoshell-cli/discussions) — we'll help you find the right issue or refine your proposal.

## Labels

We use labels to categorize issues:

| Label | Description |
|-------|-------------|
| `bug` | Something isn't working |
| `feature` | New feature request |
| `documentation` | Documentation improvement |
| `good first issue` | Good for newcomers |
| `help wanted` | Extra attention needed |
| `platform:macos` | macOS-specific |
| `platform:linux` | Linux-specific |
| `platform:windows` | Windows-specific |
