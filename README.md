# agents

Global AI agent rules (`AGENTS.md`) and reusable skills (`skills/`).

## Structure

- `AGENTS.md`: Global safety, collaboration, communication, Git, and local environment rules.
- `skills/`: 24 standalone agent skills.

## Skills Index

| Skill | Summary |
| --- | --- |
| `ask-matt` | Route requests to the matching skill or engineering flow. |
| `code-review` | Review changes along coding standards and specification axes in parallel sub-agents. |
| `codebase-design` | Shared vocabulary for designing deep modules and maintainable seams. |
| `diagnosing-bugs` | Structured diagnosis loop for hard bugs and performance regressions. |
| `domain-modeling` | Build and sharpen domain models, `GLOSSARY.md`, and ADRs. |
| `grill-me` | Interactive interview to stress-test and sharpen a plan or design. |
| `grill-with-docs` | Interactive interview that also creates ADRs and glossary documentation. |
| `grilling` | Relentless questioning workflow to stress-test plans, decisions, or ideas. |
| `handoff` | Compact the current conversation into a handoff document for another agent. |
| `implement` | Implement work from a spec or ticket set. |
| `implement-spec` | Implement outputs produced by `to-spec` and `to-tickets`. |
| `improve-codebase-architecture` | Scan a codebase for deepening opportunities and produce a visual HTML report. |
| `prototype` | Build a throwaway prototype to validate logic, state models, or UI direction. |
| `research` | Investigate questions against primary sources and capture findings in Markdown. |
| `retro` | Run a structured retrospective on a coding session. |
| `setup-matt-pocock-skills` | Configure a repository's issue tracker, triage labels, and domain doc layout. |
| `tdd` | Test-driven development workflow (red-green-refactor and integration tests). |
| `to-spec` | Synthesize the current conversation into a spec in the issue tracker. |
| `to-tickets` | Break a plan or spec into tracer-bullet tickets with blocking edges. |
| `wait-what` | Re-pitch an unclear preceding message concisely. |
| `watch` | Single-agent supervised execution with periodic 3-minute progress/diff checks and final verification. |
| `watch-plus` | Multi-agent supervised orchestration with clean-context plan audit, parallel task execution, periodic checks, and independent review. |
| `wayfinder` | Map multi-session work into linked decision tickets in an issue tracker. |
| `writing-for-agents` | Reference for writing skills, `AGENTS.md`, and `CLAUDE.md`. |

## Setup

Clone this repository into `~/.agents` (or symlink `AGENTS.md` and desired subdirectories under `skills/` into your agent configuration directory).
