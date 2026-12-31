# Work History

What I have worked on at [Dutchie](https://dutchie.com) since joining in May 2025, month by month.

Internal project names are left out. Each system is described by what it does.

## Summary

I started as a backend engineer on the brand and catalog side of the e-commerce platform, moved to pricing and discounts, and then moved into internal AI tooling and platform infrastructure, where I work now. The internal tooling began as an agent-native project management tool, continued inside a suite of internal business apps, and that suite then became the internal application platform.

| Period | Focus |
| --- | --- |
| May 2025 – Jan 2026 | Brand and catalog: product matching, brand analytics, and a bulk CSV catalog import/export system |
| Jan 2026 – Apr 2026 | Pricing and discounts across the e-commerce backend, the point-of-sale backend and the back-office UI |
| Feb 2026 – Mar 2026 | Agent-native project management tooling: planning and coding agents wired into an issue tracker |
| Mar 2026 – present | Central authentication and credential platform for internal services and AI agents |
| Apr 2026 – present | Hosted AI development environments |
| May 2026 – Sep 2026 | Other AI platform services: agent runner, static-site publishing, AI cost attribution |
| Jun 2026 – Aug 2026 | Internal business app suite, where the project management tooling continued as a feedback triage and agent dispatch workbench |
| Sep 2026 – present | Internal application platform that grew out of that suite: SDKs, control plane, deployment pipeline, and about 20 business apps |
| Throughout | Infrastructure: EKS clusters, Argo CD configuration, and Pulumi stacks for AWS resources |

### How the work is delivered

Through early 2026 I wrote and shipped changes by hand, at around 10 to 30 pull requests a month. From spring 2026 most of my work has been delivered through agent pipelines that I design and run: I write the spec and converge it through review, agents build in small chunks in isolated environments, independent reviewer models check each change until no comments remain, and nothing merges automatically. By late 2026 that was producing over a thousand merged pull requests a month across a few dozen repositories.

## 2025

### May 2025

Joined the brand and catalog team, working on the Ruby on Rails e-commerce backend.

- Compiled and validated the first synonym set used to match retailer products against the canonical product library.
- Cleaned up local development environment setup for the team.

### June 2025

- Added synonym support to the OpenSearch index behind product-library matching, so that differently worded product names resolve to the same library entry.
- Removed finished feature flags and their dead branches from the matching and data-loading paths.
- Set up my development environment in the data warehouse (Snowflake) in preparation for analytics work.

### July 2025

Brand analytics, from the warehouse to the API.

- Wrote dbt models for brand inventory insights, retailer overviews by region, and 30-day gross merchandise value per brand.
- Built the backend APIs that serve them to the brand portal: an overview key-metrics endpoint, retailer summaries by region, and a searchable retailer summary.
- Surfaced warehouse-derived insights in brand search results.
- Removed about 500 lines of unused controller code and another stale feature flag.

### August 2025

- Added support for reading warehouse views from the e-commerce backend.
- Shipped synonym-based library matching against live data, replacing the earlier matching code (roughly 1,200 lines added, 2,700 removed).
- Moved global catalog search onto the shared search abstraction instead of calling the search engine directly.
- Fixed data-quality problems in the brand analytics models, including one model that was dropping more than half of inventory records.
- Made small updates to internal support tools.

### September 2025

Start of the bulk catalog tooling for brands.

- Built a new image-processing pipeline for catalog images to replace the older copy-to-storage logic.
- Added the upload history endpoint, the first piece of the CSV catalog import system, and designed the import workers.
- Updated the identity lookup endpoint in both the point-of-sale backend and the e-commerce backend as part of a migration between the two.
- Restricted category selection by US state in the catalog UI.
- Fixed an ad-tech export configuration for the non-production environments.

### October 2025

Built most of the CSV catalog import and export system.

- Import: background workers that create and process uploads, a CSV template structure, rename support, and export of failed rows so users can correct and re-upload them.
- Export: the export data structure, list endpoint and download endpoint.
- History: combined history and overview into one endpoint with sorting and filtering.
- Deployed dedicated background-worker pools for imports and image processing through Argo CD.

### November 2025

Took the catalog import/export system to production.

- Provisioned the storage buckets and IAM access for catalog files with Pulumi, across development, staging and production.
- Added the CSV upload endpoint, upsert behaviour, and clearer error handling for bad rows.
- Tightened authorisation: separate rules for brand users and super admins, and brand-access validation inside the import and image workers.
- Fixed row-processing and export bugs found during rollout.
- Prototyped an in-app AI chat assistant for the back-office UI.

### December 2025

- Normalised import error messages so the same problem always reads the same way.
- Extended row parsing to pull out product images and potency values.
- Added admin-initiated imports and exports, per-user filtering of import history, and a brand users list with authorisation.
- Worked in the back-office React app: brand-aware catalog filtering and the import guide.

## 2026

### January 2026

Finished the catalog work and moved to pricing and discounts.

- Added processing state and refresh to the import history view, admin export filtering, and cross-origin rules for the catalog buckets.
- Started on the pricing and discounts team by refactoring the pipeline that syncs discounts between the point-of-sale system and the e-commerce menu: simpler operations, better error handling, and removal of old feature flags.

### February 2026

Pricing and discounts across three codebases.

- Shipped order-type restrictions for discounts end to end: the point-of-sale backend (C#), the e-commerce backend (Rails), and the discount wizard in the back-office UI.
- Shipped redemption limits for discounts across the point-of-sale backend and the back-office UI.
- Raised test coverage on pricing code, including taking the pre-order service from under 2% to 100%, and rewrote the cart price calculation specs.
- Fixed discount formatting for tax-inclusive pricing and a price-floor bug in out-the-door pricing.
- On the side: extended the shared GitHub Actions used for AI-assisted pull requests, prototyped a router for Model Context Protocol servers, and made my first contributions to an internal agent-native project management tool.

### March 2026

Agent-native project management tooling, alongside pricing work.

- Worked on an internal issue tracker built around AI agents (TypeScript, React, Postgres, real-time sync).
- Built the planning agent to its 1.0: it writes plan files, asks the user questions interactively, and resumes sessions.
- Added agent sessions and chat persistence to the tracker, and moved agent sessions from a relay service to pods managed directly on Kubernetes.
- Reworked the Go service that relays agent sessions over WebSockets.
- Built an evaluation framework for the planning agent, with batch runs and LLM personas answering its questions.
- Set up versioning and release workflows for the planning and coding agents, and made the coding agent clean up after failed runs.
- Pricing: refactored how redemption limits are stored and counted, fixed a discount over-application bug, and laid the groundwork for AI-generated discounts in the back-office UI.
- Provisioned the first AWS resources (container registry, database, cache, IAM roles, encryption keys) for a new authentication service.

### April 2026

Started the authentication and credential platform.

- Built the first version of a central auth service in Go: single sign-on login, signed tokens that any service can verify, API keys, and an encrypted vault for per-user third-party OAuth tokens.
- Moved token signing and secret encryption onto AWS KMS, with an admin key-rotation flow.
- Added roles, directory group sync, service environments and access policies, plus an admin UI.
- Wrote the TypeScript SDK and integrated the first consuming service.
- Deployed it through Argo CD onto new EKS clusters, with Aurora PostgreSQL, serverless Valkey, IAM roles for service accounts, and cross-account OIDC providers, all in Pulumi.
- Finished my pricing work: hardened discount write paths against duplicates, made the newer discount update path the default, and fixed a loyalty rewards display bug.
- Carried out a security review of the isolation model in the company's hosted AI development environments.

### May 2026

The auth platform matured and three more platform services started.

- Auth platform: migrated the API to a typed, OpenAPI-first framework, tightened the database schema, added consent and audit handling, and released a backend-for-frontend session flow in the SDK.
- Agent runner: contributed to a hosted platform for running persistent agents and reusable flows on Temporal. Overhauled its CI, seeded its unit, contract and integration tests, added LLM observability, and deployed it to the cluster.
- Static-site publishing: built a Go service that hosts internally published sites behind company login, with per-user pages and a discovery hub.
- Hosted AI dev environments: added preview URLs for ad-hoc ports and a usage page with spend charts and model breakdowns.
- Infrastructure: stood up Temporal on the cluster and added IAM, OpenSearch and database stacks for the new services.

### June 2026

- Auth platform: ran a security audit and fixed its findings, added over 100 end-to-end tests, and overhauled the documentation.
- Agent runner: routed agent traffic through an egress proxy and gave agents a full development environment with an exec channel into it.
- Business app suite: started contributing to a monorepo of about 25 internal go-to-market and R&D apps. Added a shared API layer, unified two app shells into one permission-aware shell, and enriched structured logging.
- Project management tooling, continued: inside that suite, built a workbench that clusters and enriches incoming product feedback and records a decision on each item, with about 90% test coverage.
- Static-site publishing: added threaded comments pinned to page elements, reactions, and audit logging of every user action.
- AI cost attribution: worked on a gateway that ties every AI inference to a person and a project. Added authentication, API keys and inference tagging, and upstreamed two cost-tracking fixes to LiteLLM.
- Infrastructure: moved services to per-app namespaces, locked down pod identity, and added overprovisioning so agent pods start quickly.

### July 2026

- Auth platform: redesigned API keys, put full user identity on every token, consolidated workload identity into service tokens, added circuit breakers around third-party OAuth providers, and wrote a stateful fuzzer that checks security invariants.
- Cluster infrastructure: deployed runtime threat detection, a service mesh with multi-cluster discovery, and OpenTelemetry tracing. Moved the agent node pool to ARM instances.
- Agent runner: added an encrypted command channel with per-run keys and fixed structured-output schema handling across model providers.
- Hosted AI dev environments: added a real headed browser that agents can drive and users can watch, and traced sub-agent spend.
- Feedback workbench: added embeddings, detail views, and links from feedback items to the related support tickets.

### August 2026

- Auth platform: designed identity for agent workers, where a parent service mints narrowly scoped credentials on behalf of a specific user. Made refresh-token handling atomic, shipped SDKs in TypeScript, Go and Python, and added distributed tracing.
- Hosted AI dev environments: migrated login to the central auth platform and synced the GitHub organisation roster into the user directory.
- Feedback workbench: closed the loop from feedback to code. An item can now have a plan generated for it and be assigned to an agent in the hosted dev environments, with status reported back and circuit breakers around the downstream calls.
- Business app suite: consolidated shared libraries, retired unused apps, and built a shared data-warehouse layer with a timed rebuild drill to prove its recovery objectives.
- Static-site publishing: split content onto a separate origin with signed access tokens, and added a versioned publish API, service principals, team spaces, slide-deck content, and an embed SDK.

### September 2026

Started the internal application platform.

- Began rebuilding the business app suite as a platform that hosts independently owned apps: app SDKs, per-app manifests and contracts, a control plane, a compiler from manifests to Argo CD resources, a GitOps deploy pipeline, and identity, audit and notification services.
- Built a shared Pulumi component library (S3, RDS, ElastiCache, SQS, ECR, IAM, Lambda, KMS) with validated contracts and a release pipeline with beta and stable channels.
- Extracted the first two apps from the monorepo into their own repositories on the platform.
- Auth platform: added fine-grained authorisation, hardened the SDKs (deadlines, bounded caches), redesigned session custody, and completed a production database cutover.
- Built my own agent pipeline harness: separate planning, build and review phases, parallel adversarial review until no comments remain, and telemetry on review outcomes.

### October 2026

- Application platform: built org-chart-based identity, an app scaffold with an update path, zero-touch app registration, a secrets broker, a browser-state SDK, and rollout verification. Wired control-plane monitors to on-call paging.
- App fleet: extracted about a dozen more apps, including a full port of the customer implementation and delivery app, with a data copy from the legacy database to its own.
- Auth platform: ran a second, broader security audit and worked through its findings.
- Hosted AI dev environments: moved resource ownership onto central identity IDs and extended the editor for persistent agents.

### November 2026

- Application platform: built the shared bootstrap every app starts from, the app contract, an eventing backbone, and local development environments. Moved schema ownership out to the apps.
- App fleet: began production rollouts, with about 20 apps now on the platform. Rolled out monitoring and dashboards across the fleet, ran coordinated dependency upgrades, and added supply-chain controls on package installs.
- Customer implementation app: cut the fan-out of its heaviest report by an order of magnitude and added inline editing.
- Auth platform: hardened the write path for fine-grained authorisation, with per-tenant scoping and an audited path for privileged writes.

### December 2026

- Hosted AI dev environments: building the next generation, where each agent runs as a durable actor in a sandboxed runtime. Added archived chat history that can be read without waking the agent, shared routing, and autoscaling for the sandboxed worker pool.
- CI test service: started a service that splits test suites into balanced shards from recent timings and selects only the tests a change can affect. It is deployed, and the auth platform's Go tests already run through it. Onboarding other repositories is still in progress.
- AI evaluation: started a small evaluation system for AI systems, first used to score adversarial code review.
- Application platform: added a shared cache tier and an event bus tier, removed dead code, and tuned infrastructure.
- Auth platform: added agent identities with delegated authority, and continued credential and session fixes.
- App fleet: scaled the implementation app's batch operations to 10,000 projects, and added Slack integration and an in-app AI assistant.

## Current work

- Primary author and owner of the central authentication and credential platform used by internal services and AI agents.
- Largest contributor to the internal application platform and the fleet of business apps that run on it.
- Building the next generation of hosted AI development environments and the CI test service.
- Ongoing infrastructure work across EKS, Argo CD and Pulumi.
