# Tech Stack 

## Tech Stack Overview
Concise snapshot of current agreed technical direction for Mythic Night Planner.

| Area | Decision (Current) | Notes / Rationale |
|------|--------------------|-------------------|
| Backend Framework | .NET 9 (STS) | Fast adoption of latest features. Revisit LTS (.NET 8/10) before long-term production hardening. |
| Architecture Style | Simple layered (API -> Data) | Keeps initial velocity high; abstractions added only when needed. |
| Real-time | SignalR/WebSockets (planned) | Needed for live updates (presence, event changes). Implementation deferred until first real-time use case. |
| ORM | Entity Framework Core | Productivity + migrations. |
| DB | Azure SQL Database | Relational consistency + managed PaaS. |
| Auth | None initially | Prototype phase. Placeholder security gate may be added. Must decide before external exposure. |
| Authorization | Undecided | Follows auth decision (roles vs claims). |
| Frontend | React + Vite | Fast dev + modern toolchain. |
| State Management | React Query | Manages server state; local UI state kept minimal. |
| Styling | Tailwind CSS | Utility-first; enforce conventions to prevent class sprawl. |
| Hosting (Frontend) | Azure App Service (serving static build) | Simple initial deployment. May later switch to Azure Static Web Apps or Storage+CDN. |
| Hosting (Backend) | Azure App Service | Single instance initially; scale out later. |
| Deployment | GitHub Actions (trunk-based) | Fast iteration; add gates as complexity grows. |
| API Versioning | None initially | Introduce v1 before public consumers to avoid breaking change friction. |
| Logging | Serilog + App Insights | Structured logging baseline. |
| Tracing | None initially | Add OpenTelemetry before multi-instance scale. |
| Caching | None | Low concurrency (<50). Reassess with performance metrics. |
| Secrets | GitHub Actions Secrets | Short-term only. Plan Key Vault adoption milestone. |
| Infra Provisioning | Manual (Portal) | Temporary. IaC folder placeholder to be added. |
| Test Strategy | Minimal (backend & frontend) | Expand incrementally (unit -> integration -> E2E). |
| Release Pattern | Direct deploy to prod | Add staging slot / blue-green before wider release. |
| Backups & Retention | Not yet decided | Relying on Azure defaults short-term. |

---

## 1. Backend
**Projects (planned / existing):**
```
/backend
  /mythicnightplanner.api      # ASP.NET Core host: controllers, (future) SignalR hubs
  /mythicnightplanner.data     # EF Core DbContext, entity configurations, migrations
  # /mythicnightplanner.domain # (Optional future) domain abstractions if complexity increases
```
**Key Points**
* Target: .NET 9 (monitor release cadence and STS support timeline).
* Layered approach: Controllers -> Application/Service logic (inline initially) -> Data (EF repositories / DbContext).
* Validation: Introduce FluentValidation once input complexity rises.
* API Documentation: Swashbuckle/Swagger from day one (enables future client generation via NSwag if needed).
* Real-time: SignalR hub for live event/session updates (deferred until feature FRD defines use case specifics).

## 2. Data & Persistence
* ORM: EF Core with code-first migrations.
* Migrations: Execution workflow still open (see Open Decisions). For now: manual CLI execution in dev; pipeline step planned later.
* Initial seeds: Dev-only seed data toggle (environment check) to accelerate UI prototyping.
* Performance: Add indexes iteratively based on query plans (capture slow SQL via App Insights dependency telemetry).
* Future concerns: Partitioning/sharding unlikely early; vertical scaling of SQL tier sufficient for prototype.

## 3. Frontend
**Structure (proposed):**
```
/frontend
  /src
    /api        # Typed fetch wrappers + React Query hooks
    /components # Reusable UI components
    /pages      # Route-level components
    /state      # Local context providers (minimal)
    /styles     # Tailwind config / design tokens
    /config     # Environment configuration utilities
  /tests        # Vitest + React Testing Library
```
**Key Points**
* Build: Vite for fast HMR.
* Styling: Tailwind; establish design tokens (colors, spacing, typography) early to avoid divergence.
* State: React Query for server cache; avoid global stores unless a clear shared complex state emerges.
* Forms: Consider adding React Hook Form when first complex form appears (not mandated yet).
* Environment Variables: Build-time `VITE_` prefixed; runtime overrides not supported initially.

## 4. DevOps & CI/CD
* Strategy: Trunk-based (short-lived feature branches, small PRs, mandatory review).
* Pipeline (initial minimal stages):
  1. Backend build & restore
  2. Frontend build (type check if TS adopted later)
  3. Unit tests (placeholder until added)
  4. Publish artifacts (API zip, frontend dist)
  5. Deploy to production App Services
