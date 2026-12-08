# Multi-Cloud SaaS Architecture: High Availability and FinOps

[![leak-check](https://github.com/Marckxp/Multi-Cloud-SaaS-Architecture-High-Availability-FinOps/actions/workflows/leak-check.yml/badge.svg)](https://github.com/Marckxp/Multi-Cloud-SaaS-Architecture-High-Availability-FinOps/actions/workflows/leak-check.yml)
[![Quality gate](https://sonarcloud.io/api/project_badges/measure?project=Marckxp_Multi-Cloud-SaaS-Architecture-High-Availability-FinOps&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Marckxp_Multi-Cloud-SaaS-Architecture-High-Availability-FinOps)
[![License](https://img.shields.io/github/license/Marckxp/Multi-Cloud-SaaS-Architecture-High-Availability-FinOps)](LICENSE)

The reference architecture of an early-production SaaS that **runs at zero infrastructure cost** and **keeps working without a network**. It shows the real topology, the cost guardrails applied on each cloud, the architecture decisions with the reason for each one, and the testing strategy.

> **Note:** the business logic and the product live in a private repository. Everything here was extracted from verified facts of the real project (`facts/`), without account identifiers or business rules. No number on this page is a marketing estimate: each one has its measurement method next to it.

<!-- generated:updated:start -->
Facts as of 2026-12-08 (package v11).
<!-- generated:updated:end -->

## At a glance

<!-- generated:glance:start -->
| What | Value | How it was obtained |
|---|---|---|
| Architecture decisions recorded | 13 | One file per decision in [`docs/adr/`](docs/adr/), with context, decision, consequences and alternatives |
| Automated test cases | 3,978 | Sum of the 7 suites in [Quality](#quality) |
| first visit to the web app | 4.08 MB (brotli) | Measured in the browser: about 80 requests |
| repeat visit with the service worker | 7 KB | Measured in the browser |
| active users that fit in SWA Free | 7,800 MAU | 100 GB/month divided by the bandwidth per user |
| post-publish verification of production | 21 of 21 items | Script in a clean browser against the production web app: service worker in control, full cache and offline open, among others |
<!-- generated:glance:end -->

**Start here**

- [ADR 0003: zero-cost guardrails as code](docs/adr/0003-zero-cost-guardrails.md): how a misconfiguration is denied instead of billed.
- [ADR 0006: backend only with measured demand](docs/adr/0006-backend-on-demand.md): why there is no application server yet.
- [ADR 0009: production ships only by manual dispatch](docs/adr/0009-production-by-manual-dispatch-only.md): how a release reaches production.
- [All decisions](docs/adr/README.md), each with its alternatives considered.

## Topology

<!-- generated:diagram:start -->
```mermaid
flowchart LR
  user(["User"])
  subgraph c_client["Client"]
    core[".NET 10 (domain and data libraries)"]:::implemented
    native_app[".NET MAUI Blazor Hybrid (Android and Windows)"]:::implemented
    web_app["Blazor WebAssembly as a PWA, Tailwind CSS"]:::published
  end
  subgraph c_local_data["On-device data"]
    local_db["SQLite per profile, with migrations"]:::implemented
    outbox["Outbox pattern, written in the same transaction as the change"]:::implemented
    reference_data["Compressed read-only SQLite file, built offline from public datasets and downloaded by the client"]:::published
    file_backup["Versioned file export and import"]:::implemented
  end
  subgraph c_edge["Edge"]
    edge_cloudflare["Cloudflare Workers serving static assets (no script)"]:::published
    edge_azure["Azure Static Web Apps (Free)"]:::published
  end
  subgraph c_identity["Identity"]
    identity["Firebase Authentication through the REST API"]:::implemented
  end
  subgraph c_cloud_data["Cloud data"]
    firestore["Cloud Firestore with versioned rules and indexes"]:::published
  end
  subgraph c_compute["Compute"]
    minimal_server["Cloud Functions (production and beta)"]:::published
  end
  subgraph c_ci["CI"]
    arm_runner["GitHub Actions with a self-hosted runner on an Ampere A1 (ARM64) VM"]:::implemented
    vm_agent["Autonomous coding agent started on demand by a manual workflow on the same ARM runner"]:::in_test
  end
  subgraph c_operations["Operations"]
    emulators["Firebase Emulator Suite (Auth and Firestore)"]:::implemented
  end
  user --> native_app & web_app
  core --> local_db
  native_app --> core
  web_app --> core
  web_app --> edge_cloudflare
  web_app --> edge_azure
  local_db --> outbox
  outbox --> firestore
  classDef published fill:#1f883d,color:#fff,stroke:#116329
  classDef implemented fill:#2da44e,color:#fff,stroke:#1a7f37
  classDef in_test fill:#bf8700,color:#fff,stroke:#9a6700
  classDef evaluated fill:#0969da,color:#fff,stroke:#0550ae
  classDef planned fill:#f6f8fa,color:#24292f,stroke:#8c959f,stroke-dasharray:4 3
  classDef reserve fill:#fb8f44,color:#fff,stroke:#bc4c00
  classDef legacy fill:#6e7781,color:#fff,stroke:#57606a
```

Solid line: in use. Dashed: reserve, evaluated or planned.
<!-- generated:diagram:end -->

## How high availability is achieved here

There is no cluster to keep alive. Availability comes from three choices:

1. **Offline-first:** the app (native or Web) writes to a local database and works without a network. A cloud outage does not interrupt use. Changes wait in an outbox until they can be sent.
2. **A static edge with no request limit:** the Web app is a set of static files served by the Cloudflare edge. Azure Static Web Apps, already configured, is the beta environment and the production fallback.
3. **No application server of our own** until there is measured demand (see [ADR 0006](docs/adr/0006-backend-on-demand.md)).

## From problem to results

- **Problem.** A SaaS that must work on unreliable networks and cost nothing to run before it has revenue.
- **Constraints.** Pay-as-you-go accounts on several providers, two of which do not accept a spending cap, and free allowances that a provider can reduce.
- **Decisions.** The device holds the data and the cloud only syncs ([ADR 0001](docs/adr/0001-offline-first-no-server.md)). The web app is static files on an edge with no request charge ([ADR 0002](docs/adr/0002-static-hosting-on-cloudflare.md)). Each cloud gets a guardrail as code ([ADR 0003](docs/adr/0003-zero-cost-guardrails.md)). A server waits for measured demand ([ADR 0006](docs/adr/0006-backend-on-demand.md)). Every release is verified the way a client sees it ([ADR 0008](docs/adr/0008-post-publish-verification.md)) and production ships only by manual dispatch ([ADR 0009](docs/adr/0009-production-by-manual-dispatch-only.md)).
- **Results.** The numbers are in [At a glance](#at-a-glance) and in [Measurements](#measurements), each with how it was obtained. The production verification passes every item of its script.

## Components

<!-- generated:components:start -->
| Layer | Technology | Role | State |
|---|---|---|---|
| Client | .NET 10 (domain and data libraries) | Business rules and data access in a single codebase, shared by the native app and the web app | 🟢 implemented |
| Client | .NET MAUI Blazor Hybrid (Android and Windows) | Installed app; same Razor UI as the web app. The Android build goes to the store's internal test track from CI (latest upload on 2026-12-08). The store's production track is not open yet: on 2026-12-02 an upload to it was refused because the store listing is still a draft | 🟢 implemented |
| Client | Blazor WebAssembly as a PWA, Tailwind CSS | Same app in the browser, with a service worker for offline use | 🟢 published |
| On-device data | SQLite per profile, with migrations | Source of truth on the device; the app works without a network | 🟢 implemented |
| On-device data | Outbox pattern, written in the same transaction as the change | Local queue of changes, sent to the cloud when the account allows it | 🟢 implemented |
| On-device data | Compressed read-only SQLite file, built offline from public datasets and downloaded by the client | Lookup data that works offline, kept apart from the user's database. Downloaded after the app is already usable; size and hash are checked before use. A device test on Android 8.1 found the download stalling on one unreachable IPv6 address, and the HTTP client now has a 10 s connect timeout | 🟢 published |
| On-device data | Versioned file export and import | Protects user data independently of sync; warns the user when a backup file exceeds 10 MB | 🟢 implemented |
| Identity | Firebase Authentication through the REST API | Account, session and app lock (with on-device biometrics) | 🟢 implemented |
| Cloud data | Cloud Firestore with versioned rules and indexes | Upload sync from the outbox and device-to-device download sync with a conflict rule (the most recent edit wins). In production since 2026-11-22 | 🟢 published |
| Edge | Cloudflare Workers serving static assets (no script) | Primary hosting for the web app, the landing page and a read-only reference data file, with security headers generated at deploy time | 🟢 published |
| Edge | Azure Static Web Apps (Free) | Beta environment for the web app, fallback for production, and the previous landing page until the switch | 🟢 published |
| CI | GitHub Actions with a self-hosted runner on an Ampere A1 (ARM64) VM | Publishes the beta and production without spending paid minutes. A repository variable picks the runner, so a return to hosted runners takes seconds; pull-request jobs never use it, so code from a PR cannot reach the deploy secrets | 🟢 implemented |
| Compute | Cloud Functions (production and beta) | Server-side operations that cannot be trusted to the client, such as signing out of all devices and deleting an account with all its data | 🟢 published |
| CI | Autonomous coding agent started on demand by a manual workflow on the same ARM runner | Runs a requested task with no developer PC on: works on its own branch, opens a pull request to the staging branch, never publishes production and gets no cloud secrets | 🟡 in test |
| Operations | Firebase Emulator Suite (Auth and Firestore) | Default target for development and integration tests | 🟢 implemented |
<!-- generated:components:end -->

## Clouds and services

<!-- generated:clouds:start -->
#### Cloudflare

> Only resources with no charge: requests to static assets have no cost and no limit.

| Service | SKU | Region | Role | State |
|---|---|---|---|---|
| Workers (static assets) | Free | — | Primary hosting for the web app | 🟢 published |
| Workers (static assets) | Free | — | Landing page site | 🟢 published |
| Workers (static assets) | Free | — | Read-only reference data file | 🟢 published |

#### Microsoft Azure

> Zero spend: Free SKUs only. A pay-as-you-go subscription does not accept a spending cap, so the protection is to deny anything that is not Free.

| Service | SKU | Region | Role | State |
|---|---|---|---|---|
| Static Web Apps | Free | East US 2 | Beta environment for the web app, fallback for production, and the previous landing page site until the switch to Cloudflare | 🟢 published |
| App Service | F1 (Linux) | — | Previous resource, unused | ⚫ legacy |

#### Oracle Cloud (OCI)

> Zero spend: Always Free only, in the home region. A tenancy quota blocks anything beyond that and a budget alerts on any charge.

| Service | SKU | Region | Role | State |
|---|---|---|---|---|
| Compute Ampere A1 (VM.Standard.A1.Flex) | Always Free | sa-saopaulo-1 | ARM64 runner that publishes the beta and production and hosts the on-demand agent; also builds and tests on request | 🟢 published |
| Block Volume | Always Free | — | VM boot disk (50 of 200 GB in use) | 🟢 published |

#### Google Cloud / Firebase

> Zero spend on the Blaze plan: usage stays below the no-cost quota. Google has no native limit that blocks spend: the beta project gets a programmatic cap, and production relies on budget alerts.

| Service | SKU | Region | Role | State |
|---|---|---|---|---|
| Firebase Authentication | Blaze (no-cost quota) | — | Identity | 🟢 published |
| Cloud Firestore | Blaze (no-cost quota) | southamerica-east1 | Sync between the user's devices | 🟢 published |
| Cloud Build | Free | — | x64 Android build, which does not run on the ARM runner | 🔵 evaluated |
| Firebase (beta environment project) | Blaze (no-cost quota) | — | Beta environment identity, data and functions, separate from production | 🟢 published |
| Cloud Functions | Blaze (no-cost quota) | southamerica-east1 | Server-side operations of the app (production and beta) | 🟢 published |
| Cloud Run | — | — | Backend of a previous version | ✖️ discarded |
| BigQuery | Free tier | — | Dataset for the billing export, so cost can be queried | 🟡 in test |
<!-- generated:clouds:end -->

## FinOps: zero cost as code

Each cloud has a guardrail that **blocks** anything paid where the provider allows it, and an alert where it does not. That is the differentiator of this architecture: a misconfiguration is denied instead of billed. The files are in [`finops/`](finops/), ready to apply with the providers' own CLIs.

- **Azure:** a policy denies any SKU that is not Free, and a deployment validation proved it.
- **Oracle Cloud:** a tenancy quota allows only the Always Free A1 shape, and a budget alerts on any charge. A test with a larger A1 allocation is in progress; the rule may change when the test ends.
- **Firebase:** both projects are on the Blaze plan, so the protection is the budget alert, plus usage kept inside the no-cost quota. The beta project moved from Spark to Blaze on 2026-11-07 to publish the functions.
- **Google Cloud:** the billing plan has no spend block, so the protection is a budget alert, plus choices that keep usage inside the no-cost quota.
- **Cloudflare:** static assets are not billed per request.

<!-- generated:protections:start -->
| Cloud | Type | Protection | State | File |
|---|---|---|---|---|
| Cloudflare | no-overage-sku | Static assets are not billed per request | active | — |
| Microsoft Azure | policy | An Azure Policy at subscription scope denies Static Web Apps and App Service plans that are not Free (verified: Deployment validation: Standard and B1 denied, Free accepted) | active | [finops/azure/free-sku-only-policy.json](finops/azure/free-sku-only-policy.json) |
| Oracle Cloud (OCI) | quota | A tenancy quota zeroes compute and block storage and allows only the free A1 at 4 OCPUs and 24 GB, including the regional count (verified: resource-availability shows only the A1 available; other shapes at 0) | active | [finops/oci/free-tier-only-quota.txt](finops/oci/free-tier-only-quota.txt) |
| Oracle Cloud (OCI) | budget | Monthly budget of 1 unit of the tenancy currency with an alert from 0.01 of actual spend | active | [finops/oci/budget.json](finops/oci/budget.json) |
| Oracle Cloud (OCI) | alert | A scheduled monitor reads the VM's hours and cost every 6 hours and alerts at 80%, 95% and 100% of the 3,000 OCPU-hour and 18,000 GB-hour ceiling; the VM is stopped only if a Compute charge appears | active | — |
| Google Cloud / Firebase | budget | Monthly budget of BRL 1 filtered to the production and beta projects (the beta joined on 2026-11-07), with alerts at 1%, 50% and 100%. It only warns and does not block | active | — |
| Google Cloud / Firebase | budget | Beta only: a BRL 1 monthly budget publishes to Pub/Sub, and a function turns billing off for the beta project when spend passes it. Production has no cap on purpose, because turning billing off would take users down (verified: Unit tests of the function) | active | — |
| Google Cloud / Firebase | alert | Log-based alert policy that e-mails when a cloud function fails, in beta and production, limited to one notification per hour | active | — |
| Google Cloud / Firebase | alert | A read-only scheduled monitor compares usage with the free quotas, so action comes before the 80% operational limit | active | — |
<!-- generated:protections:end -->

### Measurements

<!-- generated:measurements:start -->
| Measurement | Value | How |
|---|---|---|
| first visit to the web app | 4.08 MB (brotli) | Measured in the browser: about 80 requests |
| repeat visit with the service worker | 7 KB | Measured in the browser |
| bandwidth per active user | 12.8 MB/month | Estimated: every release invalidates all files (same ETag) |
| share of bandwidth caused by updates | 64 % | Estimated from the bandwidth per user and the release frequency |
| active users that fit in SWA Free | 7,800 MAU | 100 GB/month divided by the bandwidth per user |
| web publish on the ARM runner | 45 s | Measured on the A1 VM |
| .NET tests on the ARM runner | 977 passing tests | Point-in-time count from the ARM runner evaluation (ADR 0004), run on the A1 VM (.NET 10 and wasm-tools require libatomic1). The current counts per suite are in the Quality section |
| A1 usage in October (4-OCPU VM since Oct 25) | 600.48 OCPU-hours | Read from the month's cost report: below both possible limits (1,500 and 3,000), zero cost. In November, running the whole month, the VM would consume 2,880 OCPU-hours |
| A1 usage in November (full month) | 2,880 OCPU-hours | Read from the cost report on 2026-12-04, with 17,280 GB-hours: zero cost |
| beta publish job on the ARM runner | 192 s (slowest of 4 runs) | Measured over 4 consecutive runs on the self-hosted runner: 1 min 55 s to 3 min 12 s, against 3 min 15 s on the hosted runner |
| publish to Cloudflare | 1 min | Measured with the build on the developer PC |
| files uploaded in an incremental publish | 10 of 78 files | Measured in the Wrangler upload: only changed files are sent |
| internationalization data file on Cloudflare | 331 KB (zstd) | Measured in the browser on a temporary Worker: the 1.1 MB file started being compressed once served as application/wasm; the app opened, including offline. Still to repeat on the Azure beta |
| post-publish verification of production | 21 of 21 items | Script in a clean browser against the production web app: service worker in control, full cache and offline open, among others |
| reference data file | 1.7 MB (gzip) | Measured on a real Android device: 4.9 MB once decompressed, ready about 3 s after the first screen |

Operational limit: alert at **80%** of each free quota.

Reevaluation triggers:
- Web above 80 GB/month: reevaluate a CDN from another provider
- Firestore near 40 thousand reads/day: reevaluate the cloud database
- Compute charge on OCI: go back to 2 OCPUs and 12 GB
<!-- generated:measurements:end -->

## Quality

<!-- generated:quality:start -->
| Suite | Tool | Target | Count |
|---|---|---|---|
| Core unit and integration (with the emulator-backed tests) | xUnit + Firebase Auth Emulator | .NET | 1,980 |
| Razor components | bUnit | .NET | 1,403 |
| Process automation scripts | node:test | Node | 441 |
| End-to-end on the web | Playwright | Web at 3 widths (phone, tablet, desktop) | 117 |
| End-to-end on the Windows app | Playwright over CDP on WebView2 | Windows | 8 |
| Layout audit on Android | Playwright + adb over USB | Real Android device | 8 |
| End-to-end on the Android app | Playwright + adb over USB | Real Android device | 21 |

- TDD: the test fails for the right reason before the implementation
- Service worker tested end to end: returns to the app from the cache and opens offline
- Every release checked by script the way a client would see it: headers, wasm type, environment, second visit, service worker cache and offline open
- Third-party actions pinned to the full commit SHA, not to a tag
- Git pre-commit hook that scans the staged content and blocks a secret before the commit exists
- Production published only by manual dispatch, with a typed confirmation and only commits that already passed a green beta

All practices: [docs/engineering.md](docs/engineering.md).
<!-- generated:quality:end -->

## Engineering process

<!-- generated:process:start -->
- Every delivery goes through specification, plan, TDD execution, independent review and fixes with tests
- This showcase is updated from a sanitized fact package: the README data blocks and the ADRs are generated by script, and CI (facts, leaks, secrets and SonarQube Cloud) blocks any PR that fails

The full process: [docs/engineering.md](docs/engineering.md).
<!-- generated:process:end -->

## Architecture decisions

The decisions and the context of each one are in [`docs/adr/`](docs/adr/README.md), with the alternatives considered where the record has them.

## Roadmap

<!-- generated:roadmap:start -->
| Item | State | Condition |
|---|---|---|
| Custom domain: production on Cloudflare and Azure back to fallback, switched through DNS | ⚪ planned | — |
| CI with GitHub Actions on the ARM runner: beta and production publishing on the runner (pull-request checks stay on hosted runners) | 🟢 implemented | — |
| Autonomous agent on the ARM VM, started on demand and blocked from production | 🟡 in test | End-to-end acceptance still to be recorded: read-only request, pull request, refused production dispatch, daily limit |
| Upload sync (outbox to Firestore) with rules tested on the emulator | 🟢 published | — |
| Device-to-device download sync with a conflict rule | 🟢 published | — |
| Minimal server on Cloud Functions | 🟢 published | 9 functions active in production; a .NET service on the ARM VM stays an option if measured demand requires it |
| Containerized APIs on OCI behind a Cloudflare Tunnel, admin access over Tailscale, PostgreSQL and Redis | ⚪ planned | Original topology of this showcase; enters once there is a backend with measured load |
| AWS and Alibaba Cloud | ✖️ discarded | Reevaluate at the finops triggers |
<!-- generated:roadmap:end -->

The original topology of this showcase (containerized APIs on OCI, Cloudflare Tunnel, Tailscale, PostgreSQL and Redis) remains **planned** and is detailed in [`docs/roadmap.md`](docs/roadmap.md).

## How this repository works

The data on this page is generated from a sanitized fact package and checked by CI. The details are in [`docs/how-this-repo-works.md`](docs/how-this-repo-works.md).

## Author

**Marcelo Ricarte Besteti**: Software & Cloud Engineer

Architecture, development and support of distributed systems, combining full-stack development, infrastructure engineering and cost optimization.

[LinkedIn](https://www.linkedin.com/in/marcelo-ricarte-besteti-86a94069/)
