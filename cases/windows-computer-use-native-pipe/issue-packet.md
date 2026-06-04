[2026-06-04 01:21 JST]

# Issue Packet: Windows Computer Use Native Pipe Unavailable

This is a draft for a public GitHub issue comment or repository case page. Review and redact again before posting.

## Environment

- OS: Windows
- Codex Desktop: `26.601.2237.0`
- Codex CLI: `0.137.0`
- Computer Use plugin: `computer-use@openai-bundled`, installed and enabled
- `CODEX_ELECTRON_ENABLE_WINDOWS_COMPUTER_USE`: `Process=1`, `User=1`
- `codex doctor --summary`: `17 ok`, `0 warn`, `0 fail`
- GitHub region/account details: not included
- Local paths and usernames: redacted

## Symptom

Computer Use is available as a bundled plugin and the official Computer Use skill bootstrap can import the plugin client, but the lightweight `sky.list_apps()` check fails with:

```text
Computer Use native pipe path is unavailable
```

## Minimal Reproduction

1. Start a fresh Codex Desktop thread on Windows.
2. Confirm the Computer Use plugin is installed and enabled.
3. Confirm `CODEX_ELECTRON_ENABLE_WINDOWS_COMPUTER_USE=1` is present at Process and User scope.
4. Use the official bundled Computer Use skill bootstrap.
5. Run the first lightweight check: `sky.list_apps()`.
6. Observe the native pipe path error.

## Safe Diagnostics

Redacted runtime metadata shape:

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

## Tried

- Reauthenticated and verified local GitHub CLI separately; unrelated to this failure.
- Verified Codex CLI: `0.137.0`.
- Verified `codex doctor --summary`: no warnings or failures.
- Verified Computer Use env flag at Process and User scope.
- Verified bundled Computer Use plugin is installed and enabled.
- Removed stale manual `mcp_servers.node_repl` configuration that did not provide privileged Computer Use metadata.
- Retried after a JavaScript runtime reset.
- Retried in a fresh delegated test thread.

## What Seems Important

The failure is not simply "plugin missing." The plugin can be reached, but the turn runtime lacks the native pipe metadata required by the bundled client.

This resembles existing public reports where request metadata lacks native pipe/helper path fields.

## Related Public Issues

- https://github.com/openai/codex/issues/25391
- https://github.com/openai/codex/issues/25571
- https://github.com/openai/codex/issues/25220
- https://github.com/openai/codex/issues/25301
- https://github.com/openai/codex/issues/25809

## Privacy Note

This packet intentionally excludes raw logs, local absolute paths, usernames, screenshots, session transcripts, account details, and private workspace context.
