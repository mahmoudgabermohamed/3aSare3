<!--
SYNC IMPACT REPORT (temporary — remove before committing)
- Version change: template (unversioned) → 1.0.0 (initial ratification)
- Modified principles: none (first adoption). Template had 5 principle slots; expanded to 10
  per project input:
  I. Security First · II. Strict Tenant Isolation · III. Secure BYOK Credential Management ·
  IV. Clean Architecture & Separation of Concerns · V. Reusable & Maintainable Components ·
  VI. API Documentation & Validation · VII. Automated Testing ·
  VIII. Responsive, Accessible & Bilingual UI · IX. Error Handling & Observability ·
  X. Performance & Scalability
- Added sections: "Product Scope, Domain Rules & Technical Constraints" (template SECTION_2),
  "Development Workflow & Quality Gates" (template SECTION_3), Governance
- Removed sections: none
- Dependent templates (read the constitution at runtime; not modified by this command):
  - .specify/templates/plan-template.md — "Constitution Check" gates derive from this file ✅
  - .specify/templates/spec-template.md — no change required ✅
  - .specify/templates/tasks-template.md — test tasks are MANDATORY per Principle VII ✅
  - .specify/templates/checklist-template.md — no change required ✅
- Deferred TODOs: none. Concrete values (image dimension presets, caption limits, model names,
  performance budgets refinement) are intentionally delegated to feature specs/plans.
-->

# 3aSare3 AI Constitution

3aSare3 AI is a multi-tenant SaaS application that lets customers generate complete social media
posts (image, caption and title) for their brands using their own Google Gemini or OpenAI API keys
(Bring Your Own Key, "BYOK"). This constitution defines the non-negotiable rules that every
specification, plan, task list, implementation and review MUST follow.

## Core Principles

### I. Security First (NON-NEGOTIABLE)

- Security requirements MUST be identified in every feature spec and plan; a feature without a
  documented threat consideration (authn, authz, data exposure, secrets, input handling) MUST NOT
  move to implementation.
- Secrets (Supabase service-role key, JWT secret, database URLs, encryption keys, customer API
  keys) MUST NEVER be committed, hardcoded, sent to the browser, or bundled into frontend code.
  Only explicitly public values (e.g., Supabase URL and anon key) MAY use `NEXT_PUBLIC_*` variables.
- The Supabase service-role key MUST exist only in the backend environment.
- All external input (request bodies, query params, headers, file uploads, AI provider responses)
  MUST be validated and treated as untrusted. File uploads MUST be checked for type and size.
- Authorization MUST be enforced in two independent layers: the FastAPI backend AND PostgreSQL
  Row Level Security (RLS). Neither layer may assume the other is sufficient.
- CORS MUST use an explicit allowlist sourced from environment variables; wildcard origins are
  forbidden outside local development.
- Dependencies MUST be pinned via lockfiles and scanned for known vulnerabilities in CI.
- AI-generated text MUST be rendered as text (never as raw HTML) to prevent injection.

**Rationale**: The product stores third-party credentials and private brand data for many
customers; a single breach compromises every tenant and their paid AI accounts.

### II. Strict Tenant Isolation (NON-NEGOTIABLE)

- The tenant boundary is the customer user account (the Owner). Every tenant-owned row MUST carry
  an owner reference (`owner_id` → `auth.users.id`), directly or via an enforced foreign-key chain
  (e.g., `generation → brand → owner`).
- RLS MUST be enabled on every table in any schema reachable through Supabase APIs, with
  deny-by-default policies scoped to `auth.uid()`. A table without RLS MUST NOT be merged.
- The backend MUST derive the acting user exclusively from a verified Supabase JWT. User IDs,
  tenant IDs or owner IDs supplied by the client (body, query, path, headers) MUST NEVER be used
  to decide authorization.
- Every resource lookup by ID (brand, brand kit, generation, asset) MUST be scoped by the
  authenticated owner in the query itself, not checked after fetching.
- Requests for another tenant's resource MUST return `404 Not Found` (not `403`) to prevent
  resource enumeration.
- When the backend uses elevated (service-role) access, every query MUST still be explicitly
  filtered by the authenticated owner; elevated access MUST be confined to a clearly named
  repository/adapter layer.
