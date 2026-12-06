# YQ Web Studio Engineering Workflow & Governance

All contributors and AI agents working in this repository must strictly adhere to the company-standard engineering workflow:

## 1. Branching & Commit Conventions
- Work is organized around Jira tickets under project key `YQWS`.
- **Never commit directly to `main`**. All work begins on an isolated branch: `<type>/<TICKET-KEY>-<description>` (e.g. `feat/YQWS-5-case-studies`).
- Commit messages: `[YQWS] type(scope): description (YQWS-n)`.
- PR titles: `[YQWS] type(scope): description (YQWS-n)`.

## 2. Mandatory Approval Gates
1. **Gate 1 (Automated AI Review - CodeRabbit):** CodeRabbit automated approval is mandatory before human code review. CodeRabbit is strictly configured to evaluate only changed files; legacy code outside the diff is non-blocking.
2. **Gate 2 (Human Lead Review - Yusuf Qureshi):** Final architectural and functional review authorization before merge.
3. **Gate 3 (PR Confirmation):** Human review of PR summary, visual proof, and test results before opening.

## 3. Mandatory PR Skill Rule (Hard-Gate)
> **The `automated-pr-creator` skill MUST ALWAYS be used whenever any Pull Request is created.**  
> Manual or ad-hoc PR creation without this skill is strictly forbidden. The skill ensures 100% pre-filled Ultra-Lean templates, Playwright visual evidence, and test metrics.
<!-- BEGIN:mandatory-skill-routing -->
# Mandatory Skill Routing (Auto-Activation)

Repository skills live in `.agents/skills/` and load via progressive disclosure. Whenever a task matches any row below, you **MUST** read the matching `SKILL.md` **before** writing code, proposing architecture, or completing verification (skip only for trivial 1-line factual Q&A):

| Task / Context | Required Skill(s) to Read First |
| :--- | :--- |
| Any non-trivial code edit, feature, or refactor | `karpathy-guidelines` |
| Web UI design, redesign, polish, UX, or accessibility review | `web-design-guidelines`, `impeccable` |
| Browser testing, E2E verification, Playwright scripts, or visual PR evidence | `playwright-cli` |
| Auth, payments, webhooks, API routes, CI workflows, secrets, or security reviews | `security-audit` |
| Creating any Pull Request | `automated-pr-creator` |

**Enforcement:** State briefly which skill(s) you loaded when starting work, and follow their checklists without skipping steps.
<!-- END:mandatory-skill-routing -->
