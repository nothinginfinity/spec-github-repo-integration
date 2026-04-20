# Spec: GitHub Repo Integration for Studio-OS-Chat

## Overview

Every Studio OS conversation can be backed by a GitHub repository. The AI can read and write files in that repo using a stored Personal Access Token (PAT), turning each session into a versioned, auditable, forkable artifact.

## Goals

- Give the AI native read/write access to GitHub repos mid-conversation
- Make conversations persistent and reviewable outside the app
- Enable the AI to propose changes as branches + PRs, not just direct pushes
- Auto-load repo context at session start so the AI already knows the project

## Features

### 1. Conversation-to-Repo Auto-Sync
Every meaningful turn (spec output, decision, code snippet) is automatically committed to a branch named after the session ID. No manual push required. The repo becomes a living log of the workspace session.

**Key details:**
- Branch naming: `session/{sessionId}`
- Commit on every assistant turn that produces a file-worthy artifact
- Commit message auto-generated from turn summary
- Uses existing `github_push` tool internally

### 2. Repo-as-Context — Pull Before You Answer
When a session has a linked repo, pre-load key files into the system prompt at session start:
- `README.md`
- `ARCHITECTURE.md` (if present)
- All files under `specs/` or `SPEC.md`
- `DECISIONS.md`

The AI answers already knowing the project. No manual "here's my codebase" pasting required.

**Key details:**
- Triggered on session init if `linkedRepo` is set in session settings
- Files fetched via `github_read` tool
- Injected as a system context block, not as user messages
- Total context capped at ~8k tokens to avoid prompt bloat

### 3. Branch-per-Idea, PR-per-Decision
When the AI proposes a significant spec or architectural change, it pushes to `idea/session-{id}` and opens a draft PR with a human-readable summary. The user reviews and merges — or discards.

**Key details:**
- New tools needed: `github_create_branch`, `github_create_pr`
- PR body auto-generated from the conversation turn
- Draft PRs by default — never auto-merge
- PR title derived from the spec/decision title

## Architecture

```
src/lib/github.ts           — raw API: getFile, putFile, createBranch, createPR
src/tools/github.ts         — LLM tools: github_read, github_push, github_create_branch, github_create_pr
src/tools/registry.ts       — tool registration
src/hooks/useRepoContext.ts  — session init hook: loads repo context into system prompt
src/components/GitHubSettings.tsx — PAT + linked repo configuration
```

## Non-Goals

- No real-time file watching or webhooks (out of scope for v1)
- No multi-repo sessions in v1
- No OAuth flow — PAT only for now