- Supabase Storage objects MUST be stored under owner-scoped paths (e.g., `{owner_id}/{brand_id}/…`)
  with storage policies enforcing ownership; private assets MUST be served via short-lived signed URLs.
- Cross-tenant access tests (Principle VII) are mandatory for every tenant-owned resource.

**Rationale**: Leaking one tenant's brands, content or credentials to another is the most severe
failure this product can have.

### III. Secure BYOK Credential Management (NON-NEGOTIABLE)

- Customer AI provider API keys MUST be stored only in Supabase Vault (encrypted at rest).
  Application tables MAY store only a reference to the Vault secret plus non-sensitive metadata
  (provider, label, last four characters, status, timestamps).
- Keys MUST be decrypted only inside the backend, only at the moment of a provider call, held only
  in memory for the duration of that request, and never cached, persisted elsewhere, or reused
  across users.
- Keys MUST NEVER be returned by any API response, including to their owner. After submission the
  frontend sees masked metadata only (e.g., `sk-…AB12`).
- Keys MUST NEVER appear in logs, traces, error messages, exception payloads, analytics events,
  test fixtures or database dumps. Logging and error pipelines MUST redact key-shaped values.
- All calls to Gemini and OpenAI MUST originate from the backend; the browser MUST NEVER call AI
  providers directly.
- Credentials belong to the user and are shared across all of that user's brands. Users MUST be
  able to add, validate, replace (rotate) and delete their keys; deletion MUST remove the Vault
  secret, not just the reference.
- A key MUST be validated with a minimal, low-cost provider request when saved, and its status
  surfaced to the user.
- Platform administrators MUST NOT be able to view decrypted customer keys through any
  application surface.

**Rationale**: Customers pay providers directly with these keys; exposure causes direct financial
loss and destroys trust.

### IV. Clean Architecture & Separation of Concerns

- The system is a modular monolith in a single Git repository: one Next.js frontend, one FastAPI
  backend, and Supabase (Auth, PostgreSQL, Vault, Storage). Additional deployable services MUST NOT
  be introduced without a constitution-compliant justification in the plan's Complexity Tracking.
- The frontend is responsible for presentation, client-side UX validation and session handling.
  It MUST use Supabase directly only for authentication; all domain reads/writes and all AI
  operations MUST go through the FastAPI backend. Any exception MUST be justified in the plan and
  covered by RLS tests.
- The backend MUST follow layered boundaries: API routers (transport, auth, validation) →
  services/use cases (business rules) → domain models → repositories and adapters (PostgreSQL,
  Vault, Storage, AI providers). Business logic MUST NOT live in route handlers, React components,
  or database triggers unless justified.
- AI integrations MUST sit behind provider-agnostic interfaces with text generation and image
  generation as separate capabilities (e.g., `TextGenerationProvider`, `ImageGenerationProvider`).
  Provider-specific code (Gemini, OpenAI) MUST be isolated in adapters so providers can be added,
  swapped or mocked without changing services.
- Provider model identifiers and prompt templates MUST be configuration/versioned assets, not
  scattered string literals.
- Database schema changes MUST be made only through version-controlled migrations.

**Rationale**: Clear boundaries keep security checks centralized, make providers replaceable, and
keep the monolith maintainable without the operational cost of microservices.

### V. Reusable & Maintainable Components

- UI MUST be built from shadcn/ui primitives and a shared, project-owned component layer; feature
  code MUST NOT duplicate existing components. Logic repeated a third time MUST be extracted.
- Styling MUST use Tailwind CSS with centralized design tokens (colors, spacing, typography);
  ad-hoc inline styles and magic values are forbidden except where justified.
- TypeScript MUST run in `strict` mode; `any` requires an inline justification. Python code MUST
  be fully type-annotated and pass a static type checker in CI.
- Linting and formatting MUST be automated and enforced in CI (e.g., ESLint + Prettier for the
  frontend, Ruff for the backend).
- Frontend API types MUST be generated from the backend OpenAPI schema rather than hand-written.
- Modules MUST have a single clear responsibility; dead code and commented-out code MUST NOT be
  merged.

**Rationale**: Consistency and type safety lower defect rates and make the codebase approachable
as it grows.

### VI. API Documentation & Validation

