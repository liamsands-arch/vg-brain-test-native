# vg-brain-test-native — THROWAWAY native-transport test build

**Do not publish. Do not point the live marketplace at this.** This is a local,
disposable marketplace whose only change vs. the live `vg-brain` plugin is the
MCP transport in `.mcp.json`:

```diff
- "command": "npx", "args": ["-y", "mcp-remote", "https://vg-brain.com/mcp"]
+ "type": "http", "url": "https://vg-brain.com/mcp"
```

Plugin is renamed `vg-brain-native-test` so it can't collide with the live
`vg-brain` install. Hooks/output-style are copied verbatim from live.

## Install in Cowork (local marketplace)

```
/plugin marketplace add /Users/LiamVG/vg-brain-test-native
/plugin install vg-brain-native-test@vg-brain-test-native
```

(Uninstall after testing: `/plugin uninstall vg-brain-native-test`, then
`/plugin marketplace remove vg-brain-test-native`.)

## What to confirm

1. **OAuth pops with NO Node installed.** The connect should trigger the
   native browser sign-in (server already emits `WWW-Authenticate: Bearer …
   resource_metadata=…` on 401 + serves `/.well-known/oauth-protected-resource`).
   No `npx`, no `mcp-remote`, no `~/.mcp-auth/` dir created.
2. **Server connects + the 5 tools appear** (`route, search_brain,
   read_brain_file, append_to_brain, edit_note`).
3. **Where the token landed** — after auth, the native token goes into the
   macOS Keychain item `Claude Code-credentials` (account = your login user),
   NOT `~/.mcp-auth/`. Confirm no new `~/.mcp-auth/mcp-remote-*` dir was created.

## Known: capture hooks are INERT in this build

The bundled SessionStart/SessionEnd/PreCompact hooks still:
- read the endpoint from `.mcp.json` `args` (now absent → they `bail()` / exit 0), and
- read the token from `~/.mcp-auth/mcp-remote-*` (won't exist under native transport).

So **capture does nothing here** — that's expected. This build only proves the
*connect + OAuth + zero-Node* half. The hook-auth rework (read the token from the
Keychain / credentials store instead) is the separate piece called out in the
investigation report. The hooks also still invoke `node`, so true zero-Node
requires de-Node-ing the hooks too.
