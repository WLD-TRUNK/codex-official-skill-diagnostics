[2026-06-04 01:21 JST]

# Windows Computer Use Native Pipe Unavailable

## Summary

Codex Desktop on Windows reports the Computer Use plugin as installed and enabled, but the official Computer Use bootstrap fails because the current turn runtime does not expose a native pipe path.

The observed error is:

```text
Computer Use native pipe path is unavailable
```

This case tracks a sanitized reproduction packet for the failure mode. It does not include raw logs, screenshots, private paths, or session transcripts.

## Observed Environment

| Item | Value |
| --- | --- |
| OS | Windows |
| Codex Desktop | 26.601.2237.0 |
| Codex CLI | 0.137.0 |
| Computer Use plugin | `computer-use@openai-bundled`, installed and enabled |
| Environment flag | `CODEX_ELECTRON_ENABLE_WINDOWS_COMPUTER_USE=1` at Process and User scope |
| `codex doctor --summary` | `17 ok`, `0 warn`, `0 fail` |

## Minimal Symptom

The official Computer Use bootstrap reaches the plugin client, but `sky.list_apps()` cannot run because the runtime has no native pipe metadata.

Redacted metadata shape:

```json
{
  "hasComputerUse": false,
  "computerUseKeys": [],
  "requestMetaKeys": [
    "progressToken",
    "threadId",
    "x-codex-turn-metadata"
  ],
  "requestMetaHasComputerUse": false
}
```

Failure result:

```json
{
  "ok": false,
  "name": "Error",
  "message": "Computer Use native pipe path is unavailable",
  "stackFirstLine": "Error: Computer Use native pipe path is unavailable"
}
```

## Public References

- [openai/codex#25391](https://github.com/openai/codex/issues/25391)
- [openai/codex#25571](https://github.com/openai/codex/issues/25571)
- [openai/codex#25220](https://github.com/openai/codex/issues/25220)
- [openai/codex#25301](https://github.com/openai/codex/issues/25301)
- [openai/codex#25809](https://github.com/openai/codex/issues/25809)

## Current Interpretation

The local configuration and plugin state appear healthy enough to reach the Computer Use bootstrap. The failure is later: the turn runtime does not receive the Computer Use native pipe metadata needed by the bundled client.

This looks closer to a feature/runtime injection problem than a missing plugin problem.

## Files

- [issue-packet.md](issue-packet.md): public issue/comment draft.
- [redaction-checklist.md](redaction-checklist.md): release checklist before posting.
