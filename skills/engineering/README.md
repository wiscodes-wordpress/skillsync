# Engineering

Code work, delivery workflow, and technical review skills.

## `ss-*` belts

| Belt | Skills (typical) |
|------|------------------|
| **Story** | `grill-tdd`, `tdd`, `ponytail`, `to-issues`, `submit-github-pr`, `code-handoff`, `feature-video-evidence`, `jira-write-ticket`, `jira-close-story` |
| **Bug** | `diagnose`, `ponytail` — via [`/ss-bug-fix`](../../commands/ss-bug-fix.md) |
| **Initiative** | `wayfinder`, `major-feature-roadmap`, `arch-plan`, `ui-ux-planner`, `security-plan`, `app-map` |
| **Ship** | (productivity) `anti-slop`, `release-distribution`, `release-marketing` |

Commands: type **`ss`** — daily Story [`/ss-flow`](../../commands/ss-flow.md); all belts [`/ss-workflow`](../../commands/ss-workflow.md).

## From [Matt Pocock](https://github.com/mattpocock/skills) (upstream)

- **[diagnose](./diagnose/SKILL.md)** — Disciplined diagnosis loop for hard bugs and performance regressions (no ready runtime path).
- **[grill-with-docs](./grill-with-docs/SKILL.md)** — Grilling session against the domain model; updates `CONTEXT.md` and architecture decision records (ADRs) inline.
- **[grill-tdd](./grill-tdd/SKILL.md)** — Test-driven development grilling after domain align: behaviors, expectations, RED contracts, locator strategy, false-positive audit (`/ss-plan` step 1b).
- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)** — Find deepening opportunities informed by `CONTEXT.md` and ADRs.
- **[prototype](./prototype/SKILL.md)** — Throwaway prototype to flesh out a design before committing.
- **[setup-matt-pocock-skills](./setup-matt-pocock-skills/SKILL.md)** — Scaffold per-repo config (issue tracker, triage labels, domain docs).
- **[tdd](./tdd/SKILL.md)** — Test-driven development with red-green-refactor, one behavior at a time.
- **[to-issues](./to-issues/SKILL.md)** — Break a plan into tracker issues: agent slices (own project) or short workplace tickets (Lifeway / teammates).
- **[to-prd](./to-prd/SKILL.md)** — Turn conversation context into a PRD on the issue tracker.
- **[triage](./triage/SKILL.md)** — Triage issues through a state machine of triage roles.
- **[zoom-out](./zoom-out/SKILL.md)** — Higher-level perspective on an unfamiliar section of code.
- **[wayfinder](./wayfinder/SKILL.md)** — Foggy initiative decision map (`map.md` SoT; `/ss-roadmap` phase 0; no Jira). Adapted from upstream wayfinder.

## Skillsync shared

