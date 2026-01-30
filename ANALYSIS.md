# Plugin Efficacy Analysis: jj-workflow v0.1.0

**Date:** 2026-01-30
**Plugin:** jj-workflow
**Version:** 0.1.0
**Repository:** alexlwn123/jj-claude-code-plugin

---

## Executive Summary

The jj-workflow plugin is a Claude Code plugin that teaches Claude to use Jujutsu (jj) version control commands instead of Git when working in jj-enabled repositories. The plugin is minimal in scope (4 files, ~300 lines) and was developed in a single session. This analysis evaluates the plugin's design, coverage, and potential gaps.

---

## What the Plugin Does Well

### 1. Clear Problem Statement
The plugin addresses a real friction point: Claude defaults to Git commands, but jj users need jj-native workflows. Without this plugin, users would need to repeatedly correct Claude or manually translate Git commands.

### 2. Correct Workflow Guidance
The plugin correctly teaches the idiomatic `jj describe` + `jj new` pattern over `jj commit`. This is the workflow preferred by the jj community and avoids a common pitfall for Git users transitioning to jj.

### 3. Sensible Detection Mechanism
Using `.jj` directory presence is the correct heuristic for detecting jj repositories. This is reliable and avoids false positives.

### 4. Good Command Coverage
The SKILL.md covers the most common operations:
- Status, diff, log (daily use)
- Describe + new (commit workflow)
- Push with bookmark creation (PR workflow)
- Fetch and rebase (sync workflow)
- Abandon and undo (error recovery)

### 5. Config Import Feature
The `/jj:config` command is a thoughtful addition. By persisting user aliases to CLAUDE.md, it enables Claude to understand shorthand commands across sessions without re-reading the config each time.

---

## Gaps and Limitations

### 1. No Runtime Telemetry or Usage Metrics
**Impact: High**

The plugin has no mechanism to measure whether it is actually being used or whether Claude follows its instructions. There is no way to determine:
- How often the skill triggers
- Whether Claude actually uses jj commands after reading the skill
- Whether users override or correct Claude's jj commands
- Whether the `/jj:config` command is used

Without telemetry, efficacy is unmeasurable beyond code review.

### 2. No Tests
**Impact: Medium**

There are no tests verifying that:
- The skill triggers in jj repositories
- The skill does NOT trigger in plain Git repositories
- The `/jj:config` command correctly parses TOML
- The CLAUDE.md output format is correct

This is understandable for a v0.1.0 but limits confidence in correctness.

### 3. Limited Scope of Operations
**Impact: Medium**

Several common jj operations are not covered:
- **`jj squash`** - Combining changes (very common workflow)
- **`jj split`** - Splitting a change into multiple
- **`jj edit`** - Checking out an existing change to modify it
- **`jj move`** - Moving changes between commits
- **`jj backout`** - Reverting a change
- **`jj duplicate`** - Copying a change
- **`jj resolve`** - Conflict resolution workflow
- **`jj branch` / `jj bookmark`** - Manual bookmark management
- **`jj git import` / `jj git export`** - Git interop commands

The plugin defers complex operations to Context7 docs, which is reasonable but means Claude may not handle intermediate-difficulty operations well.

### 4. No Hooks Integration
**Impact: Medium**

The plugin relies entirely on the SKILL.md being loaded into context. It does not use Claude Code hooks to:
- Automatically detect `.jj` directory at session start
- Intercept Git commands and suggest jj alternatives
- Validate that jj commands are being used in jj repos

Hook-based enforcement would be more reliable than prompt-based guidance.

### 5. Config Command Limitations
**Impact: Low-Medium**

The `/jj:config` command:
- Only reads `[aliases]` and `[revset-aliases]` sections, ignoring potentially useful config like `[ui]` settings (e.g., default diff editor, pager, color settings)
- Does not handle nested TOML tables or conditional configs
- Does not support environment-specific configs (`JJ_CONFIG` env var)
- Relies on Claude parsing TOML, which may produce inconsistent results without a proper parser

### 6. No Multi-Remote or Complex Topology Support
**Impact: Low**

The plugin assumes a simple single-remote workflow (`jj git push -c @ --allow-new`). It does not address:
- Multiple remotes
- Colocated repos (jj + git simultaneously)
- Working with multiple bookmarks
- Stacked PRs / change chains

### 7. Stale Documentation Risk
**Impact: Low**

jj is under active development (pre-1.0). Commands and flags may change. The plugin has no mechanism to detect or update stale command references. The Context7 fallback partially mitigates this.

---

## Structural Assessment

| Aspect | Rating | Notes |
|--------|--------|-------|
| **Problem fit** | Strong | Addresses a real need for jj users |
| **Correctness** | Good | Core workflow is idiomatic and accurate |
| **Completeness** | Partial | Covers basics well, gaps in intermediate operations |
| **Reliability** | Unknown | No tests or telemetry to verify |
| **Maintainability** | Good | Simple structure, easy to extend |
| **User experience** | Good | `/jj:config` command is a nice touch |

---

## Recommendations

### Short-term (High Value, Low Effort)
1. **Add `jj squash` and `jj edit` to SKILL.md** - These are among the most common jj operations after describe/new
2. **Add colocated repo guidance** - Many jj users run jj on top of existing Git repos; the plugin should address this
3. **Expand the command reference table** - Add squash, split, edit, duplicate, and bookmark operations

### Medium-term (High Value, Medium Effort)
4. **Add hooks** - Use pre-command hooks to detect `.jj` and inject context, rather than relying solely on skill triggers
5. **Add tests** - Even simple smoke tests verifying TOML parsing and output format would increase confidence
6. **Handle colocated repos** - Detect `.jj` + `.git` coexistence and provide appropriate guidance

### Long-term (Strategic)
7. **Telemetry or feedback mechanism** - Track whether the plugin's guidance is followed or overridden
8. **Version tracking for jj** - Detect the installed jj version and adjust guidance accordingly
9. **Stacked PR workflow** - Support for change chains and dependent PRs

---

## Conclusion

The jj-workflow plugin is a well-structured, focused v0.1.0 that correctly addresses the core use case: making Claude use jj instead of Git in jj repositories. Its main strength is getting the idiomatic workflow right (`describe` + `new` over `commit`). Its main weakness is the lack of measurability - without telemetry or tests, actual efficacy is indeterminate. The plugin covers roughly 60-70% of common jj operations and defers the rest to external documentation. For a first version, this is a reasonable foundation to build on.
