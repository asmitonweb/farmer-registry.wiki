# Farmer Registry — How It Works, How We Change It, How It Ships

> Repo: `OpenG2P/openg2p-workspace/farmer-registry-coss`
> (`Centre-for-Open-Societal-Systems/farmer-registry`, branch `develop`)
> Written: 2026-09-09

---

## 1. The big idea: we don't build the product, we decorate it

OpenG2P publishes a generic **registry platform** (ready-made Docker images: an
API, a worker, a web portal). Our repo adds only the **farmer-specific parts on
top**. This is the "inverted build model":

```
OpenG2P's base image   (the "cake"  — generic registry, built by them)
        +
our thin layer         (the "icing" — farmer models, Ethiopia data, UI tweaks)
        =
farmer-registry image  (what we actually run)
```

We never compile the platform ourselves. Every one of our Dockerfiles starts
with `FROM registry-platform/...:0.0.0-develop.383` and adds a little.

```mermaid
flowchart LR
    subgraph OpenG2P["OpenG2P (upstream)"]
        RP["registry-platform base images\nstaff-api / partner-api / celery / db-seed / staff-ui"]
        CH["openg2p-registry Helm chart"]
    end

    subgraph Us["This repo (farmer-registry)"]
        EXT["farmer-extension/\nPython package"]
        META["meta_data/\nSQL form + layout seeds"]
        PATCH["docker/staff-ui/assets/\nUI patches on minified bundle"]
        DASH["dashboard-ui/\nour own Next.js app"]
        WRAP["helm/openg2p-farmer-registry\nwrapper chart"]
    end

    RP -->|"FROM base + pip install"| IMG["farmer-registry images"]
    EXT --> IMG
    META --> IMG
    PATCH --> IMG
    DASH --> IMG
    CH -->|dependency| WRAP
```

---

## 2. What's actually running (the containers)

### Our images (base + our layer)

| Container | Port | What it does | How we change it |
| --- | --- | --- | --- |
| `staff-api` | 8001 | Main backend (FastAPI): farmers, households, intake forms | `pip install farmer-extension/` on top of the base — our Python code |
| `partner-api` | 8006 | Same backend, API surface for external partners | Same extension |
| `celery-worker` / `celery-beat` | — | Background jobs (approvals, notifications, schedules) | Same extension |
| `db-seed` | — | Runs once: loads form definitions, screen layouts, lookups (`farmer-extension/meta_data/`) into the DB, exits | Edit the SQL, re-run |
| `staff-ui` | 3001 | Web portal staff use. **No source in the product** — we take OpenG2P's compiled bundle and patch minified files with sed/regex | Edit `docker/staff-ui/assets/`, rebuild image |
| `dashboard-ui` | 3002 | Our own Next.js analytics app (charts) — 100% our code | Normal Next.js dev — *currently unbuildable, missing `lib/`* |

### Off-the-shelf infrastructure (config only, never modified)

| Container | Role |
| --- | --- |
| `postgres` (16) | All data (see §3) |
| `redis` | Celery queue + caching |
| `minio` | File storage (documents, photos) — S3-compatible |
| `keycloak` | Login / passwords / OIDC tokens — *who you are* |
| `iam-staff-api` | Permissions — *what you may do* (separate from Keycloak!) |
| `master-data-api` | Geography tree (Region→Zone→Woreda→Kebele) + reference lists |
| `awe-api` / `awe-ui` | Approval workflow engine (approve/reject chain) |
| `id-generator` | Unique farmer IDs |

### Run-once helpers (exit 0 and stay dead — that's normal)

`minio-init`, `keycloak-init`, `iam-register-farmer-app` (registers roles —
without it everyone gets 403), `geo-seed` (~21,000 Ethiopian localities:
14 regions, 125 zones, 1,379 woredas, 19,535 kebeles), `db-seed`.

