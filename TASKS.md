# Tasks: GitHub Repo Integration

## Done
- [x] Store GitHub PAT via GitHubSettings.tsx
- [x] `github_read` LLM tool
- [x] `github_push` LLM tool
- [x] Register tools in registry.ts

## Up Next
- [ ] `github_create_branch` tool — create a named branch via API
- [ ] `github_create_pr` tool — open a draft PR with auto-generated body
- [ ] `useRepoContext` hook — auto-load README/SPEC/DECISIONS into session context on init
- [ ] LinkedRepo field in session settings UI — let user pin a repo to a session
- [ ] Auto-commit on artifact turns — detect file-worthy output and commit silently
- [ ] Context cap logic — trim repo context to ~8k tokens before injecting

## Backlog
- [ ] Repo picker with search (list user repos via API)
- [ ] PAT scope validator — warn if token is missing `repo` scope
- [ ] PR review mode — load open PRs as context for code review sessions
- [ ] Multi-branch session view — see all session branches in a sidebar panel
