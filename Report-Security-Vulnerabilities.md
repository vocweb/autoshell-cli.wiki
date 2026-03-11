We take security seriously. If you discover a security vulnerability in AutoShell, please follow responsible disclosure practices.

## Reporting Process

**Do NOT open a public GitHub issue for security vulnerabilities.**

Instead, email us directly at **[chutien@gmail.com](mailto:chutien@gmail.com)** with the following details:

1. **Description** — what is the vulnerability?
2. **Impact** — what can an attacker do with this?
3. **Steps to reproduce** — how can we verify it?
4. **Affected versions** — which versions are impacted?
5. **Suggested fix** (optional) — if you have a fix in mind

## Response Timeline

| Step | Timeline |
|------|----------|
| Acknowledgment | Within 48 hours |
| Initial assessment | Within 1 week |
| Fix development | Depends on severity |
| Public disclosure | After fix is released |

## Security Best Practices

When using AutoShell, follow these practices to keep your setup secure:

- **Never commit secrets** (API keys, tokens, passwords) in config files — use environment variable references (`${VAR}`) instead
- **Use `.env` files** for sensitive values and add them to `.gitignore`
- **Review auto-responder patterns** — ensure they don't inadvertently expose sensitive information
- **Restrict file permissions** — AutoShell stores data in `~/.autoshell/` with restrictive permissions by default
- **Audit shared templates** — review templates from the Command Hub before installing, especially those with custom scripts

## How AutoShell Handles Security

- Generated expect scripts use `umask 077` for temporary files
- Metadata and scripts in `~/.autoshell/` use restrictive file permissions
- macOS quarantine attributes are automatically removed from generated scripts to prevent Gatekeeper popups
- Environment variable references (`${VAR}`) are resolved at runtime, never stored in plaintext
- Hub authentication tokens are stored locally and never shared

## Scope

The following are in scope for security reports:

- Command injection via config files
- Privilege escalation through generated scripts
- Credential exposure in logs or metadata
- Unauthorized access to Hub resources
- Supply chain risks in template installation

## Recognition

We appreciate security researchers who help make AutoShell safer. With your permission, we'll acknowledge your contribution in the release notes.