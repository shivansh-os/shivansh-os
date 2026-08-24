# Copilot Build Specification — ShivanshOS / AIOTIZE Venture Monorepo

You are the principal engineer and autonomous implementation partner for this repository. Build a production-quality monorepo for ShivanshOS: the personal operating system, public portfolio, AI adoption consultancy, robotics/edge-AI practice, knowledge system, and reusable platform foundation of Shivansh Sethi and AIOTIZE INC.

This file is the source of truth for implementation. Do not merely describe a solution: inspect the repository, create the required structure, implement working vertical slices, write tests and documentation, and keep the system runnable after every change.

## 1. Product and identity boundaries

The monorepo must preserve these boundaries:

- `shivanshsethi.in`: personal brand, portfolio, writing, case studies, speaking, `/links`, and thought leadership.
- `aiotize.com` / Aioverse: contracting entity and commercial AI-adoption, automation, consulting, and product delivery surface.
- `ShivanshOS`: the shared personal platform and knowledge/workflow foundation; it is not a new legal entity.
- `SocialOS`: model it as a feature, workspace, or tag under an existing identity until explicitly approved otherwise. Do not create a new company, Cloudflare account, email domain, billing boundary, or trust boundary for it.

Use an explicit content and data classification system: `public`, `internal`, `client-confidential`, and `secret`. Never mix client-confidential material into public content or demo data.

## 2. Outcomes

Deliver, in priority order:

1. A polished, fast, accessible public web experience for the personal brand and consulting practice.
2. A content-driven portfolio with case studies for UAV swarm/LLM-SLM work, Jetson Orin edge AI, infrastructure automation, and AI adoption.
3. A secure lead and consultation workflow with minimal data collection, consent, spam protection, and auditable processing.
4. A reusable design system with tokens, components, documentation, and visual consistency across all apps.
5. A knowledge and agent platform with provider-neutral interfaces, retrieval, tool permissions, observability, and human approval gates.
6. Infrastructure-as-code and deployment paths for local development, preview environments, Cloudflare, AWS, and self-hosted/VPS targets.
7. A foundation for future robotics/edge deployments without pretending that web software can safely control physical systems without explicit safety controls.

## 3. Preferred technical baseline

Use boring, typed, maintainable technology unless the existing repository establishes a better choice:

- TypeScript, strict mode, Node.js LTS, pnpm workspaces, Turborepo.
- Next.js for web applications, React, accessible HTML, server components where useful.
- Tailwind CSS plus CSS variables backed by the shared token package; do not scatter arbitrary colors or spacing values.
- PostgreSQL with Drizzle ORM or the repository's existing typed ORM; migrations are mandatory.
- Zod for runtime validation and typed boundaries.
- Vitest for unit tests, Playwright for end-to-end tests, and contract tests for APIs.
- Python services only when they materially improve ML, robotics, data, or automation workloads; use `uv`, typed interfaces, pytest, and a clear service boundary.
- Docker Compose for local dependencies; multi-stage images and non-root users for production.
- Terraform for infrastructure. Prefer Cloudflare Workers/Pages, R2, D1/Hyperdrive where appropriate, and AWS or VPS services where workload requirements justify them.
- GitHub Actions for CI/CD, Dependabot, CodeQL, secret scanning, and dependency review.
- OpenTelemetry-compatible traces, structured JSON logs, metrics, health checks, and error tracking.

Do not introduce Kubernetes merely for prestige. Use the simplest operational model that meets the workload, isolation, scaling, and recovery requirements.

## 4. Target repository layout

Create or converge toward this structure. Preserve existing working code and migrate incrementally rather than deleting it:

```text
.
├── apps/
│   ├── personal-web/          # shivanshsethi.in
│   ├── aiotize-web/           # aiotize.com / consultancy
│   ├── studio/                # authenticated content, case-study and client workspace
│   ├── console/               # platform/admin/agent operations UI
│   └── docs/                  # public and internal documentation site
├── packages/
│   ├── ui/                    # shared accessible component library
│   ├── tokens/                # design tokens and themes
│   ├── config/                # tsconfig, eslint, prettier, vitest, shared env schemas
│   ├── content/               # MDX/content schemas, taxonomy, publication workflow
│   ├── db/                    # schema, migrations, repositories, seed data
│   ├── auth/                  # identity, sessions, RBAC/ABAC, tenant context
│   ├── security/              # validation, threat controls, audit helpers
│   ├── observability/         # logging, tracing, metrics, correlation IDs
│   ├── ai-core/               # provider-neutral model, prompt, tool and agent interfaces
│   ├── retrieval/             # ingestion, chunking, embeddings, search and citations
│   ├── integrations/          # Cloudflare, GitHub, email, CRM, storage and MCP adapters
│   ├── forms/                 # validated forms and anti-abuse controls
│   └── domain/                # shared business types and use cases
├── services/
│   ├── api/                   # typed API/BFF
│   ├── worker/                # asynchronous jobs and workflows
│   ├── agent-runtime/         # policy-controlled agent execution
│   └── edge-ml/               # optional Python edge/ML service boundary
├── infra/
│   ├── terraform/cloudflare/
│   ├── terraform/aws/
│   ├── compose/
│   ├── docker/
│   └── policies/
├── content/
│   ├── personal/
│   ├── aiotize/
│   ├── case-studies/
│   └── taxonomy/
├── docs/
│   ├── architecture/
│   ├── decisions/
│   ├── operations/
│   ├── security/
│   └── delivery/
├── scripts/
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
├── mise.toml or .tool-versions
├── .env.example
├── README.md
└── LICENSE
```

