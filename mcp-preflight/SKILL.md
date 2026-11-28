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

### Apply the research to the change

- For a new integration, verify imports, initialization, configuration, failure handling, and runtime support. Check which examples apply to the installed version and whether they assume a different framework or environment.
- For a refactor, find existing callers and the behaviors they rely on. Use retrieved guidance to choose the smallest change that preserves those behaviors and meets the brief.
- For a complex feature, identify which decisions depend on outside evidence. Save the official source links you actually used and turn key requirements into checks you can run.
- If the docs and the installed API disagree, compare the package version, installed types, release notes, and existing usage. Resolve the difference before making an unfamiliar call.

## 3. Verify the running app

For a web app, run or reuse the relevant local environment. Use the Chrome DevTools MCP to exercise changed flows and inspect rendered layout, console errors, and network behavior. Check the relevant desktop and mobile states. If DevTools MCP is unavailable, use an available browser tool or existing browser tests.

For a static rendered DOM snapshot, substitute the actual local URL.

```bash
chromium --headless --disable-gpu --virtual-time-budget=5000 --dump-dom http://localhost:5173
```

Use the snapshot to inspect markup. Use live browser interaction to verify layout and behavior. For non-web work, run the normal entry point and check its observable output. Report the runtime checks you ran and any blocked checks.

### Trace the result

1. Start at the real user action or command. Verify the request or work it triggers, including the relevant input and response or output.
2. Confirm that the final UI, persisted state, or command output reflects the intended result. A clean console or a successful build proves only that part of the flow.
3. Exercise a relevant failure or edge state. For a web feature, check the user-visible feedback and whether the user can retry or recover.
4. In the handoff, name the sources that changed implementation decisions, what you observed at runtime, and any material check you could not complete.
