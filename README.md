[2026-06-04 01:21 JST]

# Codex Official Skill Diagnostics

Reproducible diagnostics for Codex official skill and bundled plugin failures.

## Why This Exists

Codex features can be documented, installed, and still fail at runtime in ways that are hard to report clearly. This repo turns those failures into small public evidence packets: exact symptoms, redacted diagnostics, related upstream issues, and clear boundaries around what is proven.

It is for maintainers and users who need a concise reproduction trail without private logs or workspace context.

## Start Here

| Case | Status | Summary |
| --- | --- | --- |
| [Windows Computer Use native pipe unavailable](cases/windows-computer-use-native-pipe/README.md) | Open | Computer Use is installed and enabled, but the official bootstrap fails because the turn runtime does not expose a native pipe path. |

## What This Repo Provides

- Reproducible symptom summaries.
- Redacted diagnostic packets.
- Links to related upstream issues.
- Clear boundaries around what is observed, inferred, and still unproven.

## Non-Goals

- This is not a live operations log.
- This is not a private workspace mirror.
- This is not a place for raw Codex session transcripts or app logs.
- This is not a support channel for unrelated Codex behavior.
