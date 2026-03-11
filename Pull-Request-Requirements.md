Follow these guidelines when submitting a pull request to AutoShell.

## Before You Start

1. **Check existing PRs** — someone may already be working on the same thing
2. **Open an issue first** for significant changes — discuss the approach before writing code
3. **Read the [Contribution Guidelines](https://github.com/vocweb/autoshell-cli/wiki/Contribution-Guidelines)** — understand the process

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `master` | Stable releases only |
| `develop` | Integration branch — **submit PRs here** |
| `feature/*` | Feature branches (branched from `develop`) |
| `fix/*` | Bug fix branches (branched from `develop`) |

**All PRs must target the `develop` branch**, not `master`.

## PR Checklist

Before submitting, ensure:

- [ ] Code builds without errors
- [ ] All existing tests pass (`npm test`)
- [ ] New tests added for new functionality
- [ ] No secrets or credentials committed
- [ ] Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/)
- [ ] Documentation updated if behavior changed

## Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add new feature
fix: resolve bug in parser
docs: update README
refactor: simplify script generator
test: add scheduler tests
chore: update dependencies
```

## Code Style

- **ESM modules** — use `import`/`export`, not `require`
- **Node.js >= 22** features allowed
- **File size** — keep files under 200 lines
- **File naming** — use kebab-case (e.g., `rate-limit-handler.js`)
- **Comments** — English comments for all public functions

## Running Tests

```bash
npm test                  # Run all tests
npm run test:verbose      # Verbose output with spec reporter
```

All tests must pass before your PR can be merged. Do not skip or disable failing tests.

## PR Template

```markdown
## Summary

Brief description of what this PR does.

## Changes

- Change 1
- Change 2

## Testing

How did you test these changes?

## Related Issues

Closes #123
```

## Review Process

1. Submit your PR to `develop`
2. Maintainer reviews within 1 week
3. Address feedback if requested
4. Once approved, maintainer merges

## Tips for a Smooth Review

- **Keep PRs small** — one feature or fix per PR
- **Write clear descriptions** — explain the "why", not just the "what"
- **Add tests** — PRs with tests get reviewed faster
- **Be responsive** — address review feedback promptly