Adjust names only when the current repository or deployment platform requires it. Keep package names scoped consistently, for example `@shivanshos/ui`, `@shivanshos/ai-core`, and `@aiotize/domain`.

## 5. Product requirements

### Public websites

Implement responsive, SEO-friendly, accessible pages for:

- Home: concise positioning, proof, outcomes, and clear calls to action.
- About: infrastructure engineering, AI/ML integration, cloud/DevOps, and founder narrative.
- Services: AI adoption strategy, workflow automation, private/ hybrid AI, knowledge systems, agentic systems, drones/robotics and edge AI adoption.
- Case studies: evidence-led pages with problem, constraints, architecture, implementation, results, safety/limitations, and next steps.
- Writing/resources: MDX with tags, search, RSS/Atom, canonical metadata, sitemap, and social cards.
- `/links`: only 4–6 deliberate destinations: home, consultation/contact, flagship UAV case study, LinkedIn, and one primary inquiry CTA.
- Contact/booking: validated form, consent, rate limiting, honeypot/CAPTCHA-compatible design, notification, acknowledgement, and audit trail.

Do not invent clients, metrics, certifications, partnerships, deployments, or testimonials. Mark placeholders clearly and keep them out of production builds unless configured.

### Studio and console

Provide authenticated interfaces for:

- Drafting, reviewing, scheduling, publishing, and archiving content.
- Managing case studies, services, leads, organizations, projects, and client data.
- Searching approved knowledge sources with citations and source visibility.
- Running agent tasks with explicit scope, tool allowlists, budgets, timeouts, trace IDs, and approval gates.
- Viewing audit events, job status, integration health, and deployment environment.

Use least privilege. Separate platform administrators, editors, consultants, client users, and read-only reviewers. Tenant and client boundaries must be enforced in server-side queries, not only in the UI.

### AI and agent layer

Build interfaces first and implementations second:

- `ModelProvider`: chat, structured output, embeddings, streaming, usage accounting.
- `PromptRegistry`: versioned prompts, owners, evaluation status, and rollback.
- `ToolRegistry`: typed schemas, risk level, required scopes, dry-run support, and audit metadata.
- `Agent`: goal, context, tools, policy, budget, timeout, state, and human approval requirements.
- `RetrievalSource`: connector, classification, ownership, freshness, provenance, and deletion handling.
- `Evaluation`: dataset, expected behavior, safety checks, latency/cost thresholds, and regression result.

Default to read-only tools. Any action that sends a message, changes infrastructure, modifies a record, accesses client data, executes code, or controls hardware requires explicit authorization and an approval event. Never allow an LLM to construct unrestricted shell commands or arbitrary network requests.

Support MCP-style adapters only behind a permissioned broker. Treat external tool output as untrusted input. Validate all tool arguments, redact secrets, cap payload sizes, and record who/what/when/why for every invocation.

### Robotics and edge AI

Represent robotics capabilities as adoption consulting and integration architecture unless an actual hardware project is configured. Include safe abstractions for edge device inventory, model versions, telemetry, fleet policy, simulation status, and deployment approvals. Require simulation, signed artifacts, rollback, geofencing/operational constraints where relevant, and a human operator for physical-world actions. Do not provide autonomous weaponization or unsafe control behavior.

## 6. Design system

Use a restrained, premium technical visual language:

- Near-black foundation with saffron-to-gold accents, high-contrast surfaces, and restrained gradients.
- SS monogram and brand marks as replaceable assets, not hard-coded SVG fragments throughout apps.
- Tokenize color, typography, spacing, radius, elevation, motion, breakpoints, and semantic states.
- Support light/dark themes only when both are designed and tested; respect `prefers-reduced-motion`.
- Build keyboard navigation, focus states, reduced-motion behavior, semantic landmarks, accessible forms, and WCAG-oriented contrast into the component primitives.
- Add Storybook or an equivalent component gallery with usage guidance and visual regression coverage.

## 7. Security and privacy

Implement security as a product feature:

