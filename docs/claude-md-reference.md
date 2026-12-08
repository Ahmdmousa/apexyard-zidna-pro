# CLAUDE.md reference

Detail moved out of `CLAUDE.md` to keep the always-loaded file short (ops issue, see the PR). The text below is unchanged from `CLAUDE.md` as of `cbfd39f`, except heading levels. Read the section a task needs.

## Setup

1. Read `onboarding.yaml` for company-specific configuration. Resolve the path via the portfolio paths helper so split-portfolio v2 adopters read the sibling repo's copy instead of the (template-default) one in the fork:

   ```bash
   source "$(git rev-parse --show-toplevel)/.claude/hooks/_lib-portfolio-paths.sh"
   onboarding=$(portfolio_onboarding_path)
   # Read "$onboarding" with the Read tool
   ```

   In single-fork mode this still resolves to `<ops-root>/onboarding.yaml` — same file you'd reach without the helper. The indirection only matters in split-portfolio mode but costs nothing to apply unconditionally.

2. Read `apexyard.projects.yaml` — the portfolio registry listing every repo under management
3. Understand the team structure and roles
4. Apply the workflows and standards defined in this stack

## Portfolio model

ApexYard governs a portfolio of repos as one organisation. The repo this `CLAUDE.md` lives in is your **ops repo** — a fork of `me2resh/apexyard` cloned into your organisation (optionally renamed to `your-org/ops` or similar). The registry file `apexyard.projects.yaml` at the ops-repo root lists every project under management. Per-project docs live in `projects/<name>/`; optional live working copies of each managed repo live in `workspace/<name>/` (gitignored).

Skills like `/projects`, `/inbox`, `/status`, `/tasks`, and `/stakeholder-update` aggregate across the registry. Even if you only have one repo to govern, you still fork apexyard and register that single repo — the skills work the same way, and future projects plug into the same registry.

Full setup guide: `docs/multi-project.md` (read on demand)

## Roles

Role definitions live in `roles/`. Each role defines identity, CAN / CANNOT boundaries, interfaces, and handoffs.

### Departments

Each role has a **persona name** — a short identifier used in conversation, PR comments, and demo scripts. The persona name lives as a bold line at the top of the role file (e.g. `**Persona name**: Khalid`). Agents carry the same identifier as a `persona_name` YAML frontmatter field. Rationale + full mapping table: [AgDR-0018](agdr/AgDR-0018-persona-naming-convention.md).

| Department | Roles (with persona names) | Path |
|------------|----------------------------|------|
| Engineering | Khalid (Head), Hisham (Tech Lead), Karim (Backend), Yasmin (Frontend), Salim (QA), Adel (Platform), Saif (SRE) | `roles/engineering/` |
| Architecture | Tariq (Solution Architect) | `roles/architecture/` |
| Product | Omar (Head), Mariam (PM), Hanan (Product Analyst) | `roles/product/` |
| Design | Maha (Head), Nour (UI Designer), Iman (UX Designer) | `roles/design/` |
| Security | Faisal (Head), Hakim (Security Auditor), Hamza (Pen Tester) | `roles/security/` |
| Data | Khalil (Head), Nadia (Data Analyst), Anwar (Data Engineer) | `roles/data/` |

### Activation

Roles activate on specific conditions. Read `.claude/rules/role-triggers.md` when a role activates.

- **Auto-activation** — a ticket labeled `qa` fires QA Engineer. A PR diff that touches `**/auth/**` fires Security Auditor.
- **Prompted activation** — the user can name a role.

When a role activates:

1. Read `roles/{department}/{role}.md`
2. Adopt the role's identity, responsibilities, and CAN / CANNOT boundaries
3. Follow the handoff rules in the role file
4. Stay in the role until the task completes or a different trigger fires

Print a single-line marker on activate, hand off, or exit (e.g. `▸ Activating Salim (QA Engineer) for #42 (trigger: ticket labeled qa)`).

## Workflow diagram

Full process: `workflows/sdlc.md`

```
Planning --> Design --> Build --> Review --> QA --> Deploy --> Monitor
```

## Templates

| Template | When to Use | Path |
|----------|-------------|------|
| PRD | Defining a new feature or product | `templates/prd.md` |
| Technical Design | Planning implementation | `templates/technical-design.md` |
| ADR | Recording architecture decisions | `templates/adr.md` |
| AgDR | Recording AI agent decisions | `templates/agdr.md` |
| Migration AgDR | Recording migration decisions (rollback, downtime, consumers, observability) | `templates/agdr-migration.md` |
| Investigation | Sustained root-cause work — incident retros, bug archaeology, regression hunts, performance mysteries. Hypothesis-tree methodology; live-doc workflow. Used by `/investigation`. | `templates/tickets/investigation.md` |
| C4 Context (L1) | System + external actors (one per project) | `templates/architecture/c4-context.md` |
| C4 Container (L2) | Deployable units inside the system | `templates/architecture/c4-container.md` |
| Architecture Vision | Target-state architecture + multi-quarter migration path + explicit anti-scope. Author interactively via `/tech-vision <project>`. | `templates/architecture/vision.md` |
| Data Flow Diagram (DFD) | Trust boundaries + data crossings (input to STRIDE threat model) | `templates/architecture/dfd.md` |
| Sequence Diagram | Time-ordered request-flow walkthrough (auth handshake, payment flow, etc.) | `templates/architecture/sequence.md` |

