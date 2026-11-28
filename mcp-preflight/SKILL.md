---
name: mcp-preflight
description: Prepare complex features, architecture refactors, and unfamiliar library integrations. Retrieve engineering guidance from auto-engineer, verify version-specific APIs with Exa, and inspect the running web app after implementation.
---

# MCP research and verification preflight

## 1. Fetch engineering guidance

Start with the custom `auto-engineer` MCP. Retrieve the Karpathy coding guidelines for simplicity and surgical diffs, Matt Pocock's TypeScript patterns, the Ponytail skill, the Pstack Poteto skills, and any additional skills relevant to the task. Apply the parts that fit the stack and change. Follow the active request and repository instructions when retrieved guidance conflicts.

If the connector or a named skill is unavailable, use equivalent local skills or repository guidance when available. Tell the user which requested sources were unavailable if that affects the result. Keep moving with the evidence you can verify.

## 2. Check the repo and live docs

Inspect the repository instructions, manifests, lockfile, runtime configuration, and nearby code to identify actual library versions and established integration patterns. Use Exa MCP to find official documentation, API signatures, and maintained examples for the versions the task uses. Open the sources that support your implementation decisions. Check version differences before borrowing an example from a newer release.

Use other connected MCP tools when they directly improve inspection or verification. If Exa is unavailable, use a web or docs connector for official sources, or check installed types and package source when external access is unavailable. Base unfamiliar API calls on evidence. Note any unresolved version ambiguity that matters to the work.

## 3. Verify the running app

For a web app, run or reuse the relevant local environment. Use the Chrome DevTools MCP to exercise changed flows and inspect rendered layout, console errors, and network behavior. Check the relevant desktop and mobile states. If DevTools MCP is unavailable, use an available browser tool or existing browser tests.

For a static rendered DOM snapshot, substitute the actual local URL.

```bash
chromium --headless --disable-gpu --virtual-time-budget=5000 --dump-dom http://localhost:5173
```

Use the snapshot to inspect markup. Use live browser interaction to verify layout and behavior. For non-web work, run the normal entry point and check its observable output. Report the runtime checks you ran and any blocked checks.
