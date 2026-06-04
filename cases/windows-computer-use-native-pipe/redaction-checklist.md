[2026-06-04 01:21 JST]

# Redaction Checklist

Run this checklist before posting the Windows Computer Use packet publicly.

## Must Remove

- Raw Codex app logs.
- Raw session transcripts.
- Screenshots.
- Local absolute paths.
- Local usernames, machine names, or account identifiers.
- Tokens, cookies, API keys, OAuth details, auth JSON, credential paths.
- Private repo names or private workspace structure.
- Hardware inventory that is not necessary for the bug.
- Conversation-only instructions or private operating rules.

## Allowed

- Public product names: Codex Desktop, Codex CLI, Computer Use.
- Public version numbers.
- Exact error strings.
- Redacted metadata key names.
- Minimal reproduction steps.
- Public GitHub issue URLs.
- Sanitized `codex doctor --summary` result counts.

## Pre-Public Checks

From the staging root, run scans equivalent to:

```powershell
rg -n --hidden -S "(ghp_[A-Za-z0-9]|github_pat_[A-Za-z0-9]|OPENAI_API_KEY\\s*=|BEGIN (RSA|OPENSSH|PRIVATE) KEY|sk-[A-Za-z0-9])" .
rg -n --hidden -S "(C:\\\\Users|raw log|session transcript|cookie|token|password|secret)" .
```

Manual review:

- Does the README make sense to an external maintainer?
- Does the packet stand alone without private context?
- Does any line imply the public repo tracks private operations in realtime?
- Is the issue packet short enough to be useful as a GitHub comment?

## Final Gate

Do not create a public repository, push commits, or comment on upstream GitHub issues without final user confirmation.