- The FastAPI-generated OpenAPI schema is the single source of truth for the API contract. Every
  endpoint MUST declare Pydantic request and response models, a summary, auth requirements and
  documented error responses.
- The backend is the authoritative validator. Frontend validation (e.g., zod) improves UX but MUST
  NOT be relied on for correctness or security.
- APIs MUST be versioned under a path prefix (e.g., `/api/v1`). Breaking contract changes MUST be
  introduced under a new version or with a documented migration plan.
- Errors MUST use one consistent envelope (stable machine-readable `code`, human-readable
  `message`, optional field `details`, and `request_id`).
- List endpoints MUST be paginated and MUST be owner-scoped.
- Contract changes MUST update the generated frontend client in the same change.

**Rationale**: A documented, validated contract prevents frontend/backend drift and rejects
malformed or malicious input at the boundary.

### VII. Automated Testing

- Every change that adds or modifies behavior MUST include automated tests in the same pull
  request. Bug fixes MUST include a regression test that fails before the fix.
- Required test layers:
  - Backend unit tests (pytest) for services, domain rules and adapters.
  - Backend integration tests against the local Supabase stack (database, RLS, Storage, Vault).
  - Frontend component tests (e.g., Vitest + React Testing Library).
  - End-to-end tests (e.g., Playwright) for critical user journeys: sign-up/sign-in, credential
    management, brand and Brand Kit management, post generation, edit and save.
- Mandatory security tests: cross-tenant access attempts for every tenant-owned resource (via API
  and directly against RLS), proof that API keys never appear in responses or logs, and rejection
  of client-supplied user/tenant IDs.
- Automated tests MUST NOT call real AI providers or spend customer/developer money; providers
  MUST be mocked or faked at the adapter interface. Optional live-provider smoke tests MUST be
  opt-in and excluded from CI by default.
- Tests MUST be deterministic and runnable locally with a single documented command.
- Backend service and domain modules MUST maintain at least 80% line coverage; security-critical
  modules (auth, tenant scoping, credential handling) MUST cover all branches.

**Rationale**: Isolation and credential guarantees are only real if they are continuously proven.

### VIII. Responsive, Accessible & Bilingual UI

- All UI MUST be responsive and mobile-first, working from 360 px wide phones to desktop.
- All UI MUST meet WCAG 2.2 Level AA: semantic HTML, full keyboard operability, visible focus,
  sufficient contrast, labelled form controls, and meaningful alt text for images.
- The application MUST fully support Arabic (RTL) and English (LTR): correct `dir`/`lang`
  attributes, Tailwind logical properties (`ms-`/`me-`/`ps-`/`pe-`, `start`/`end`) instead of
  left/right, mirrored directional icons, and fonts with proper Arabic glyph support.
- User-facing strings MUST come from translation resources; hardcoded UI copy is forbidden.
  Dates and numbers MUST be locale-formatted.
- Interface language and generated-content language are independent settings; generated captions
  and titles MUST render in the correct direction regardless of interface language.
- Every async view MUST provide loading, empty and error states.
- Automated accessibility checks (e.g., axe) MUST run in component or E2E tests.

**Rationale**: The target audience is bilingual Arabic/English and largely mobile; accessibility
and RTL correctness are core quality, not polish.

### IX. Error Handling & Observability

- Errors MUST be handled explicitly at boundaries; unhandled exceptions MUST be converted to the
  standard error envelope without stack traces or internal details reaching the client.
- AI provider failures MUST be mapped to a typed error taxonomy with actionable user messages
  (e.g., invalid key, insufficient quota/billing, rate limited, content policy refusal, timeout,
  provider unavailable).
- Logging MUST be structured (JSON) with a per-request correlation ID propagated from frontend to
  backend, and MUST include the acting user ID but NEVER secrets, tokens or API keys. Prompt and
  generated content MUST NOT be logged at default log levels.
- Every generation attempt MUST record its status, provider, capability (text/image), duration and
  error code (if any) in the brand's generation history.
- The backend MUST expose health/readiness endpoints. Metrics for request latency, error rates and
  provider call outcomes MUST be emitted.
- Observability MUST work locally (console output) with no external service required; any external
  sink (error tracking, log aggregation) MUST be configured via environment variables.