```mermaid
flowchart TB
    subgraph Browser
        U["Staff user"]
    end

    subgraph UIs
        SUI["staff-ui :3001\n(patched platform bundle)"]
        DUI["dashboard-ui :3002\n(our Next.js app)"]
        AWEUI["awe-ui :8031"]
    end

    subgraph APIs
        SAPI["staff-api :8001\n(platform + farmer-extension)"]
        PAPI["partner-api :8006"]
        IAM["iam-staff-api\n(permissions)"]
        MD["master-data-api\n(geo + lookups)"]
        AWE["awe-api\n(approvals)"]
        IDG["id-generator"]
    end

    subgraph Workers
        CW["celery-worker"]
        CB["celery-beat"]
    end

    subgraph Infra
        KC["keycloak\n(login/OIDC)"]
        PG[("postgres")]
        RD[("redis")]
        MIO[("minio\nfiles")]
    end

    U --> SUI
    U --> DUI
    SUI -->|login| KC
    SUI --> SAPI
    SUI --> IAM
    SUI --> MD
    SUI --> AWEUI
    AWEUI --> AWE
    SAPI --> PG
    SAPI --> RD
    SAPI --> MIO
    SAPI --> IDG
    PAPI --> PG
    CW --> RD
    CW --> PG
    CB --> RD
    AWE --> PG
    MD --> PG
    IAM --> PG
    DUI -->|"direct SQL, SELECT only"| PG
```

---

## 3. The databases (all inside the one Postgres container)

| Database | Contents |
| --- | --- |
| `farmer_registry_db` | The registry itself: farmers, households, land, crops, livestock, submissions, approvals. Tables like `g2p_register_farmers`, each with a `_history` twin (every change is kept) |
| `farmer_master_data_db` | Reference data: geo hierarchy, units, country pack |
| Keycloak's own DB | Users and credentials |

The dashboard reads both DBs **directly with SQL** (read-only) — it doesn't go
through the API. The API answers "show me farmer X"; the dashboard asks
"count all farmers by region," which the API has no endpoint for.

```mermaid
flowchart LR
    subgraph PG["postgres container"]
        FRD[("farmer_registry_db\nfarmers, households,\nland, crops, submissions\n+ *_history twins")]
        MDD[("farmer_master_data_db\ngeo hierarchy, units")]
        KCD[("keycloak db\nusers, credentials")]
    end

    SAPI["staff-api / partner-api / celery"] -->|read + write| FRD
    MD["master-data-api"] -->|read| MDD
    KC["keycloak"] --> KCD
    DUI["dashboard-ui"] -.->|SELECT only| FRD
    DUI -.->|SELECT only| MDD
    SEED["db-seed (run once)"] -->|"form metadata,\nlayouts, lookups"| FRD
    GEO["geo-seed (run once)"] -->|"~21k Ethiopian\nlocalities"| MDD
```

---

## 4. How we change things (three different workflows)

### A. Backend logic (fields, validation, Ethiopian calendar…)

Edit Python in `farmer-extension/`, then rebuild + restart:

```bash
docker compose build farmer-registry-staff-api
docker compose up -d farmer-registry-staff-api
```

### B. Forms and screens (what fields appear on the intake form)

Not code — **metadata rows in the database**. Edit SQL in
`farmer-extension/meta_data/`, re-run `db-seed`.
(`zz_*.sql` files are layout overrides that run *after* base metadata.)

### C. Staff portal look/behavior (e.g. the dropdown z-index fix)

The awkward one. We don't have the portal's source in the product, so we patch
its **compiled** files during the `docker/staff-ui` image build. Fragile —
every upstream version bump can break patches (a build-time verification step
fails loudly if a patch stops matching).

For real UI development there's a hot-reload mode: the untracked `ui/` folder
holds actual source, mounted via `docker-compose.staff-ui-dev.yml` — the path
for changes that should eventually go **upstream** to the platform.

```mermaid
flowchart TB
    C1["Change backend logic?"] -->|"edit farmer-extension/ (Python)"| R1["docker compose build + up\nstaff-api / partner-api / celery"]
    C2["Change a form or screen layout?"] -->|"edit meta_data/*.sql"| R2["re-run db-seed\n(rows in the DB, not code)"]
    C3["Change portal look/behavior?"] --> D{"quick fix or\nreal feature?"}
    D -->|quick fix| R3["edit docker/staff-ui/assets/\nrebuild staff-ui image\n(patch over minified bundle)"]
    D -->|real feature| R4["ui/ source + hot-reload overlay\n→ PR upstream to registry-platform"]
    C4["Change dashboard?"] -->|"edit dashboard-ui/"| R5["normal Next.js dev\n(blocked: lib/ missing)"]
```