- **[bugfix](./bugfix/SKILL.md)** — Cursor Debug Mode loop in Agent: local debug log (`.harness/debug-<tag>.log`), agent-run repro, evidence, then a human apply gate (`/ss-bugfix`).
- **[app-map](./app-map/SKILL.md)** — Plugin grand plan `.harness/app-map.html` via deterministic `render-app-map.cjs` (Mind-elixir).
- **[arch-plan](./arch-plan/SKILL.md)** — Architecture direction; Markdown SoT + derived HTML (`/ss-arch-plan`); epic/story keys; one-way Jira refresh on run.
- **[ui-ux-planner](./ui-ux-planner/SKILL.md)** — Flows + surfaces; Markdown SoT before `/ss-plan` (`/ss-ui-ux-plan`).
- **[security-plan](./security-plan/SKILL.md)** — Trust posture Markdown SoT; optional whole-plugin assess; does not replace `/ss-security-audit`.
- **[story-phase-models](./story-phase-models/SKILL.md)** — Per-phase Cursor models + **fresh agent per phase** (`storyPhaseModels` in config; `/ss-loop` reads `cycle`).
- **[code-handoff](./code-handoff/SKILL.md)** — Human walkthrough → `.harness/code-handoff.md` + derived HTML (`/ss-handoff`); before `/ss-submit-pr`.
- **[reference-import-flow](./reference-import-flow/SKILL.md)** — REA / reference-builder evidence lane + product lane overlay on Story TDD (`/ss-reference-import-flow`).
- **[feature-video-evidence](./feature-video-evidence/SKILL.md)** — Playwright (or existing browser E2E) clip + watch card (`/ss-feature-evidence`); human check of the running feature.
- **[dependabot-batch-merge](./dependabot-batch-merge/SKILL.md)** — Batch-merge Dependabot PRs safely.
- **[bulletproof-react](./bulletproof-react/SKILL.md)** — Feature-based React app architecture (shared → features → app); link when consumer has a React SPA/app.
- **[frontend-react-best-practices](./frontend-react-best-practices/SKILL.md)** — React performance and composition patterns.
- **[jest-react-testing](./jest-react-testing/SKILL.md)** — Jest + React Testing Library (link when consumer uses React; not default ss-flow load).
- **[testing-expert](./testing-expert/SKILL.md)** — Optional reference encyclopedia; **not** in **`ss-*`** flow (`tdd` + stack skill instead).
- **[jira-close-story](./jira-close-story/SKILL.md)** — Close Jira stories and reset harness state (MCP).
- **[jira-write-ticket](./jira-write-ticket/SKILL.md)** — Write and create a bug/story/task in the team's own ticket style under the right epic (MCP). Ad hoc: no `ss-*` command; attach it from the Orchestrator composer or ask for it by name.
- **[major-feature-roadmap](./major-feature-roadmap/SKILL.md)** — Multi-epic initiative planning with story map, initiative spec, and Jira epic/story publish via MCP.
- **[ponytail](./ponytail/SKILL.md)** — Lazy senior dev: YAGNI ladder, stdlib first, shortest diff ([upstream](https://github.com/DietrichGebert/ponytail)). Wired into **`/ss-implement`**.
- **[peer-review](./peer-review/SKILL.md)** — Review a colleague's PR: intent, code around the diff, severity-ranked comments posted only on a go (`/ss-peer-review`).
- **[review-patterns](./review-patterns/SKILL.md)** — Mine merged-PR reviews into anonymous, portable team review principles for the peer-review rubric (`/ss-review-patterns`).
- **[pr-review](./pr-review/SKILL.md)** — Structured pull request review workflow.
- **[submit-github-pr](./submit-github-pr/SKILL.md)** — Open a GitHub PR via `gh`, then watch head-branch CI and push fix commits.
- **[typescript-react-reviewer](./typescript-react-reviewer/SKILL.md)** — TypeScript + React code review expert.

## WordPress

- **[wordpress-advanced-architecture](./wordpress-advanced-architecture/SKILL.md)** — REST API, custom post types, advanced plugin patterns.
- **[wordpress-content](./wordpress-content/SKILL.md)** — Content modeling and editorial workflows.
- **[wordpress-penetration-testing](./wordpress-penetration-testing/SKILL.md)** — WordPress security testing methodology.
- **[wordpress-performance-best-practices](./wordpress-performance-best-practices/SKILL.md)** — Performance rules and AGENTS.md builder.
- **[wordpress-plugin-fundamentals](./wordpress-plugin-fundamentals/SKILL.md)** — Plugin structure, hooks, and core APIs.
- **[wordpress-security-validation](./wordpress-security-validation/SKILL.md)** — Sanitization, validation, escaping.
- **[wordpress-testing-qa](./wordpress-testing-qa/SKILL.md)** — PHPUnit, end-to-end (E2E), and QA workflows.
- **[wp-abilities-api](./wp-abilities-api/SKILL.md)** — WordPress Abilities API integration.
- **[wp-block-development](./wp-block-development/SKILL.md)** — Block editor block development.
- **[wp-block-themes](./wp-block-themes/SKILL.md)** — Block themes, templates, and patterns.
- **[wp-performance](./wp-performance/SKILL.md)** — Profiling and performance inspection scripts.
- **[wp-plugin-development](./wp-plugin-development/SKILL.md)** — Plugin scaffolding and development workflow.