- Platform-administrator actions MUST be audit-logged.

**Rationale**: Users need to know why a generation failed with their own key; operators need to
diagnose issues without ever seeing secrets.

### X. Performance & Scalability

- The backend MUST be stateless so it can scale horizontally; no in-process session state.
- AI provider calls MUST use async I/O with explicit timeouts and bounded retries with backoff for
  transient errors only (never retry auth, quota or content-policy errors).
- Long-running generation (especially images) MUST NOT block the UI or exceed HTTP timeouts; the
  plan MUST define a progress/status mechanism.
- Generated and uploaded images MUST be stored in Supabase Storage, never as blobs in PostgreSQL,
  and delivered optimized (e.g., `next/image`, appropriate formats and sizes).
- Queries MUST be indexed on tenant-scoping and lookup columns (e.g., `owner_id`, `brand_id`,
  `created_at`) and MUST avoid N+1 patterns.
- Per-user rate limiting MUST protect the platform and prevent accidental cost spikes on customer
  keys.
- Performance budgets: non-generation API endpoints p95 ≤ 500 ms under expected load; key pages
  LCP ≤ 2.5 s and CLS ≤ 0.1 on a mid-range mobile device. Plans MAY tighten, never loosen, these
  without amendment.

**Rationale**: Efficient use of customer keys and responsive UX matter more than raw scale in the
MVP, but the design must not block future growth.

## Product Scope, Domain Rules & Technical Constraints

### Technology Stack

- Repository: single monolithic Git repository containing frontend, backend, Supabase migrations,
  configuration and documentation.
- Frontend: Next.js 14.x (App Router), TypeScript, Tailwind CSS, shadcn/ui.
- Backend: Python with FastAPI and Pydantic.
- Platform: Supabase Auth, PostgreSQL, Vault and Storage.
- AI providers: Google Gemini and OpenAI, via customer-supplied keys only.
- Changing any stack item above requires a constitution amendment.

### Local-First Development

- The entire stack MUST run locally using the Supabase CLI local stack (Auth, PostgreSQL, Vault,
  Storage) plus the local frontend and backend, with documented one-command setup per part.
- Deployment MUST NOT be a prerequisite for development, testing or demonstrating features.
  Local development MUST work with mocked AI providers and no external accounts.
- All deployment-specific values (URLs, origins, redirect URLs, bucket names, project refs) MUST
  come from environment variables. Hardcoded hostnames are forbidden.
- Each app MUST ship a committed `.env.example` listing every variable with safe placeholder
  values; real `.env` files MUST be git-ignored.
- Database seed data for local development MUST be scripted and contain no real customer data or
  keys.

### Domain Model & Business Rules

- A customer user owns zero or more Brands. Each Brand belongs to exactly one owner.
- Each Brand has its own Brand Kit (brand identity inputs used for generation) and its own
  generation history. Brand Kits and history MUST NOT be shared between brands.
- AI provider credentials belong to the user and are shared across all of that user's brands.
- The only customer workspace role is Owner. Team members, invitations and shared workspaces are
  out of scope for the MVP and MUST NOT be partially implemented.
- Platform administration is a separate concern: a distinct role/claim, a separate surface, and
  separate authorization rules. Customer authorization paths MUST NOT grant admin capabilities, and
  admin capabilities MUST be audited and least-privilege.
- Customers pay AI providers directly. The MVP MUST NOT include subscriptions, billing, payments
  or payment-provider integrations.

### Generation Rules

- A complete post consists of an image, a caption and a title, generated in the context of a
  specific Brand and its Brand Kit.
- Supported target platforms: Instagram, Facebook, LinkedIn and X.
- Platform rules (supported image dimensions/aspect ratios, caption length limits, hashtag
  conventions) MUST be defined in a single platform registry used by both backend and frontend;
  duplicated per-feature constants are forbidden. Concrete values are defined in the relevant spec.
- Supported content languages: Arabic and English, selectable per generation.
- Text generation and image generation are separate capabilities: each MAY use a different
  configured provider, and each MUST be invokable, failable and retryable independently.
- Users MUST be able to edit generated titles, captions and images and save the results; saved
  content MUST persist in the brand's history and remain owner-scoped.
