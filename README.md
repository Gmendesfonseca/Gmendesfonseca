## Hi, I'm Gabriel 👋

Squad lead and full stack engineer at [InCicle](https://www.incicle.com/), a multi-tenant SaaS for people and organizational management.

- 🧩 Built the platform shell and the first micro frontend, and migrated the frontend apps to Vite
- 📦 Created the internal kernel and build packages our micro frontends run on
- 🎨 Created an icon package served from a CDN, so frontend bundles ship no SVG bytes
- 🔐 Work on granular permissions and tenant isolation for sensitive HR data
- 🌍 Open source contributor to [module-federation/vite](https://github.com/module-federation/vite/pulls?q=is%3Apr+author%3AGmendesfonseca+is%3Amerged)
- 🤖 Ship with AI agents, backed by verification gates that can actually fail

The InCicle work above lives in private repositories; the public evidence is the open source PRs and the projects below.

**Flagship: [Seleto](https://github.com/Gmendesfonseca/seleto-backend)**, a recruitment platform where a candidate status change becomes an email and a live screen update through an outbox, SQS and an Elixir service, plus a Rails gig marketplace with escrow funded by signed webhooks. To run the demo, clone seleto-backend and run `docker compose -f compose.demo.yaml up -d --build` ([details](https://github.com/Gmendesfonseca/seleto-backend#reviewer-tour)).

### Open source

27 merged PRs in **module-federation/vite**, covering SSR, HMR, dev manifest and shared-dependency fixes, plus refactors that removed global state from the plugin.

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
  - match scorer also ported to Rust (napi-rs) behind a flag and proven identical on 12,000 generated inputs: Rust scores 6x to 12x faster, but called from Node it is slower, because handing objects across the boundary costs more than the scoring and the recompute is SQL-bound, so TypeScript stays the default ([ADR 0007](https://github.com/Gmendesfonseca/seleto-backend/blob/main/docs/adr/0007-rust-batch-scorer.md), [results](https://github.com/Gmendesfonseca/seleto-backend/blob/main/perf/results/rust-scorer.md))
  - multi-tenant security: a threat model, an IDOR test suite and per-user rate limiting. Tenant isolation is not complete: the known gaps are listed in the [backend README](https://github.com/Gmendesfonseca/seleto-backend#known-gaps)
  - CI on main: unit and e2e tests, `terraform test` and the compose demo with smoke checks (test counts are in each run's job summary on the [Actions page](https://github.com/Gmendesfonseca/seleto-backend/actions/workflows/ci.yml))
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
  MKT["seleto-marketplace<br/>Rails gigs and escrow"] -.->|verifies Seleto token| API
  MKT -->|fund escrow| PSP["fake PSP"]
  PSP -->|signed webhook| MKT
  MKT -->|"escrow.funded / released, outbox"| LQ["SQS<br/>ledger queue"]
  LQ --> LED["seleto-ledger<br/>Go, double-entry"]
  LED --> LPG[("Postgres<br/>entries sum to zero")]
  API -.->|one trace| Jaeger["Jaeger"]
  EX -.-> Jaeger
```

- **[seleto-notifications](https://github.com/Gmendesfonseca/seleto-notifications)**: Elixir/Phoenix/Broadway service that consumes Seleto's outbox events from SQS, emails candidates idempotently and broadcasts live application status over Phoenix Channels.
- **[seleto-marketplace](https://github.com/Gmendesfonseca/seleto-marketplace)**: Rails gig marketplace on Seleto: a company posts a gig, a candidate bids, the company accepts, and the escrow is funded by signed, deduplicated webhooks from a fake payment provider. It trusts Seleto's access tokens and runs in the same one-command demo. Escrow funding and release are written to an outbox and relayed to SQS for the ledger; paying out to a bank is not built.
- **[seleto-ledger](https://github.com/Gmendesfonseca/seleto-ledger)**: Go double-entry ledger that consumes the marketplace's `escrow.funded` and `escrow.released` events from SQS (Floci locally), dedupes by `eventId` and keeps append-only entries that must sum to zero, enforced by Postgres.
- **[seleto-platform](https://github.com/Gmendesfonseca/seleto-platform)**: local GitOps for Seleto on a kind cluster: one Helm chart per service, an Argo CD app-of-apps syncing from GitHub, and an OpenTelemetry Collector sending to Loki, Tempo and Prometheus, read in Grafana dashboards.
- **[seleto-mfe](https://github.com/Gmendesfonseca/seleto-mfe)**: Module Federation across bundlers, with a Vite host loading Seleto's candidate ranking from an Rsbuild remote and the gig marketplace from a Vite remote, all sharing one sign-in.
- **[repo-hygiene](https://github.com/Gmendesfonseca/repo-hygiene)**: Rust CLI that checks whether a repo is ready to go public: README, license, gitignore, leaked secrets and GitHub metadata. It can also audit every public repo of an account through the GitHub API.
- **[NestJS-gRPC](https://github.com/Gmendesfonseca/NestJS-gRPC)**: NestJS microservices in an Nx monorepo talking over gRPC.

### Stack

TypeScript · React · Vite · Rsbuild · Module Federation · Vitest · NestJS · AdonisJS · Go · Elixir · Phoenix · Ruby on Rails · Rust · PostgreSQL · SQS · OpenTelemetry · Terraform · Kubernetes · Helm · Argo CD

### Education

🎓 ADS (Systems Analysis and Development) at Fatec Cruzeiro

<p>
<a href="https://www.linkedin.com/in/gabriel-mendes-fonseca"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-blue?style=flat-square&logo=linkedin"></a>
<a href="https://www.instagram.com/gmendes_fonseca/"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-blue?style=flat-square&logo=instagram"></a>
</p>
