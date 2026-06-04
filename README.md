[2026-06-04 01:21 JST]

# Codex Official Skill Diagnostics

Public, reproducible diagnostics for official Codex skills and bundled plugins.

## Scope

This repository collects concise diagnostic cases when:

- official documentation describes the supported feature,
- public GitHub issues show related field reports,
- local reproduction can be summarized without exposing private data,
- the output helps maintainers or other users understand the failure mode.

## Cases

| Case | Status | Summary |
| --- | --- | --- |
| [Windows Computer Use native pipe unavailable](cases/windows-computer-use-native-pipe/README.md) | Open | Computer Use is installed and enabled, but the official bootstrap fails because the turn runtime does not expose a native pipe path. |

## Non-Goals

- This is not a live operations log.
- This is not a private workspace mirror.
- This is not a place for raw Codex session transcripts or app logs.
- This is not a support channel for unrelated Codex behavior.