- The product MUST NOT publish to social networks in the MVP unless added by a spec and amendment
  to this section.

## Development Workflow & Quality Gates

### Phase Discipline

- Work follows the Spec Kit flow: `/speckit-specify` → `/speckit-clarify` → `/speckit-plan` →
  `/speckit-tasks` → `/speckit-analyze` → `/speckit-implement`.
- No application code may be written during specification, clarification, planning or task
  generation. Those phases produce only documents (specs, plans, research, data models, contracts,
  task lists).
- Every plan MUST complete the Constitution Check gate before research and again after design.
  Violations MUST be resolved or recorded in Complexity Tracking with justification; violations of
  Principles I–III cannot be justified and require a design change.

### Technical Decision Rules

- Prefer the simplest solution that satisfies this constitution; YAGNI applies.
- Prefer mature, well-maintained, widely adopted libraries and built-in capabilities of the chosen
  stack (Supabase, FastAPI, Next.js) over new infrastructure.
- Any new runtime dependency MUST be justified in the plan (purpose, maintenance status, license,
  security posture, bundle/runtime impact).
- Significant or hard-to-reverse decisions (data model shape, auth flow, async job strategy,
  provider abstraction) MUST be recorded as Architecture Decision Records in `docs/adr/`.
- No new deployable service, queue system or datastore may be added without an ADR and Complexity
  Tracking justification.

### Testing Gates

- A pull request MUST NOT be merged unless CI passes: lint, format check, type check, unit tests,
  integration tests (including RLS and cross-tenant tests), migrations applying cleanly from
  scratch, frontend build, and dependency vulnerability scan.
- E2E tests for critical journeys MUST pass before any release to `main`.

### Documentation Requirements

- The root `README.md` MUST document prerequisites, local setup, environment variables, how to run
  each app, and how to run tests; it MUST stay accurate with every change that affects them.
- `.env.example` files, OpenAPI descriptions, ADRs and migration notes MUST be updated in the same
  pull request as the change that requires them.
- Feature specs, plans and task lists live under `specs/` and MUST be kept consistent with the
  implemented behavior.

### Code Review

- All changes reach `develop` through pull requests from feature branches; `main` receives only
  release merges from `develop`. Direct pushes to `develop` or `main` are forbidden.
- Every pull request MUST be reviewed before merge and MUST stay focused on one concern.
- Commit messages MUST follow Conventional Commits (e.g., `feat:`, `fix:`, `docs:`).
- Reviewers MUST verify, at minimum:
  1. Authorization derives only from the verified token; no client-supplied user/tenant IDs used.
  2. Every new table has RLS and owner-scoped policies; every query is owner-scoped.
  3. No secrets or API keys are exposed in responses, logs, client bundles or fixtures.
  4. Inputs are validated with Pydantic; the OpenAPI contract and generated client are updated.
  5. Required tests exist, including cross-tenant tests for new resources.
  6. UI is responsive, accessible and correct in both Arabic (RTL) and English (LTR).
  7. Errors use the standard envelope; logging is structured and redacted.
  8. No hardcoded URLs; new env vars are in `.env.example`; docs are updated.
- Changes touching authentication, authorization, RLS, Storage policies, Vault or credential
  handling MUST be labelled security-sensitive and receive a dedicated security review.

## Governance

- This constitution supersedes all other practices, conventions and guidance in this repository.
  Agent guidance files (e.g., `CLAUDE.md`) and templates MUST NOT contradict it.
- Amendments MUST be made by pull request that edits this file, explains the change and its
  impact on existing specs, plans and code, and includes a migration plan when existing work
  becomes non-compliant.
- Versioning follows semantic versioning: MAJOR for removing or redefining principles or
  governance rules in a backward-incompatible way; MINOR for adding a principle or section or
  materially expanding guidance; PATCH for clarifications and wording fixes.
- Compliance is verified at three points: the Constitution Check in every plan, `/speckit-analyze`
  before implementation, and every pull request review.
- Non-compliant work MUST NOT be merged. Principles I, II and III are non-negotiable and can be
  changed only by MAJOR amendment.
- The constitution MUST be reviewed at each major milestone (at minimum before the MVP release).

**Version**: 1.0.0 | **Ratified**: 2026-12-31 | **Last Amended**: 2026-12-31
