Agent: claude
  What it does: General catch-all — any task that doesn't fit a specific agent                        
  ────────────────────────────────────────
  Agent: claude-code-guide
  What it does: Answers questions about Claude Code CLI, hooks, MCP, Agent SDK, Anthropic API
  ────────────────────────────────────────
  Agent: create-tasks
  What it does: Reads phase files + milestones.json → creates one GitHub Issue per work item with correct milestone
  ────────────────────────────────────────
  Agent: db-schema-designer
  What it does: Designs relational DB schemas from a spec or description — asks clarifying questions, produces full ERD
  ────────────────────────────────────────
  Agent: Explore
  What it does: Fast read-only code search — finds files, symbols, references. No writing
  ────────────────────────────────────────
  Agent: general-purpose
  What it does: Multi-step research across the codebase or web. Good when you don't know where to look
  ────────────────────────────────────────
  Agent: github-issue-solver
  What it does: Takes a GitHub issue number, investigates root cause, implements + commits the fix
  ────────────────────────────────────────
  Agent: Plan
  What it does: Software architect — produces step-by-step implementation plans with file paths and tradeoffs
  ────────────────────────────────────────
  Agent: plan-mvp
  What it does: Writes docs/phases/phase-N.md, creates GitHub Milestones, updates milestones.json
  ────────────────────────────────────────
  Agent: review-senior
  What it does: Reads both spec files, produces VERDICT: APPROVED or CHANGES NEEDED — gates plan-mvp
  ────────────────────────────────────────
  Agent: spec-backend
  What it does: Writes docs/specs/backend.md — FastAPI + PostgreSQL full spec
  ────────────────────────────────────────
  Agent: spec-devops
  What it does: Writes docs/specs/devops.md — Docker, Nginx, CI/CD, secrets spec
  ────────────────────────────────────────
  Agent: spec-frontend
  What it does: Writes docs/specs/frontend.md — Next.js + Shadcn spec
  ────────────────────────────────────────
  Agent: statusline-setup
  What it does: Configures the Claude Code status bar setting