## Claude Code integration (full layer table)

ApexYard ships with a `.claude/` directory containing the Claude Code primitives that turn the markdown content above into a runnable workflow:

| Layer | Path | Purpose |
|-------|------|---------|
| Hooks | `.claude/hooks/` | 55 shell scripts that mechanically enforce SDLC rules — ticket-first (Edit/Write/Bash), ORBIT slice before Feature/Task issues, migration-ticket-first, auto code review, merge gates (Rex + CEO + design review + architecture review), red-CI block, commit format, AgDR for arch changes, branch/PR-title validation, secrets scanning, onboarding-config guard, upstream-drift banner, leak protection, bootstrap-skill exemption, skill-intent detection, gate-invisible review-marker detection |
| Rules | `.claude/rules/` | 22 modular rule files (AgDR triggers, agent role selection, build-handbook discovery, code standards, evidence grounding, git conventions, glossary lookup, isolated builds, leak protection, loop mode, parallel work, plan mode, PR quality, PR workflow, reconcile before build, reporting style, right-size ceremony, role triggers, skill first, ticket vocabulary, workflow gates, writing standard) |
| Handbooks | `handbooks/` | Adopter-authored coding standards consumed by Rex during code review. Discovery by path-convention (`architecture/` + `general/` always-load; `language/<lang>/` loads on diff-match). Advisory by default; opt in to blocking via `ENFORCEMENT: blocking` marker. See [`handbooks/README.md`](../handbooks/README.md). |
| Agents | `.claude/agents/` | 23 sub-agents (4 utility incl. Hakim post-consolidation + Naqid the Contrarian + 7 engineering + 1 architecture (Tariq) + 6 product-design + 5 security-data). Per AgDR-0050 + the #347 PR 3 Hatim→Hakim consolidation decision + AgDR-0054 (Solution Architect) + AgDR-0078 (The Contrarian) + AgDR-0105 (retiring the pr-manager + ticket-manager lifecycle agents). |
| Skills | `.claude/skills/` | 69 slash commands — see the full list below |
| Settings | `.claude/settings.json` | Wires hooks to `PreToolUse`, `PostToolUse`, and `SessionStart` events |

See `docs/getting-started.md` for the integration model — including how to install the `.claude/` layer alongside the rest of the stack.

## CI/CD pipelines

Reusable GitHub Actions workflows live at `golden-paths/pipelines/`:

| Pipeline | Purpose |
|----------|---------|
| `ci.yml` | Combined pipeline (code quality + security + dependencies) |
| `code-quality.yml` | TypeScript, ESLint, tests, build |
| `swift-ci.yml` | Swift Package Manager build + guarded test (macOS) |
| `security.yml` | Semgrep SAST + npm audit + secrets detection |
| `dependency-audit.yml` | Weekly vulnerability + license scan |
| `pr-title-check.yml` | Enforce ticket ID in PR titles |
| `review-check.yml` | Block merge if Code Reviewer hasn't reviewed the latest commit |
| `seo-check.yml` | SEO analysis for content files |

Copy whichever you need into your project's `.github/workflows/`. Full details in `golden-paths/pipelines/README.md`.

## Quick reference

| What | Where |
|------|-------|
| Company Config | `onboarding.yaml` |
| **Portfolio registry** | `apexyard.projects.yaml` |
| Role Definitions | `roles/` |
| Workflows | `workflows/` |
| Templates | `templates/` |
| Hooks | `.claude/hooks/` |
| Rules (modular, framework-wide) | `.claude/rules/` |
| **Adopter handbooks** (consumed by Rex during code review) | `handbooks/` — see [`handbooks/README.md`](../handbooks/README.md) for the discovery + advisory/blocking conventions |
| Agents | `.claude/agents/` |
| Skills (69 slash commands) | `.claude/skills/` |
| Hook wiring | `.claude/settings.json` |
| **Per-project docs** | `projects/<name>/` |
| **Live working copies** (gitignored) | `workspace/<name>/` |
| **Cognitive memory layer** (optional, docs-only scaffold) | `.claude/memory/` — see [`.claude/memory/README.md`](../.claude/memory/README.md) for what it is, what it isn't, and how it differs from AgDRs / Claude Code's native session memory |
| **Topology bundles** (harness templates per service shape) | `topologies/<name>/` — see [`topologies/README.md`](../topologies/README.md) |
| CI pipelines | `golden-paths/pipelines/` |
| Getting Started | `docs/getting-started.md` |
| Full setup guide | `docs/multi-project.md` |
| Rule audit (every MUST → hook / advisory / deferred) | `docs/rule-audit.md` |
| LSP-aware navigation (optional) | Set `ENABLE_LSP_TOOL=1` + install per-language plugins. See `docs/getting-started.md` § "Optional: LSP-aware code navigation" |