* Near-term Enhancements:
  * Add lint (ESLint) + formatting (Prettier) checks.
  * Add Dependabot for dependency updates.
  * Introduce CodeQL (security scanning) once auth/data sensitivity increases.
* Environment Strategy: Single prod environment now; staging slot recommended before first external beta.

## 5. Infrastructure & Security
* Manual provisioning: Azure Portal for App Service + SQL Database initial setup.
* Planned evolution: Introduce Infrastructure as Code (Bicep or Terraform) after first stabilized prototype (Open Decision: tool choice timing).
* Secrets: Stored in GitHub Actions secrets; migration path to Azure Key Vault with managed identity.
* Network: Public endpoints; no VNet integration initially.
* Security Hardening (minimum roadmap):
  * Enforce HTTPS + HSTS.
  * Add basic rate limiting middleware before public exposure.
  * Security headers (Content-Security-Policy, X-Content-Type-Options, X-Frame-Options) via middleware.

## 6. Observability
* Logging: Serilog with console + Application Insights sink (structured properties: correlationId, requestPath, statusCode, durationMs).
* Tracing: Deferred (OpenTelemetry instrumentation added before scale-out).
* Metrics: Rely on App Insights standard metrics (CPU, requests, failures) initially; create custom events for critical domain actions later (e.g., "EventCreated").
* Alerting (future): Error rate threshold, failed requests %, DTU utilization for SQL.

## 7. Caching & Performance
* Baseline: No cache layer; rely on SQL + small user load.
* Potential additions:
  * In-memory cache (IMemoryCache) for static reference data.
  * Redis (Azure Cache) required only if: SignalR scale-out OR cross-instance cache coherence becomes necessary.

## 8. Testing Strategy (Current Minimal)
* Backend: Placeholder test project; unit tests prioritized for core service methods once they exist.
* Integration: Add WebApplicationFactory-based tests once first API endpoints stabilize.
* Frontend: Minimal tests (critical components only) using Vitest + React Testing Library.
* E2E: Defer Playwright until primary user flows (e.g., create event, join event) are defined.
* Quality Gate: Initially only build success; evolve to require tests + lint before merge.

## 9. Open Decisions
1. EF Migration execution workflow (startup automation vs pipeline gating vs manual CLI).
2. Authentication provider (Azure AD / B2C / custom JWT) and onboarding timeline.
3. Authorization model (roles vs claims/policies).
4. API versioning adoption point (introduce v1 before first public API consumers).
5. Test coverage targets (define threshold or rely on qualitative review initially).
6. OpenTelemetry adoption timing.
7. SQL backup retention policy (default vs custom; define RPO/RTO objectives).
8. Infrastructure as Code tool & start milestone (Bicep vs Terraform).
9. Deployment safety (add staging slot + swap vs continue direct deploy short-term).

## 10. Risks & Mitigations
| Risk | Impact | Mitigation (Planned) |
|------|--------|----------------------|
| No auth initially | Unauthorized data access if exposed early | Restrict exposure; add temporary API key header; prioritize auth decision sprint |
| Missing versioning | Difficult evolution of endpoints | Add `v1` route segment before first external integration |
| Manual infra drift | Inconsistent environments | Introduce IaC skeleton + document manual steps now |
| Minimal tests | Regression risk | Add baseline unit tests with each new service method |
| Lack of tracing | Hard prod incident triage | Add OpenTelemetry before enabling multi-instance scaling |
| Direct deploy only | Production instability on bad releases | Introduce staging slot + health verification script |
| Secrets only in GitHub | Limited rotation / auditing | Migrate to Key Vault + managed identity milestone |

## 11. Immediate Next Steps
1. Add baseline Serilog + App Insights configuration to backend project skeleton.
2. Initialize EF Core DbContext + first migration (schema placeholder) and document manual apply process.
3. Create placeholder test projects (backend + frontend) wired into pipeline (even if containing a single passing test).
4. Draft auth decision proposal (pros/cons) for next planning session.
5. Add `infrastructure/README.md` describing future IaC plan.
6. Add GitHub Actions workflow enhancements: lint + format + dependency updates.

## 12. Notes
This document is intentionally lightweight and will evolve. Once key Open Decisions are resolved, a consolidated Architecture Reference (`docs/architecture.md`) will be introduced and this file may reduce to a summary pointing there.

---
Last updated: (auto) include date when pipeline automation is added.