---

## 5. How it gets to production

```mermaid
flowchart LR
    DEV["you push to GitHub\n(develop)"] --> J["Jenkins"]
    J -->|"build 5 backend images\n(same Dockerfiles as local)"| ECR[("AWS ECR\noan/farmer-registry/*")]
    J -->|"helm upgrade --install\nfarmer-registry -n far"| K8S["Kubernetes cluster"]
    ECR --> K8S
    K8S --> PROD["farmer-registry.dev.openg2p.org"]

    DEV -.-> GL["GitLab CI\n(community path)"]
    GL -.->|same Dockerfiles| GLR[("registry.gitlab.com\nopeng2p/.../farmer-registry")]
    GL -.->|chart| CHARTS[("openg2p/charts")]
```

Key points:

- **Same Dockerfiles** locally and in CI — what `docker compose build` makes
  is essentially what production runs. Local uses Compose; production uses
  **Kubernetes via Helm**.
- Our Helm chart (`helm/openg2p-farmer-registry`) is a thin wrapper: it
  *depends on* OpenG2P's `openg2p-registry` chart (which deploys postgres,
  keycloak, the APIs…) and only adds our image names + dashboard bits.
- **The one sacred rule:** the platform version is pinned in two places —
  `ARG RP_VERSION` in every `docker/*/Dockerfile` *and* the chart dependency
  version in `helm/openg2p-farmer-registry/Chart.yaml`. They must match.
  Never edit by hand — run `./scripts/bump-rp-version.sh <version>`.
  `test/test_rp_pin_lockstep.py` fails CI if they drift.

```mermaid
flowchart TB
    BUMP["./scripts/bump-rp-version.sh 0.0.0-develop.NNN"]
    BUMP --> DF["ARG RP_VERSION in\nevery docker/*/Dockerfile"]
    BUMP --> HC["openg2p-registry dependency in\nhelm/.../Chart.yaml"]
    DF <-->|"must be identical"| HC
    T["test/test_rp_pin_lockstep.py\n(runs on every push/PR)"] -->|"fails CI on drift"| DF
```

---

## 6. Honest current caveats (as of 2026-09-09)

1. **Dashboard is unbuildable.** `dashboard-ui/lib/` (chart SQL, DB pool,
   helpers) was silently swallowed at commit time by the root `.gitignore`'s
   bare `lib/` pattern (line 17 — a stock Python ignore matching at any
   depth). It exists in no branch, stash, or dangling object. Recovery:
   original author's machine, a previously pushed image, or reconstruction.
   CI never builds dashboard-ui, so this was never caught. *(Parked.)*
2. **Tree is mid-migration.** The root `Dockerfile` (used by compose) is newer
   (RP `.384`, multi-target) than the committed `docker/*/Dockerfile`s that CI
   builds (`.383`). Local builds ≠ what CI currently ships.
3. **Staff-UI fixes live in our patch layer, not upstream.** Example: the
   "Create New Submission" dropdown was hidden because the shipped 1.2.1
   bundle wraps it in `relative z-10` (newer `ui/` source says `z-50`) — a
   z-index on the menu can't escape that stacking context, so the patch also
   lifts the wrapper (`.relative:has(> .absolute.z-50)`). Every platform UI
   upgrade requires re-verifying all such patches. Long-term fix: merge
   changes upstream, delete patches.
4. **CSS/JS patches are cache traps.** Patched files keep their fingerprinted
   filenames and are served `Cache-Control: immutable` — browsers that cached
   the pre-patch bytes never refetch. Hard refresh (`Ctrl+Shift+R`) after
   every staff-ui rebuild.

---

## One-line summary

Locally and in production we run the exact same recipe — *take OpenG2P's
images, add our farmer Python package, our SQL metadata, and a few UI
patches* — the only difference is Compose on your machine vs. Helm/Kubernetes
in the cluster, and Jenkins is the courier between them.
