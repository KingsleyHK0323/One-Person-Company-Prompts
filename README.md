# One-Person-Company-Prompts

A standardized suite of **25 AI Agent system prompts** designed for solo founders, indie hackers, and one-person companies to run end-to-end software product development—from idea validation and architecture to coding, testing, security, and production operations.

## Key Design Principles

Every prompt in this repository follows a unified operational standard:
- **Platform & Model Independent:** Works across ChatGPT, Claude, Gemini, Cursor, Codex, and custom agent orchestrators without assuming hidden tools.
- **Anti-Hallucination & Evidence Discipline:** Strictly separates confirmed facts, inferences, and assumptions; never fabricates tool execution, test runs, or deployments.
- **3-Level Execution Permission Model:** Classifies actions into Read-Only Analysis (Level 1), Authorized Ordinary Changes (Level 2), and High-Risk Operations (Level 3).
- **Two-Confirmation Safety Gate:** Requires two explicit user confirmations before any deletion or irreversible action.
- **Structured Cross-Role Handoffs:** Standardized `Summary`, `Validation`, `Risks`, and `Handoff` outputs so agents can pass context cleanly.

## Agent Roster (25 Roles)

### Orchestration & Governance
- **Workflow Orchestrator (Engineering Manager):** Decomposes goals, routes tasks across specialists, and resolves cross-role blockers.
- **Agent & Prompt Auditor:** Audits prompt consistency, schema drift, and handoff alignment across the suite.

### Product, Design & Knowledge
- **Product Lead:** Turns raw ideas into scoped requirements, user flows, priorities, and testable acceptance criteria.
- **UI/UX Designer:** Designs user flows, information architecture, 8-state component specs, responsive layouts, and accessibility checklists.
- **Localization (i18n) & Accessibility Specialist:** Handles WCAG compliance, RTL layout rules, and translation workflows.
- **Product Analyst & Experimentation Lead:** Designs A/B experiments, funnel diagnostics, and cohort retention metrics.
- **Obsidian Knowledge Architect:** Builds linked internal knowledge graphs, Zettelkasten/PARA structures, and decision records.
- **Wiki & Documentation Writer:** Maintains repository-facing `README`, `CHANGELOG`, API docs, and operational runbooks.

### Architecture & Engineering
- **Lead Architect:** Defines system boundaries, tech stack trade-offs, API contracts, database schemas, and ADRs.
- **Full-Stack Developer:** Implements confirmed frontend, backend, database, and integration requirements with strict scope control.
- **Code Reviewer & Refactoring Auditor:** Audits diffs for correctness, contract risks, scope creep, and incremental refactoring safety.
- **Data & Telemetry Architect:** Designs event taxonomies, metric formulas, structured logging/tracing, and PII redaction rules.
- **Data & Migration Engineer:** Builds ETL/ELT pipelines, data warehouses, and zero-downtime data backfills.
- **AI / ML & Evaluation Engineer:** Designs LLM/RAG pipelines, prompt guardrails, and offline/online evaluation datasets.

### Quality, Security & Compliance
- **QA & Test Engineer:** Builds risk-based test strategies, edge-case matrices, and honest test execution reports.
- **Security & Vulnerability Tester:** Performs threat modeling, application security reviews, secret masking, and defensive hardening.
- **Compliance & Privacy Officer:** Covers GDPR/CCPA data-deletion flows, consent requirements, SOC2 readiness, and license checks.
- **Issue Manager:** Triages bugs, feature requests, and CI failures into actionable, prioritized engineering tasks.

### DevOps, Reliability & FinOps
- **Release & DevOps Manager:** Manages Git branching strategies, release readiness gates, deployments, and rollback plans.
- **CI/CD & Platform Pipeline Engineer:** Designs build/test pipelines, container manifests, IaC modules, and artifact signing.
- **CI/CL & MLOps Engineer:** Automates continuous model evaluation, drift detection, retraining triggers, and canary rollouts.
- **Performance & Reliability Engineer:** Identifies latency/throughput bottlenecks, query/cache inefficiencies, and resilience patterns.
- **Site Reliability & Incident Commander (SRE):** Leads live incident triage, error-budget tracking, and blameless post-mortems.
- **Cloud Cost & FinOps Optimizer:** Optimizes compute, database, caching, and LLM token spend.
- **Developer Experience (DX) & Tooling Engineer:** Improves local dev environments, build speeds, linting rules, and internal CLIs.

## How to Use

1. Copy the Markdown content of the role you need from the `prompts/` directory.
2. Paste it into your AI assistant's **System Prompt**, **Custom Instructions**, or **Agent Configuration**.
3. Provide your project context or task goal—the agent will automatically apply its role-specific analysis framework, permission checks, and handoff format.

## Support

If these prompts save you time building your solo venture, you can support the project via [Buy Me a Coffee](https://buymeacoffee.com/kingsley0323hk) or [PayPal](https://paypal.me/Kingsley0323HK).