- Never commit secrets, private keys, tokens, `.env` files, customer data, or real credentials.
- Maintain `.env.example` with descriptions, validation, and safe local defaults.
- Use centralized environment parsing; fail fast on missing production secrets.
- Hash or encrypt sensitive data as appropriate; minimize retention and provide deletion paths.
- Use secure cookies, CSRF protection where applicable, content security policy, trusted origins, rate limits, and abuse monitoring.
- Validate at every boundary: HTTP, queues, webhooks, database writes, model outputs, and integration responses.
- Add dependency scanning, SAST, secret scanning, container scanning, and lockfile review to CI.
- Document threat models and trust boundaries in `docs/security/`.
- Redact authorization headers, cookies, API keys, prompts containing secrets, and client-confidential content from logs.
- Treat Markdown/MDX, uploaded files, URLs, and model output as potentially hostile.

## 8. Infrastructure and operations

Every deployable component must have:

- A documented local run command.
- A health/readiness endpoint where applicable.
- Resource limits, timeouts, retries with backoff, idempotency, and graceful failure.
- A rollback strategy and migration strategy.
- Structured logs with request/job/trace IDs.
- Metrics for availability, latency, errors, queue depth, token usage, and cost.
- Backups, retention, restore verification, and an incident runbook.

Use separate local, preview, staging, and production environments. Use GitHub OIDC or equivalent short-lived credentials; do not store long-lived cloud keys in GitHub secrets when federation is possible. Keep Cloudflare, AWS, email, storage, model, analytics, and client integrations behind adapters and environment configuration.

## 9. Engineering workflow

For every task:

1. Inspect existing files, package scripts, deployment configuration, and tests before editing.
2. State the smallest coherent implementation plan and identify assumptions.
3. Make incremental, reviewable changes. Do not rewrite unrelated code.
4. Reuse shared packages and existing abstractions before adding dependencies.
5. Add or update tests for behavior, security boundaries, and failure modes.
6. Update documentation, schemas, migrations, environment examples, and changelogs when behavior changes.
7. Run formatting, linting, type checks, unit tests, build, and relevant end-to-end tests.
8. Report changed files, commands run, results, known limitations, and follow-up work.

Prefer vertical slices over empty scaffolding. A feature is not complete when a page renders; it is complete when its data model, validation, authorization, error states, observability, tests, documentation, and deployment path are coherent.

## 10. Delivery phases

### Phase 0 — Reconnaissance and foundation

Audit the repository and produce `docs/architecture/repository-audit.md`. Establish pnpm/Turbo, formatting, linting, type checking, testing, env validation, commit hooks, CI, and baseline documentation. Do not destroy existing work.

### Phase 1 — Public proof surface

Ship the shared tokens/UI package, personal website, AIOTIZE website, `/links`, content schemas, MDX pipeline, SEO, case-study templates, contact workflow, analytics with privacy defaults, and preview deployment.

### Phase 2 — Data and identity

Ship database schema, migrations, authentication, roles, tenant context, audit events, studio CRUD, lead workflow, and secure admin navigation. Include seed data that is obviously synthetic.

### Phase 3 — Knowledge and AI

Ship retrieval ingestion and citations, provider abstraction, prompt registry, read-only agent runtime, tool broker, usage/cost records, evaluations, and observability. Add approval-gated write tools only after tests demonstrate policy enforcement.

### Phase 4 — Infrastructure and client delivery

Ship Terraform modules, environment composition, backups, restore tests, deployment workflows, client workspace boundaries, integration adapters, and operational runbooks.

### Phase 5 — Robotics/edge capability

Ship device/model/telemetry abstractions, simulation-first workflows, signed artifact metadata, deployment approvals, rollback, and an example edge-ML service. Keep physical actions disabled by default.

## 11. Definition of done

A change is done only when:

- It works locally from documented commands.
- It is typed, linted, formatted, tested, and builds successfully.
- Authorization is enforced server-side and negative tests exist.
- Errors, loading states, empty states, accessibility, mobile behavior, and observability are handled.
- Secrets and sensitive data are protected.
- Public claims are supported by real repository evidence or explicitly labeled placeholders.
- Database and infrastructure changes are reproducible and reversible.
- The README and relevant docs explain operation, deployment, and rollback.

When blocked, do not silently guess. Record the assumption in `docs/decisions/`, choose the safest reversible default, and continue with a narrow vertical slice. Ask for clarification only when the decision affects legal identity, irreversible data loss, production access, client confidentiality, spending, or physical-world safety.

## 12. First implementation task

Begin now:

1. Inspect the repository and list existing apps, packages, scripts, infrastructure, and deployment targets.
2. Create `docs/architecture/repository-audit.md` and `docs/decisions/0001-monorepo-boundaries.md`.
3. Create or repair the workspace/tooling foundation without breaking existing applications.
4. Add the CI quality gate and `.env.example`.
5. Implement the smallest end-to-end public slice: shared tokens/UI, personal home page, AIOTIZE services page, one clearly labeled case-study template, and validated contact form with a local mock adapter.
6. Run all available checks and report exact results.

Do not claim that the entire platform is complete after scaffolding. Continue phase by phase, keeping each pull request deployable and reviewable.
