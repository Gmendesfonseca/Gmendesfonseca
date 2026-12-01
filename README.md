## Hi, I'm Gabriel 👋

Squad lead and full stack engineer at [InCicle](https://www.incicle.com/), a multi-tenant SaaS for people and organizational management.

- 🧩 Built the platform shell and the first micro frontend, and migrated the frontend apps to Vite
- 📦 Created the internal kernel and build packages our micro frontends run on
- 🎨 Created `@incicle/icons`, serving icons from a CDN so frontend bundles ship no SVG bytes
- 🔐 Work on granular permissions and tenant isolation for sensitive HR data
- 🌍 Open source contributor to [module-federation/vite](https://github.com/module-federation/vite/pulls?q=is%3Apr+author%3AGmendesfonseca+is%3Amerged)
- 🤖 Ship with AI agents, backed by verification gates that can actually fail

The InCicle work above lives in private repositories; the public evidence is the open source PRs and the projects below.

**Flagship: [Seleto](https://github.com/Gmendesfonseca/seleto-backend)**, a recruitment platform where a candidate status change becomes an email and a live screen update through an outbox, SQS and an Elixir service. To run the demo, clone seleto-backend and run `docker compose -f compose.demo.yaml up -d --build` ([details](https://github.com/Gmendesfonseca/seleto-backend#reviewer-tour)).

### Open source

25 merged PRs in **module-federation/vite**, covering SSR, HMR, dev manifest and shared-dependency fixes, plus refactors that removed global state from the plugin.

- [fix(ssr): keep a remote's server entry off the host's runtime instance](https://github.com/module-federation/vite/pull/1564)
- [fix(ssr): let a remote the app registers replace the configured entry](https://github.com/module-federation/vite/pull/1517)
- [fix(hmr): reset remote reconnect budget after a successful connection](https://github.com/module-federation/vite/pull/1483)
- [fix: materialize the automatic JSX runtime share on a warm dev cache](https://github.com/module-federation/vite/pull/1220)
- [fix: contain side effects of shared export detection](https://github.com/module-federation/vite/pull/1004)

Bugs I hit in real use become minimal public reproductions first, e.g. [mf-vite-repro-ssr-vm-concurrent-link](https://github.com/Gmendesfonseca/mf-vite-repro-ssr-vm-concurrent-link).

### Projects

- **[Seleto](https://github.com/Gmendesfonseca/seleto-backend)**: recruitment platform (ATS) built as my graduation project, now evolving in public, with every milestone logged as an ADR plus before/after numbers. Run the whole thing with one command: see the [demo section](https://github.com/Gmendesfonseca/seleto-backend#reviewer-tour) (needs Docker Compose v2).
  - NestJS API writes a transactional outbox; a relay publishes to SQS (emulated locally); the Elixir service consumes it idempotently, emails the candidate and pushes live status over Phoenix Channels to the ranking screen. One OpenTelemetry trace spans API, SQS and Elixir.
  - batched match recompute on requirement change: 31.4 s → 4.0 s (40,010 → 61 SQL statements) for 10,000 applicants ([results](https://github.com/Gmendesfonseca/seleto-backend/blob/main/perf/results/recompute.md))
  - multi-tenant security: a threat model, an IDOR test suite and per-user rate limiting. Tenant isolation is not complete: the known gaps are listed in the [backend README](https://github.com/Gmendesfonseca/seleto-backend#known-gaps-tracked-for-the-next-milestone)
  - CI on main: 259 unit and 650 e2e tests, `terraform test` and the compose demo with smoke checks ([run](https://github.com/Gmendesfonseca/seleto-backend/actions/runs/46699790274))
  - Terraform for ECS Fargate, RDS, ElastiCache and SQS, applied against a local AWS emulator

```mermaid
flowchart LR
  MFE["seleto-mfe<br/>ranking screen"] -->|HTTP| API["Seleto API<br/>NestJS"]
  API -->|"status change + outbox row, one transaction"| PG[("Postgres")]
  PG --> Relay["outbox relay"]
  Relay --> SQS["SQS"]
  SQS --> EX["seleto-notifications<br/>Elixir, Broadway"]
  EX --> Mail["Mailpit<br/>candidate email"]
  EX -->|Phoenix Channel| MFE
  API -.->|one trace| Jaeger["Jaeger"]
  EX -.-> Jaeger
```

- **[seleto-notifications](https://github.com/Gmendesfonseca/seleto-notifications)**: Elixir/Phoenix/Broadway service that consumes Seleto's outbox events from SQS, emails candidates idempotently and broadcasts live application status over Phoenix Channels.
- **[seleto-mfe](https://github.com/Gmendesfonseca/seleto-mfe)**: Module Federation across bundlers, with a Vite host loading Seleto's candidate ranking from an Rsbuild remote.
- **[repo-hygiene](https://github.com/Gmendesfonseca/repo-hygiene)**: Rust CLI that checks whether a repo is ready to go public: README, license, gitignore, leaked secrets and GitHub metadata.
- **[NestJS-gRPC](https://github.com/Gmendesfonseca/NestJS-gRPC)**: NestJS microservices in an Nx monorepo talking over gRPC.

### Stack

TypeScript · React · Vite · Rsbuild · Module Federation · Vitest · NestJS · AdonisJS · Elixir · Phoenix · PostgreSQL · SQS · OpenTelemetry · Terraform · Rust

### Education

🎓 ADS (Systems Analysis and Development) at Fatec Cruzeiro

<p>
<a href="https://www.linkedin.com/in/gabriel-mendes-fonseca"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-blue?style=flat-square&logo=linkedin"></a>
<a href="https://www.instagram.com/gmendes_fonseca/"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-blue?style=flat-square&logo=instagram"></a>
</p>
