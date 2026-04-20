# Decisions: GitHub Repo Integration

## D-001: PAT over OAuth for v1
**Decision:** Use Personal Access Token authentication only for v1.
**Rationale:** OAuth requires a backend callback server, which conflicts with the local-first, no-server architecture of Studio OS Chat. PAT is simpler, works fully client-side, and is already implemented.
**Trade-off:** Less seamless UX than OAuth. Users must manually create and paste a token.
**Revisit:** When/if Studio OS adds a lightweight backend or edge function layer.

## D-002: Tools over auto-wiring for push/read
**Decision:** Expose GitHub capabilities as LLM-callable tools (`github_push`, `github_read`) rather than hardcoded UI buttons.
**Rationale:** Tools are composable. The AI can chain read -> edit -> push in a single turn. Hardcoded buttons only work for predefined workflows.
**Trade-off:** Requires a capable model that reliably calls tools. Weaker models may miss the tool call.
**Revisit:** Add UI shortcuts for the most common flows (e.g. one-tap "save to repo") as a complement, not a replacement.

## D-003: Draft PRs only — never auto-merge
**Decision:** When the AI creates a PR, it is always a draft. Auto-merge is never performed.
**Rationale:** The repo is the user's source of truth. AI proposals should be reviewable and reversible. Auto-merge removes human oversight from a critical step.
**Trade-off:** Slightly more friction for accepted proposals.
**Revisit:** Could add a "merge this PR" tool behind an explicit user confirmation step.
