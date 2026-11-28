---
name: safe-dead-code-cleanup
description: Remove confirmed unused files, exports, imports, dependencies, and package scripts. Use for dead-code cleanup or dependency pruning that needs Knip, runtime-reference checks, and a passing full E2E baseline and final suite.
---

# Safe dead-code cleanup

## 1. Establish the baseline

Identify the repo's package manager, workspaces, CI commands, and configured full end-to-end test suite. Run the full E2E suite before changing tracked files. If it fails, or if you cannot run it, stop before deletion and report the exact command and blocker. Keep a passing baseline to compare with the final run.

## 2. Find candidates

Use the repo's configured Knip command. If none exists, run `npx knip` from the appropriate JavaScript or TypeScript workspace, using the repository's package-manager equivalent where applicable. Include active workspace entry points, aliases, framework plugins, and test tooling in the scan. Investigate incomplete configuration before trusting the results.

Use the scan to find candidate files, exports, exported types, and dependencies. Check unused local imports with the repo's linter or type checker, and trace `package.json` script callers directly. Treat every result as a candidate that needs evidence. [Knip issue types](https://knip.dev/reference/issue-types).

### Review the scan's coverage

- Check that Knip sees each relevant workspace and its entry points. Look for unresolved imports and missing framework or test configuration before interpreting a block of unused files.
- Examine clusters together. If many files are flagged under one route, worker, or plugin, first trace how that root is discovered. One missing entry point can make its whole subtree look dead.
- Keep the scan configuration aligned with the real project. Add an entry or plugin setting when the build uses it. Avoid exclusions whose only purpose is to silence findings.

## 3. Confirm each removal

Search for the file, symbol, script, or package name and trace how the runtime and build resolve it. Check all affected workspaces, build and deployment configuration, CI jobs, hooks, documentation that serves as an operational entry point, tests and fixtures, and public package exports. Check for side effects before removing an import. Keep items whose usage is unresolved.

Protect these paths explicitly:

- Dynamic `import()`, `React.lazy()`, route-based code splitting, and `import.meta.glob()` or equivalent bundler patterns.
- Framework-discovered routes, middleware, entry points, config, generated code inputs, and plugins.
- Reflection, string-keyed registries, runtime-generated references, and conventions based on a name or path.
- Public assets referenced through strings, CSS, templates, configuration, or generated pages. Search for paths such as `/image.png` as well as direct imports.
- Package binaries invoked from scripts, peer dependencies used by integrations, and exported APIs with external consumers.

Remove only confirmed items. Use the repo's package manager to uninstall dependencies from the workspace that owns them and update the lockfile. Keep diffs scoped to cleanup and preserve existing user changes. Avoid bulk autofix when a finding still needs a runtime check.

### Decide from the evidence

| Finding | Evidence to check before removing it |
| --- | --- |
| Folder has zero static imports | Trace the router, bundler glob, or deployment entry. An active convention can make the folder reachable. |
| Export has zero workspace callers | Check re-exports and package export maps. A public API can have consumers outside the checkout. |
| Dependency has no source import | Check CLI binaries, config-driven plugins, peer usage, build steps, and workflows in each workspace. |
| Script has no caller in package scripts | Check CI, hooks, Dockerfiles, and operational docs. A script can be an entry point for a human or an external job. |
| Image has no module import | Search the public filename and paths in CSS, markup, content, and templates. |

Work in small related batches. Keep enough evidence to explain why each batch was safe and to isolate any regression in verification.

## 4. Verify in order

Run the repository's real commands in this order:

1. **Formatter.** Use the repo's formatter and keep unrelated formatting out of the diff.
2. **Linter.** Run the configured lint command.
3. **Type checker.** Use the configured type-check command, such as `tsc --noEmit` when appropriate.
4. **Full E2E suite.** Run the same full suite used for the baseline.

If a check fails because of the cleanup, fix the change or restore the affected item and rerun the sequence. If a required check is blocked, report what is missing and leave verification incomplete.

Summarize what was removed by category, including files, exports and imports, dependencies, and scripts. Include the verification results and any significant candidates held back because their usage could not be disproved.
