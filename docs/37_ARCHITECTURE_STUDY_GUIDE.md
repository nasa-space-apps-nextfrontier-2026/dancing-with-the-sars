# 37 · RescueForce architecture study guide (from the basics)

A study guide to the whole project: what it does, how the parts fit, how data flows, and what every folder, file and function is for. Read it top to bottom once, then use the **Appendix** (every file and every function) as a lookup.

Team Megatrons · NASA Space Apps 2026 · Dancing with the SARs. Repository: `nasa-space-apps-nextfrontier-2026/dancing-with-the-sars`. The product is called **RescueForce**; the code and database still use the earlier internal name **CIVISAR**.

---

## 1. The project in one minute

**Problem.** After strikes in a war zone, emergency teams must know before they go in: which buildings are damaged, where fires burn, how many people live there, where the power is out, which roads may be blocked and where people can shelter. Smoke and cloud hide the ground from normal (optical) satellites.

**Idea.** Radar sees through smoke and cloud. RescueForce uses **NISAR** (NASA–ISRO L-band radar) to find *candidate* building damage, checks it with other satellites and open maps, and turns everything into a **ranked list of places to check first**, each with people, facilities, fire, power, roads, shelters and a rebuild cost range.

**Rule that runs through all the code:** nothing is ever called "safe". Every result is a *candidate* with an **evidence label** (Observed, Reported, Corroborated, Unknown), numbers are **ranges**, and a missing input is **Unknown, never 0**. No tracking of people or vehicles. The public app has **no sign-in** and shows **labelled sample data**.

---

## 2. Big picture

```mermaid
flowchart LR
  subgraph Space["Satellites and open data"]
    NISAR[NISAR GCOV HH/HV]
    S1[Sentinel-1 OPERA]
    FIRMS[NASA FIRMS fires]
    BM[NASA Black Marble night lights]
    OPEN[WorldPop · OSM · GHSL · World Bank]
  end
  subgraph Pipelines["pipelines/ (batch, Colab or laptop)"]
    RADAR[radar/nisar: discover → download → crop → features → model → export]
    BLD[buildings: footprints + heights table]
  end
  subgraph Worker["worker/ (jobs + agents)"]
    LOAD[loaders: boundaries, grid, population, facilities, sources]
    SVC[services: fires, night lights, power loss]
    AG[agents: ranking, insights, assistant, budget]
    SCHED[scheduler: every 30 min / daily]
  end
  DB[(PostgreSQL + PostGIS)]
  subgraph Backend["backend/ (FastAPI)"]
    API[/api/v1 routes from docs/contracts/openapi.yaml/]
    POL[policy: release + scope gates]
  end
  subgraph Frontend["frontend/ (React + Vite + Cesium)"]
    LAND["/ landing page (three.js globe)"]
    MAP["/map dashboard (Cesium 3D/2D/split)"]
  end
  NISAR --> RADAR
  S1 --> RADAR
  OPEN --> LOAD
  OPEN --> BLD
  FIRMS --> SVC
  BM --> SVC
  RADAR --> DB
  BLD --> DB
  LOAD --> DB
  SVC --> DB
  SCHED --> SVC
  SCHED --> AG
  DB --> AG --> DB
  DB --> API
  POL --> API
  API --> MAP
  LAND --> MAP
```

Read it left to right:

1. **Pipelines** do the heavy science once per satellite pass (radar change → damage candidates).
2. The **worker** loads open datasets, pulls live feeds (fires every 30 min, night lights daily) and runs the **agents** that rank and explain.
3. Everything lands in **PostgreSQL + PostGIS** (a database that understands map geometry).
4. The **backend** serves it through a fixed API contract, filtering what each viewer may see.
5. The **frontend** draws it on a 3D globe. Without a backend it falls back to the labelled sample file.

---

## 3. Technology stack (what each tool is, in plain words)

| Layer | Tool | Why we use it |
|---|---|---|
| Language (back) | Python 3.11+ | Science libraries for radar and geodata |
| API | FastAPI | Small, fast web framework; typed handlers |
| Database | PostgreSQL 16 + PostGIS 3.4 | Stores tables and map shapes; spatial queries |
| ORM | SQLAlchemy | Python classes ↔ database tables (`backend/app/db/models.py`) |
| Grid | H3 (Uber) | Splits the map into hexagon cells; r9 ≈ 0.1 km², r8 = neighbourhood |
| Radar science | numpy, h5py, rasterio, scikit-learn | Read NISAR HDF5, raster maths, Isolation Forest model |
| Language (front) | TypeScript | JavaScript with types |
| UI | React 19 + React Router | Components; `/` landing and `/map` dashboard |
| Build | Vite 7 | Dev server and production bundle |
| 3D map | CesiumJS 1.121 | 3D globe, terrain, imagery, 3D boxes, labels |
| Landing effects | three.js, GSAP + ScrollTrigger, Lenis | Spinning Earth, scroll animations, smooth scroll |
| Tests | pytest (Python), Vitest (TS) | Unit and contract tests |
| Lint | ruff (Python), ESLint (TS) | Code style checks in CI |
| Run | Docker Compose | `db`, `api`, `worker`, `frontend` services |

---

## 4. Folder map

```
dancing-with-the-sars/
├── backend/            FastAPI app: routes, policy, database models, services
│   ├── app/
│   │   ├── main.py         creates the app, middleware, health/ready, warm-up
│   │   ├── api/            v1.py (route table from OpenAPI) + radar.py (real-data handlers)
│   │   ├── core/           config (env settings), security (sessions, CSRF), permissions (roles)
│   │   ├── policy/         release.py (is data approved to publish?) + scope.py (which areas a viewer sees)
│   │   ├── db/             base, models (tables), migrations runner
│   │   ├── handlers/       synthetic/fixture handlers used in demo mode
│   │   ├── services/       *_real.py: read real tables and build API responses
│   │   └── agents/         interfaces shared with the worker agents
│   ├── migrations/     SQL files that create/alter tables, run in order
│   └── tests/          API tests
├── worker/             background jobs: loaders, live feeds, agents, scheduler
│   ├── main.py             one-shot synthetic run (`python -m worker.main --once`)
│   ├── scheduler.py        forever loop: fires 30 min, lights daily, radar check daily, agents
│   ├── jobs.py / live.py   the job functions the scheduler calls
│   ├── loaders/            boundaries, H3 grid, population, facilities, source register
│   ├── services/           FIRMS fires, Black Marble history, night lights, power loss, CMR search
│   ├── agents/             ranking, insights, assistant, budget, publish_agents
│   ├── evaluation/         strike-enrichment tests (is damage near reported events?)
│   └── tests/
├── pipelines/          batch science
│   ├── radar/nisar/        discover → download → crop → terrain → features → model → evaluate → export
│   └── buildings/          building footprints + GHSL heights → buildings table
├── frontend/           React app
│   ├── src/app/            App routes, usePageStyle
│   ├── src/features/landing/  landing page (markup, css, three.js scene)
│   ├── src/features/map/   MapScreen, engine (Cesium), panels, timeline, analysis, SourcesPanel
│   ├── src/services/       api.ts (HTTP client), mapData.ts (API or sample → MapData)
│   ├── src/types/          map.ts (map data shapes), contracts.ts (API shapes)
│   └── public/sample/      civisar-3d-sample.json (labelled sample data)
├── scripts/            one-off helpers: load tables, demo setup, secret check
├── tests/              repository-wide tests: contracts, security, geo, unit
├── shared/fixtures/    small shared test data
├── infrastructure/docker/  Dockerfiles for api, worker, frontend
├── docs/               plans, decisions, contracts (docs/contracts/ = the API source of truth)
└── docker-compose.yml  local stack
```

---

## 5. Data flow, end to end (follow one building)

1. **Find the radar scenes.** `pipelines/radar/nisar/discover.py` asks the ASF Search API for NISAR GCOV granules over track 151, frame 72.
2. **Download.** `download.py` fetches the HDF5 files with an Earthdata Login token.
3. **Crop.** `crop.py` cuts each file to the study box (35–36° E, 33–33.6° N) on a 20 m UTM 36N grid.
4. **Mask terrain and water.** `terrain.py` removes layover, shadow and steep slopes (NASADEM) and water (very low HV).
5. **Features per H3 cell.** `features.py` computes HH change, HV change, ratio change, share of strong drops, incidence angle and built density, using only built-up pixels.
6. **Model.** `model.py` trains an **Isolation Forest** on quiet areas, scores every cell, and turns scores into classes by quantile: top 5 % *possible*, 1 % *moderate*, 0.1 % *destroyed or severe*. HH must fall (collapse direction), otherwise *other change*.
7. **Second sensor.** `s1_check.py` repeats the check with Sentinel-1 OPERA; agreement → **Corroborated**.
8. **Evaluate.** `evaluate.py` measures false alarms on hold-out quiet cells and checks top candidates.
9. **Export.** `export_contract.py` writes the result tables in the shape the backend expects.
10. **Load.** `scripts/ingest_radar_artifact.py` / `load_radar_results.py` put them into `radar_artifacts` and `radar_area_results`.
11. **Enrich.** The worker's loaders have already filled population (WorldPop), facilities (OSM), boundaries and the H3 grid; `services/` add fires and possible power loss.
12. **Rank and explain.** `worker/agents/ranking.py` scores each incident; `insights.py` writes facts; `assistant.py` gives options; `budget.py` gives a cost range; `publish_agents.py` stores the outputs.
13. **Serve.** The backend route `/map/context` (or `/incidents`, `/areas/{id}/summary`, …) reads these tables through `services/*_real.py`, after `policy/release.py` and `policy/scope.py` decide what may be shown.
14. **Draw.** `frontend/src/services/mapData.ts` turns the response into `MapData`; `features/map/engine.ts` draws boxes, fires, routes and shelters in Cesium; `panels.tsx` shows the cards.

---

## 6. Backend in detail (`backend/`)

### 6.1 How a request is handled
- `main.py` creates `FastAPI`, adds **CORS** (only the allowed origin), and a middleware that adds a request id and safe headers (`nosniff`, `no-store`). `/internal/ready` checks the database. On startup it can warm the public map bundle in a background thread.
- `api/v1.py → attach_routes(app)` **reads `docs/contracts/openapi.yaml`** and registers every path in it. So the contract file is the single source of truth: a route exists only if the contract lists it. Unknown operations return `501 NOT_IMPLEMENTED`.
- Each request finds the viewer (`current(request)`), checks role and area, checks CSRF on writes, then calls either a **synthetic handler** (`handlers/`, demo mode) or a **real handler** in `api/radar.py` (`handle_live`, `handle_areas`, `handle_agents`).
- Errors always use one shape: `error(code, message, status, request)` → `{code, message, request_id}`.

### 6.2 Main API routes (from the contract)
| Group | Routes | What they return |
|---|---|---|
| Health | `GET /health`, `GET /status` | Up/down and sanitized status |
| Public | `GET /public/map` | The public demo bundle (no sign-in) |
| Map | `GET /map/context` | One bundle for the Cesium map: incidents, cells, fires, lights, shelters, routes, budget |
| Incidents | `GET /incidents`, `GET /incidents/{id}` | Ranked incidents with reasons, insights, assistant |
| Areas | `GET /areas`, `/areas/{id}/summary`, `/values`, `/people`, `/services`, `/facilities`, `/damage`, `/budget` | Per-area facts as ranges |
| Layers | `GET /layers`, `/layers/{id}`, tiles, files, `/timeseries` | Radar layers and per-pass series |
| Alerts | `GET /alerts`, `/alerts/{id}`, `POST /alerts/{id}/reviews` | Alerts and append-only human reviews |
| Routes / shelters | `POST /routes`, `GET /shelters`, `POST /shelters/capacity`, field checks, closures | Planned features (candidates, never "safe") |
| Sources | `GET /sources`, `/sources/{id}`, `/values/{id}/trace` | Where every number came from (lineage) |
| Briefs / admin | `POST /briefs`, print, `GET /admin/audit`, role changes, job retry | Reports and admin (restricted) |

### 6.3 Core and policy
- `core/config.py` — `get_settings()` reads environment variables: `DATABASE_URL`, `DEMO_SYNTHETIC`, `PUBLIC_REAL_DATA`, `ALLOWED_ORIGIN`, cookie flags.
- `core/security.py` — session cookie and CSRF token helpers (kept in the backend; the public app has no sign-in).
- `core/permissions.py` — role levels `analyst` 1, `officer` 2, `coordinator` 3, `admin` 4; private route groups (`/routes`, `/closures`, `/shelters`, `/briefs`, `/values`, `/admin`) need a higher level.
- `policy/release.py` — **release gate (72-hour hold)**: a result becomes visible only after its `release_at` time has passed, which is why building changes appear about 72 h after a pass.
- `policy/scope.py` — **scope gate**: a scope covers an area and everything inside it (`demo-area-01` fixture, `south-lebanon-demo` real box, or an H3 cell and its children). Public viewers see the demo box at neighbourhood level (H3 r8).

### 6.4 Database (`db/models.py`, `migrations/`)
| Table | Holds |
|---|---|
| `users` | Backend accounts and roles (not used by the public app) |
| `areas` | Named areas and their geometry |
| `datasets` | Each source dataset and its licence/date |
| `processing_runs` | Each run of a pipeline or job (for lineage) |
| `metric_values` | One number per area/metric/date, as low–high range with evidence |
| `shelter_candidates` | Candidate shelter sites and capacity ranges |
| `radar_artifacts` | One radar result package per run |
| `radar_area_results` | Per-cell damage class, evidence and second-sensor flag |

Migrations use **Alembic** (`backend/migrations/env.py`, `versions/`): each version file creates or changes tables in order, including alerts, fires, night lights, agent outputs and buildings. `db/migrations.py` checks the database is reachable and up to date.

### 6.5 Services (`services/*_real.py`)
Each file answers one family of routes from real tables: `areas_real` (areas, values, people, services), `facilities_real`, `live_real` (fires, alerts, status), `radar_real` (layers, time series), `agents_real` (incidents, budget), `map_context_real` + `public_map_real` (the big map bundle), `briefs_real`, `summary_real`, `admin_real`, `tiles` (map tiles), `radar_catalog`, `synthetic_area` (demo data).

---

## 7. Worker in detail (`worker/`)

### 7.1 Running
- `python -m worker.main --once` — synthetic demo run.
- `python -m worker.scheduler` — real mode, forever: **fires every 30 min**, **night lights daily**, **NISAR new-pass check daily**, **agents** re-run after data changes (at most hourly), clean-up daily. One failing job never stops the others. `--once` runs everything once.
- `jobs.py` (`run_fires`, `prune`) and `live.py` (`run_nightlights`, `check_radar`, `refresh_agents`, `changed`) hold the job bodies.

### 7.2 Loaders (`worker/loaders/`)
| File | Loads |
|---|---|
| `boundaries.py` | OCHA admin boundaries (governorate, district) |
| `grid.py` | The H3 hexagon grid over the study area |
| `population.py` | WorldPop rasters summed per H3 cell → people **range** (low = smaller of the two products, high = larger) |
| `facilities.py` | OSM hospitals, clinics, schools, water, power |
| `sources.py` | The source register (every dataset with licence and date) |
| `config.py` | Paths and settings for the loaders |

### 7.3 Live services (`worker/services/`)
- `firms_feed.py` / `fires.py` — download the NASA FIRMS VIIRS 375 m CSV (no key) and turn detections into fire events with a 375 m uncertainty ring.
- `cmr.py`, `discover_nightlights.py`, `blackmarble_history.py` — search NASA CMR and download Black Marble nightly files; keep a per-cell history.
- `nightlights.py` + `power_loss.py` — the **possible power loss rule**: each cell's baseline = median of its last 60 clear nights (≥ 30 needed); below 50 % on 2 clear nights → possible power loss; both satellites (NOAA-20 and NOAA-21) agree → Corroborated. Too little evidence → Unknown.
- `evaluate_nightlights.py` — measures the rule (one satellite flags 2.7 %, both 0.73 %).

### 7.4 Agents (`worker/agents/`) — the "AI agents"
| Agent | What it does | How |
|---|---|---|
| `inputs.py` | Gathers alerts, facts and sources for the others | Database reads |
| `ranking.py` | Orders incidents by a 0–100 score | Seven weighted parts: people 30, facility 20, damage 15, fire 15, services 10, time 5, access 5 (`ranking_weights.json`). Unknown parts widen the score into a **range** instead of counting as 0 |
| `insights.py` | 3–5 short facts per incident | Templates filled from computed values, each with evidence, source and date |
| `assistant.py` | Decision assistant: situation, 2–3 options, trade-offs, unknowns, checklist, when to look again | Fixed playbooks and rules (no generative AI); never dispatches or changes data |
| `budget.py` | Rebuild cost range | floor area × damage share × World Bank cost per m² (`budget_assumptions.json`); "planning indication only" |
| `publish_agents.py` | Stores agent outputs for the API | Writes tables the backend reads |

Why agents: a team has minutes, not hours. The agents do the sorting and explaining; a person makes every decision. Because they are rules and formulas, every output can be traced.

### 7.5 Evaluation (`worker/evaluation/`)
`events.py` loads reported events (UCDP/CSV), `strike_tests.py` compares candidate rates near vs far from events with a same-district control, `run_strike_tests.py` runs it on the real damage table.

---

## 8. Pipelines in detail (`pipelines/`)

### 8.1 Radar (`pipelines/radar/nisar/`)
| Step | File | Plain words |
|---|---|---|
| 1 | `discover.py` | Ask ASF which NISAR scenes cover the area |
| 2 | `download.py` | Download them (Earthdata token) |
| 3 | `crop.py` | Cut to the study box, put on the 20 m grid |
| 4 | `terrain.py` | Mask mountains' shadow/layover and water |
| 5 | `process.py` | Run the steps for all passes; average before/after passes; destripe; centre HV |
| 6 | `features.py` | Per-cell change numbers (HH, HV, ratio, …) |
| 7 | `model.py` | Isolation Forest + quantile classes + collapse-direction rule |
| 8 | `s1_check.py` | Sentinel-1 agreement |
| 9 | `coherence.py` | GSLC coherence test (excluded for damage: season gap too long) |
| 10 | `change_images.py` | Before/after/change images for the map slider |
| 11 | `evaluate.py` | False alarms and checks |
| 12 | `export_contract.py` | Write results in the contract shape |

**Physics in one paragraph.** A standing building and the ground form a corner that reflects radar straight back (double bounce) → strong **HH**. When it collapses the corner is gone → HH drops. Rubble is rough → more cross-polarized **HV**. So "HH down, HV up" is the collapse signature. Seasons, soil moisture, farming and construction can look similar, which is why results are *candidates*.

### 8.2 Buildings (`pipelines/buildings/`)
`base.py` reads footprints (OSM/HOTOSM), `heights.py` adds GHSL heights where OSM has no levels, `height_check.py` sanity-checks them, `table.py` writes the `buildings` table (footprint, floors range, floor area, facility flag, damage class from the cell it sits in).

---

## 9. Frontend in detail (`frontend/`)

### 9.1 Start-up
- `index.html` → `src/main.tsx` mounts `<App />`.
- `src/app/App.tsx` — React Router with **lazy** routes: `/` → `Landing`, `/map` → `MapScreen`, anything else → `/`.
- `src/app/usePageStyle.ts` — injects one page's CSS only while that page is shown (imported as `?inline`), so the landing and map styles never clash.
- `src/config/runtime.ts` — reads runtime settings (API base, Cesium token present or not).

### 9.2 Landing (`src/features/landing/`)
- `markup.ts` — the landing HTML as a string (generated from the design mockup by a port script).
- `landing.css` — its styles.
- `landingScene.js` — three.js Earth, stars and the scroll "dive", animated with GSAP ScrollTrigger and Lenis smooth scrolling.
- `Landing.tsx` — puts the markup on the page, starts the scene, wires "Try RescueForce" buttons to `/map`, cleans up on leave.

### 9.3 Dashboard (`src/features/map/`)
| File | Role |
|---|---|
| `MapScreen.tsx` | The page: top bar (brand, Satellite/Streets, 2D/3D/Split, Focus, Fly to top incident), left rail, right panel, bottom timeline. Holds state: selected incident, layers, view mode, current pass |
| `engine.ts` | All CesiumJS work: create viewers (3D, 2D, split), imagery, terrain, draw damage boxes, fire and smoke effects, routes, shelters, labels; camera flights (regional → descent → arrival → 360° orbit); render-error watchdog |
| `panels.tsx` | Right panel tabs: Summary, Impacts, Shelters, Power, Insights; impact cards (people, facilities, roads, power) as ranges with evidence |
| `timeline.ts` | Satellite-pass timeline and playback (`useTimelinePlayback`); missed passes shown as gaps |
| `analysis.ts` | Pure helpers: paths from incident to shelters, distances, which layers apply to a pass |
| `SourcesPanel.tsx` | Lists every data source with date and licence |
| `components/Evidence.tsx` | The Observed / Reported / Corroborated / Unknown badges |
| `components/Icons.tsx` | Inline SVG icons |

### 9.4 Data into the map
- `services/api.ts` — small `fetch` wrapper for `/api/v1/...` with errors in the contract shape.
- `services/mapData.ts` — **one function decides the source**: real API bundle when available and released, otherwise `public/sample/civisar-3d-sample.json`. It maps either into the `MapData` type and marks sample data as sample.
- `types/map.ts` — shapes the map uses: `Incident`, `DamageCell`, `Fire`, `NightCell`, `PopCell`, `Facility`, `Shelter`, `Route`, `Budget`, `Pass`, `Layers`, `ViewMode`. They mirror the sample JSON, which mirrors the API.
- `types/contracts.ts` — shapes of API responses from the contract.

### 9.5 Tests
`*.test.ts(x)` next to each file, run with `npx vitest run`; `App.test.tsx` checks routing and the landing headline.

---

## 10. Scripts, tests, contracts, infrastructure
- `scripts/` — `initialize_database.py` (run migrations), `load_facilities.py`, `load_radar_results.py`, `ingest_radar_artifact.py`, `load_agent_outputs.py`, `demo_setup.py`, `create_demo_user.py`, `check_secrets.py` (blocks secrets in commits), `validate_scaffold.py`.
- `tests/` — `test_contract_integrity.py` (code matches `docs/contracts/`), `security/` (headers, CSRF, scope leaks), `geo/` (H3 and geometry), `unit/`.
- `docs/contracts/` — `openapi.yaml` (all routes), JSON schemas (`AreaSummary`, `AlertDetail`, `Layer`, `MetricValue`, `RouteOption`, `ShelterCandidate`, `SourceRecord`, `Error`), `planning_manifest.json` and `validate_planning.py` (checks the planning docs).
- `infrastructure/docker/` — Dockerfiles for `backend`, `worker`, `frontend`; `docker-compose.yml` starts `db` (PostGIS), `api` (port 8000), `frontend` (port 5173) and, on demand, `worker`.

---

## 11. How to run it

```bash
docker compose up
```
Then open http://localhost:5173 (landing) and http://localhost:5173/map (dashboard).

Frontend only (uses the sample data):
```bash
cd frontend
npm install
npm run dev
```

Checks:
```bash
cd frontend
npx tsc -b
npx eslint . --max-warnings 0
npx vitest run
```
```bash
pytest
```
```bash
python docs/contracts/validate_planning.py
```

---

## 12. Suggested study order
1. Sections 1–5 of this guide, then open `/map` and click "Fly to top incident".
2. `frontend/src/types/map.ts` and `public/sample/civisar-3d-sample.json`: the data the screen draws.
3. `frontend/src/features/map/MapScreen.tsx` → `panels.tsx` → `engine.ts`.
4. `docs/contracts/openapi.yaml`, then `backend/app/main.py` → `api/v1.py` → `api/radar.py` → one `services/*_real.py`.
5. `worker/agents/ranking.py` → `insights.py` → `assistant.py` → `budget.py`.
6. `worker/services/power_loss.py` and `firms_feed.py`.
7. `pipelines/radar/nisar/` in step order (section 8.1).
8. The Appendix for any file you meet.

## 13. Glossary
- **NISAR** — NASA–ISRO radar satellite, L-band (24 cm wavelength), passes every 12 days.
- **GCOV** — NISAR Level 2 product: geocoded backscatter per polarization.
- **HH / HV** — polarizations: sent horizontal, received horizontal / vertical.
- **Backscatter (dB)** — how much radar energy comes back, on a log scale.
- **Double bounce** — wall + ground corner reflection; strong HH from standing buildings.
- **Isolation Forest** — a machine-learning model that finds unusual points without labelled examples.
- **H3 r9 / r8** — hexagon cells of about 0.1 km² / a neighbourhood.
- **Candidate** — possible, not confirmed.
- **Corroborated** — two independent sources agree.
- **Range** — low–high instead of one exact number.
- **Release gate / scope gate** — backend checks for "72-hour hold has passed" and "area is in the viewer's scope".

---

# Appendix: every file and function

Generated from the code on branch `feature/m4-public-real-data` (newest frontend + backend). Each entry shows the file's purpose (its docstring or top comment), then each top-level function, class or type with its arguments and the first sentence of its own docstring. An empty description means the code has no comment there; read the code itself.


## Backend (FastAPI API)


### `backend/app/__init__.py` (2 lines)

_(package marker or data only)_


### `backend/app/agents/__init__.py` (4 lines)

_(package marker or data only)_


### `backend/app/agents/interfaces.py` (29 lines)

- **class** `Evidence`
- **class** `Result`
- **function** `unavailable(name, area_id)`


### `backend/app/api/__init__.py` (2 lines)

_(package marker or data only)_


### `backend/app/api/radar.py` (609 lines)

Real-data radar routes (DEMO_SYNTHETIC=false). Called by v1.py after its access check.

- **function** `engine()`
- **function** `handle(request, path, identity, error)`
- **function** `handle_live(request, path, identity, error)`
- **function** `handle_briefs(request, path, identity, error)`
- **function** `_page(q, default, maximum)`
- **function** `_iso(value)`: None when absent; False when not an ISO date/time; otherwise an aware datetime.
- **function** `handle_areas(request, path, identity, error)`
- **function** `_body(request, keys)`
- **function** `handle_admin(request, path, identity, error)`
- **function** `_cached_map_context(identity, area_id, limit)`: The bundle takes 15-20 s to build; cache it per identity, area and limit for a few minutes.
- **function** `handle_agents(request, path, identity, error)`: Serve released, area-scoped agent outputs from PostGIS.


### `backend/app/api/v1.py` (198 lines)

- **class** `Login`
- **function** `error(code, message, status, request)`
- **function** `current(request)`
- **function** `viewer(request, path)`: The signed-in session, or (public_real_data, real-data mode, GET only) a read-only public viewer.
- **function** `audit(request, actor, action, resource_type, outcome)`: Real-data mode only (the synthetic demo has no database).
- **function** `scope_from_request(request, path)`
- **function** `authorize(request, role, path)`
- **function** `attach_routes(app)`


### `backend/app/core/__init__.py` (2 lines)

_(package marker or data only)_


### `backend/app/core/config.py` (25 lines)

- **class** `Settings`
- **function** `get_settings()`


### `backend/app/core/permissions.py` (36 lines)

- **function** `required_level(role)`
- **function** `allowed(identity, role, area_id)`
- **function** `is_private_layer(layer_id)`
- **function** `capabilities(role)`


### `backend/app/core/security.py` (105 lines)

- **class** `Identity`
- **function** `hash_password(password, salt)`
- **function** `verify_password(password, encoded)`
- **function** `authenticate(username, password)`
- **function** `issue_session(identity)`
- **function** `read_session(token)`
- **function** `session_expires_at(token)`: When the session ends, as ISO 8601 UTC (contract Session.expires_at).
- **function** `revoke_session(token)`
- **function** `revoke_user(user_id)`: End every session of one user (used after a role change).
- **function** `login_retry_after(key)`
- **function** `note_login_failure(key)`
- **function** `clear_login_failures(key)`


### `backend/app/db/__init__.py` (2 lines)

_(package marker or data only)_


### `backend/app/db/base.py` (15 lines)

- **class** `Base`
- **function** `make_engine()`
- **function** `make_session_factory()`


### `backend/app/db/migrations.py` (19 lines)

- **function** `check_database()`
- **function** `initialize_database()`


### `backend/app/db/models.py` (126 lines)

- **function** `uid()`
- **class** `User`
- **class** `Area`
- **class** `Dataset`
- **class** `ProcessingRun`
- **class** `MetricValue`
- **class** `ShelterCandidate`
- **class** `RadarArtifact`
- **class** `RadarAreaResult`


### `backend/app/handlers/__init__.py` (18 lines)

- **function** `handler(method, path)`


### `backend/app/handlers/alerts.py` (131 lines)

- **function** `_make_alert(alert_id, alert_type, title, area_id)`
- **function** `_parse_since(since_str)`
- **function** `_filter_alerts(area_id, alert_type, since)`
- **function** `_error_404(request)`
- **function** `_error_422(request, message)`
- **function** `get_alerts(request, path_params)`
- **function** `get_alert(request, path_params)`


### `backend/app/handlers/areas.py` (68 lines)

- **function** `_load_areas_from_grid()`: Synthetic mode serves the sample area only: never the real K-02 grid stamped synthetic (and a local grid file must not change what the demo shows). Real areas come from PostGIS.
- **function** `_error_404(request)`
- **function** `get_areas(request, path_params)`
- **function** `get_area_summary(request, path_params)`
- **function** `get_area_values(request, path_params)`


### `backend/app/handlers/fixtures.py` (9 lines)

- **function** `load_fixture(name)`


### `backend/app/handlers/people_facilities.py` (126 lines)

- **function** `_load_facilities()`: Synthetic mode serves the sample records only: never the real K-03 file stamped synthetic. Real facilities come from PostGIS in real-data mode (backend/app/services/facilities_real.py).
- **function** `_load_population(area_id)`: Synthetic mode serves the sample range only: never the real K-04 file stamped synthetic. Real people ranges come from PostGIS in real-data mode (backend/app/services/areas_real.py).
- **function** `_error_404(request)`
- **function** `get_area_people(request, path_params)`
- **function** `get_area_services(request, path_params)`
- **function** `get_area_facilities(request, path_params)`


### `backend/app/handlers/sources.py` (73 lines)

- **function** `_load_sources_list()`
- **function** `get_status(request, path_params)`
- **function** `get_sources(request, path_params)`
- **function** `get_source(request, path_params)`


### `backend/app/main.py` (63 lines)

- **function** `request_id(request, call_next)`
- **function** `ready()`
- **function** `warm_public_map_context()`: With PUBLIC_REAL_DATA on, build the public /map/context bundle (limit=100) in the background so the first visitor does not wait for it. Failures are logged; the route then builds on demand.


### `backend/app/policy/__init__.py` (2 lines)

Server-side safety policy: area scopes and the 72-hour release hold (M3-02).


### `backend/app/policy/release.py` (21 lines)

72-hour release hold: a result is visible only once its release_at has passed.

- **function** `now_utc()`
- **function** `is_released(release_at, now)`: No release time means not releasable (never shown by default).


### `backend/app/policy/scope.py` (41 lines)

Area scopes. A user's scope covers the named area and every area inside it.

- **function** `_is_cell(value)`
- **function** `in_demo_box(cell)`
- **function** `area_in_scope(area_id, scopes)`


### `backend/app/services/__init__.py` (2 lines)

Domain service boundaries for the CIVISAR API.


### `backend/app/services/admin_real.py` (223 lines)

Audit log, alert reviews, role changes and manual job runs (DEMO_SYNTHETIC=false).

- **class** `StoreError`: The database could not be reached.
- **class** `Conflict`: The request clashes with stored state.
- **function** `_insert_audit(conn, actor, action, resource_type, outcome, request_id)`: Insert an audit event using the caller's transaction.
- **function** `audit(engine, actor, action, resource_type, outcome, request_id)`: Append one audit row. Never blocks the request: a failed write is logged (without detail).
- **function** `list_audit(engine, date_from, date_to, limit, offset)`
- **function** `apply_access(engine, identity)`: Role and scopes set by an admin replace the ones in the env file. Fails closed.
- **function** `known_user(user_id)`
- **function** `set_access(engine, admin, user_id, role, scopes, reason, request_id)`
- **function** `review_alert(engine, identity, alert_id, status, note, request_id)`
- **function** `_jobs()`
- **function** `retry_job(engine, identity, job_id, key, jobs, request_id)`: Run one worker job now. The same idempotency key never runs a job twice.


### `backend/app/services/agents_real.py` (106 lines)

U-06 real-data endpoints for the agents' output (PostGIS; loaded by scripts/load_agent_outputs.py).

- **class** `NotLoaded`: The agent outputs have not been loaded into PostGIS yet.
- **function** `_run(conn)`
- **function** `_visible(identity, area_id, release_at)`
- **function** `list_incidents(engine, identity, area_id, limit, offset)`
- **function** `get_incident(engine, identity, incident_id)`
- **function** `area_budget(engine, area_id)`: The router has already checked role and area scope for area_id.
- **function** `buildings(engine, identity, bbox, limit)`


### `backend/app/services/areas_real.py` (136 lines)

Area routes beyond the summary (DEMO_SYNTHETIC=false): area list, values, people, services, validation. The router has already checked role and, for /areas/{area_id}/..., the area scope.

- **function** `_exists(conn, area_id)`
- **function** `list_areas(engine, identity, bbox, limit, offset)`
- **function** `values(engine, area_id, metric, as_of, limit, offset)`
- **function** `people(engine, area_id, identity, as_of)`
- **function** `services(engine, area_id, as_of)`
- **function** `validation(engine, area_id)`


### `backend/app/services/briefs_real.py` (147 lines)

Area briefs (M3-03): a frozen area summary plus source footnotes, printable as plain HTML.

- **function** `_footnotes(source_ids)`
- **function** `_filter_for(payload, identity)`: Remove sections above the reader's role (re-run on every read).
- **function** `create(engine, identity, area_id, as_of)`
- **function** `read(engine, identity, report_id)`
- **function** `to_html(brief)`


### `backend/app/services/facilities_real.py` (119 lines)

Real-data facilities for an area (PostGIS; loaded by scripts/load_facilities.py).

- **class** `NotLoaded`: The facility file has not been loaded into PostGIS yet.
- **function** `loaded(engine)`
- **function** `_cell_damage(engine, area_r8, identity)`: r9 cell -> damage status text, from the released radar results of one r8 area.
- **function** `all_in_scope(engine, identity)`: Every loaded facility in the identity's scope, in one query (used by /map/context).
- **function** `damage_status(item)`: Damage text for one released r9 radar item (None: no detected change in this cell).
- **function** `list_facilities(engine, identity, area_id, kind, limit, offset)`: None when the area id is not an H3 r8/r9 cell or the demo box (router answers 404).


### `backend/app/services/live_real.py` (110 lines)

Real-data alerts and source status (DEMO_SYNTHETIC=false).

- **function** `iso(t)`
- **function** `freshness(last, fresh, aging, now)`
- **function** `_visible(row, identity)`
- **function** `_status_rows(conn)`
- **function** `to_detail(row, status)`
- **function** `list_alerts(engine, identity, area_id, kind, since, limit, offset)`
- **function** `get_alert(engine, identity, alert_id)`
- **function** `status(engine)`


### `backend/app/services/map_context_real.py` (198 lines)

Authenticated map bundle for the Cesium frontend.

- **function** `_centroids(cell_ids)`
- **function** `_night_lights_loaded(engine)`: True once the worker has run the power-loss rule on a night-light history at least once.
- **function** `build(engine, identity, area_id, limit)`: Return the current released, scoped data needed by the map screen.
- **function** `_facilities(rows, damage, identity)`: Facility points and per-incident-area counts, from one query and the damage already read.


### `backend/app/services/public_map_real.py` (27 lines)

Suppressed real-mode public map response.

- **function** `_base()`
- **function** `public_map()`: Return suppression without constructing an engine or querying PostGIS.


### `backend/app/services/radar_catalog.py` (60 lines)

Read-only adapter for the reviewed synthetic radar handoff contract.

- **function** `_manifest()`
- **function** `layer_catalog()`: Return the reviewed layer metadata without adding renderable assets.
- **function** `observation_series(layer_id, area_id)`: Return exact catalogue acquisitions for the supported demo area/layer.


### `backend/app/services/radar_real.py` (292 lines)

Real-data radar adapter (used when DEMO_SYNTHETIC is false).

- **function** `data_root()`
- **function** `_visible(release_at, identity)`
- **function** `_role_ok(identity, min_role)`
- **function** `_catalogue(root_value, layers_mtime, index_mtime)`
- **function** `catalogue()`
- **function** `list_layers(identity)`
- **function** `get_layer(layer_id, identity)`
- **function** `layer_file(layer_id, identity)`: Private COG path and colour kind, only when the layer itself may be shown.
- **function** `downloadable_file(layer_id, file_id, identity)`: Resolve one exact manifest-listed COG filename; never accept a client path.
- **function** `damage(engine, area_id, pass_id, identity)`: r9 radar results inside an area for one run (pass_id = 'A' or a later pass date).
- **function** `series(engine, layer_id, area_id, date_from, date_to, identity)`: Per-pass candidate counts for an r8 area (MetricValue records), plus known gaps.
- **function** `trace(engine, value_id, identity)`: A value with the source records and model runs behind it (Trace contract).


### `backend/app/services/summary_real.py` (321 lines)

Real-data area summary (DEMO_SYNTHETIC=false) for an H3 r8 neighbourhood.

- **class** `Unavailable`: A required input (for example population) is not loaded.
- **function** `weakest(*labels)`
- **function** `_population(path, mtime)`
- **function** `population()`
- **function** `_value(area, metric, low, high, label, sources, date, run, acquired, processed, limitations)`
- **function** `services_from(visible_alerts)`: Power from released "Possible power loss" alerts; water, health and comms stay Unknown.
- **function** `area_summary(engine, area_id, identity, as_of)`: Held (unreleased) records are left out for every role; Admin is not a bypass for the hold or for area scope (doc 07).


### `backend/app/services/synthetic_area.py` (35 lines)

Read-only synthetic contract adapter for the first full-stack slice.

- **function** `enabled()`
- **function** `area_summary(area_id)`
- **function** `source_record(source_id)`


### `backend/app/services/tiles.py` (69 lines)

Render 256 px web-map tiles (EPSG:3857) from the private change COGs.

- **function** `tile_bounds(z, x, y)`
- **function** `colorize(db, valid, kind)`
- **function** `render(cog_path, z, x, y, kind)`
- **function** `valid_tile(z, x, y)`


### `backend/migrations/env.py` (38 lines)

Alembic configuration for reviewed PostGIS migrations.

- **function** `run_migrations_offline()`
- **function** `run_migrations_online()`


### `backend/migrations/versions/0001_initial_postgis.py` (120 lines)

Initial reviewed core schema and private radar artifact metadata.

- **function** `upgrade()`
- **function** `downgrade()`


### `backend/migrations/versions/0002_metric_value_records.py` (34 lines)

Keep the full contract record, its stable id and release time with each metric value.

- **function** `upgrade()`
- **function** `downgrade()`


### `backend/migrations/versions/0003_alerts_and_source_status.py` (60 lines)

Alerts from the worker (fires, possible power loss) and per-source fetch status.

- **function** `upgrade()`
- **function** `downgrade()`


### `backend/migrations/versions/0004_briefs.py` (32 lines)

Stored area briefs (print / offline). Access is re-checked on every read.

- **function** `upgrade()`
- **function** `downgrade()`


### `backend/migrations/versions/0005_audit_reviews_access_jobs.py` (68 lines)

Audit events, alert reviews, role changes and manual job runs.

- **function** `upgrade()`
- **function** `downgrade()`


### `backend/migrations/versions/0006_agent_outputs.py` (77 lines)

U-06: tables for the agents' output (ranking, recommendations, insights, budgets, buildings).

- **function** `upgrade()`
- **function** `downgrade()`


### `backend/migrations/versions/0007_facilities.py` (48 lines)

Facilities (K-03, OpenStreetMap): clinics, hospitals, schools, water and power sites inside Lebanon.

- **function** `upgrade()`
- **function** `downgrade()`


### `backend/tests/conftest.py` (3 lines)

No real database in unit tests: reuse the in-memory stand-in from tests/security.


### `backend/tests/handlers/test_alerts.py` (172 lines)

- **function** `_login_client(monkeypatch)`
- **function** `test_alerts_list_endpoint(monkeypatch)`
- **function** `test_alerts_list_pagination(monkeypatch)`
- **function** `test_alerts_filter_by_area_id(monkeypatch)`
- **function** `test_alerts_filter_by_type(monkeypatch)`
- **function** `test_alerts_filter_by_since(monkeypatch)`
- **function** `test_alerts_invalid_since_returns_422(monkeypatch)`
- **function** `test_alert_detail_endpoint(monkeypatch)`
- **function** `test_alert_detail_not_found(monkeypatch)`
- **function** `test_no_forbidden_words_in_alerts(monkeypatch)`
- **function** `test_alert_labels_are_valid(monkeypatch)`
- **function** `test_alerts_have_required_fields(monkeypatch)`
- **function** `test_alert_types_include_fire_and_power_loss(monkeypatch)`
- **function** `test_unauthorized_returns_401()`


### `backend/tests/handlers/test_areas.py` (128 lines)

- **function** `_login_client(monkeypatch)`
- **function** `test_areas_list_endpoint(monkeypatch)`
- **function** `test_areas_pagination(monkeypatch)`
- **function** `test_area_summary_endpoint(monkeypatch)`
- **function** `test_area_summary_unknown_area(monkeypatch)`
- **function** `test_area_values_endpoint(monkeypatch)`
- **function** `test_area_values_metric_filter(monkeypatch)`
- **function** `test_area_values_unknown_area(monkeypatch)`
- **function** `test_values_no_bare_numbers(monkeypatch)`


### `backend/tests/handlers/test_people_facilities.py` (152 lines)

- **function** `_login_client(monkeypatch)`
- **function** `test_people_endpoint(monkeypatch)`
- **function** `test_people_unknown_area(monkeypatch)`
- **function** `test_services_endpoint(monkeypatch)`
- **function** `test_services_unknown_area(monkeypatch)`
- **function** `test_facilities_endpoint(monkeypatch)`
- **function** `test_facilities_type_filter(monkeypatch)`
- **function** `test_facilities_pagination(monkeypatch)`
- **function** `test_facilities_unknown_area(monkeypatch)`
- **function** `test_no_sensitive_facilities(monkeypatch)`
- **function** `test_people_always_range(monkeypatch)`


### `backend/tests/handlers/test_registry.py` (50 lines)

- **function** `test_registry_calls_registered_handler(monkeypatch)`
- **function** `test_unregistered_path_returns_501(monkeypatch)`
- **function** `test_private_path_requires_auth(monkeypatch)`


### `backend/tests/handlers/test_sources.py` (101 lines)

- **function** `_login_client(monkeypatch)`
- **function** `test_status_endpoint(monkeypatch)`
- **function** `test_sources_list_endpoint(monkeypatch)`
- **function** `test_sources_pagination(monkeypatch)`
- **function** `test_source_detail_endpoint(monkeypatch)`
- **function** `test_source_detail_not_found(monkeypatch)`
- **function** `test_no_sensitive_data_in_responses(monkeypatch)`


### `backend/tests/test_api.py` (163 lines)

- **function** `test_public_and_denials(monkeypatch)`
- **function** `test_role_boundary(monkeypatch)`
- **function** `test_all_contract_paths_registered()`
- **function** `test_readiness_reflects_database(monkeypatch)`
- **function** `test_synthetic_area_and_source_match_canonical_contract(monkeypatch)`
- **function** `test_synthetic_adapter_does_not_serve_as_real_data(monkeypatch, tmp_path)`
- **function** `test_radar_catalogue_exposes_dates_but_no_renderable_pixels(monkeypatch)`
- **function** `test_session_restoration_logout_and_expiry(monkeypatch)`


### `backend/tests/test_load_radar_results.py` (60 lines)

Loader tests. Pure mapping tests always run; the database round trip runs only when CIVISAR_TEST_DATABASE_URL points at a disposable PostGIS with migrations applied.

- **function** `test_candidate_levels_map_to_allowed_classes_and_keep_level()`
- **function** `test_corroborated_only_when_second_satellite_agrees()`
- **function** `test_unknown_has_no_score_and_no_change_is_not_stored()`
- **function** `test_only_schema_allowed_classifications()`
- **function** `test_ids_are_stable()`
- **function** `test_cell_polygon_is_closed()`
- **function** `test_database_constraints_reject_bad_rows()`


### `backend/tests/test_public_real_data.py` (53 lines)

PUBLIC_REAL_DATA: the dashboard has no sign-in (team decision 15 Nov 2026).

- **function** `_mode(monkeypatch, public, synthetic)`
- **function** `test_viewer_is_read_only_coordinator_over_the_demo_box()`
- **function** `test_anonymous_get_passes_auth_only_when_enabled(monkeypatch)`
- **function** `test_writes_and_admin_still_need_sign_in(monkeypatch)`
- **function** `test_synthetic_mode_ignores_the_switch(monkeypatch)`


### `backend/tests/test_radar_artifact.py` (40 lines)

- **function** `sample(tmp_path)`
- **function** `test_synthetic_artifact_passes_offline_gate(tmp_path)`
- **function** `test_artifact_rejects_unsafe_or_unverifiable_input(tmp_path, change)`


## Worker tests


### `worker/tests/loaders/test_boundaries.py` (30 lines)

- **function** `test_load_boundaries_clips_to_demo_box()`
- **function** `test_every_district_has_a_parent()`
- **function** `test_no_empty_geometry()`


### `worker/tests/loaders/test_facilities.py` (63 lines)

- **function** `test_load_facilities_columns()`
- **function** `test_types_map_correctly()`
- **function** `test_status_always_unknown()`
- **function** `test_excluded_tags_never_appear()`
- **function** `test_no_coordinates_skipped()`
- **function** `test_source_and_cell_id()`


### `worker/tests/loaders/test_grid.py` (62 lines)

- **function** `test_grid_columns()`
- **function** `test_cell_ids_are_valid_h3()`
- **function** `test_no_duplicate_cells()`
- **function** `test_parent_r8_matches_h3()`
- **function** `test_count_is_stable()`
- **function** `test_district_join_assigns_ids()`
- **function** `test_outside_district_is_none_not_a_guess()`


### `worker/tests/loaders/test_population.py` (99 lines)

- **function** `_write_synthetic_raster(path)`
- **function** `_write_grid_csv(path, cell_ids)`
- **function** `raster_paths(tmp_path)`
- **function** `grid_path(tmp_path, raster_paths)`
- **function** `test_columns_and_year(raster_paths, grid_path)`
- **function** `test_low_not_above_high(raster_paths, grid_path)`
- **function** `test_outside_cell_is_null_not_zero(raster_paths, grid_path)`
- **function** `test_total_matches_raster_total(raster_paths, grid_path)`


### `worker/tests/loaders/test_source_register.py` (49 lines)

- **function** `_contract_fields()`
- **function** `test_sources_file_loads()`
- **function** `test_every_record_has_all_required_fields()`
- **function** `test_every_record_matches_the_contract_schema()`
- **function** `test_source_ids_are_unique()`
- **function** `test_schema_errors_catch_bad_records()`


### `worker/tests/test_evaluate_nightlights.py` (50 lines)

- **function** `write(path, rows)`
- **function** `series_rows(cell, values, n_pix, n_clear, sat)`
- **function** `test_quiet_cell_is_never_flagged_and_dark_cell_is_flagged(tmp_path)`
- **function** `test_cloudy_nights_make_cells_unknown(tmp_path)`
- **function** `test_agreement_needs_both_satellites_to_flag_the_same_date(tmp_path)`


### `worker/tests/test_fires.py` (46 lines)

- **function** `pt(lat, lon, time, conf, sat)`
- **function** `test_low_confidence_points_are_dropped()`
- **function** `test_nearby_points_within_hours_form_one_event_from_two_satellites()`
- **function** `test_far_apart_or_far_in_time_are_separate_events()`
- **function** `test_a_bridging_point_merges_two_groups()`
- **function** `test_permanent_hot_spot_is_removed_but_a_new_fire_next_to_it_stays()`
- **function** `test_no_event_text_claims_a_cause()`


### `worker/tests/test_firms_feed.py` (45 lines)

- **function** `test_urls_cover_both_satellites_and_reject_unknown_feeds()`
- **function** `test_parse_keeps_only_points_inside_the_box_with_utc_times()`
- **function** `test_current_events_groups_nearby_points_from_the_latest_day()`
- **function** `test_no_points_gives_no_events_and_a_note()`


### `worker/tests/test_live.py` (125 lines)

Live refresh jobs with fakes: no network, no database.

- **function** `write_history(path, rows)`
- **function** `read_dates(path)`
- **function** `fake_store(calls)`
- **function** `test_refresh_without_token_is_unavailable(tmp_path, monkeypatch)`
- **function** `test_refresh_downloads_only_new_nights_and_merges(tmp_path, monkeypatch)`
- **function** `test_refresh_is_capped_for_an_old_or_missing_history(tmp_path, monkeypatch)`
- **function** `test_nightlights_failure_keeps_running_power_loss(monkeypatch)`
- **function** `feature(date, track, frame, direction)`
- **function** `test_radar_check_records_new_passes(monkeypatch)`
- **function** `test_radar_check_up_to_date_and_failure(monkeypatch)`
- **function** `test_agents_run_in_order_and_at_most_hourly(tmp_path, monkeypatch)`
- **function** `test_agents_unavailable_without_inputs(tmp_path, monkeypatch)`
- **function** `test_changed_detects_new_data_only()`


### `worker/tests/test_nightlights.py` (43 lines)

- **function** `nights(values, clear, start)`
- **function** `test_flat_series_is_no_change()`
- **function** `test_two_clear_dark_nights_flag_possible_power_loss()`
- **function** `test_one_clear_night_is_unknown_not_a_guess()`
- **function** `test_too_few_baseline_nights_is_unknown()`
- **function** `test_dark_baseline_is_unknown()`
- **function** `test_cloudy_and_missing_nights_do_not_count_in_baseline()`
- **function** `test_three_nights_one_dip_is_not_flagged()`


### `worker/tests/test_power_loss.py` (50 lines)

- **function** `nights(values, start, clear)`
- **function** `pair(recent_values, history_len)`
- **function** `test_both_satellites_flag_gives_corroborated_possible_power_loss()`
- **function** `test_one_satellite_flag_is_low_confidence_and_not_corroborated()`
- **function** `test_a_flag_next_to_an_unknown_satellite_stays_low()`
- **function** `test_no_flag_is_no_change_and_nothing_assessable_is_unknown()`
- **function** `test_events_have_the_alert_fields_and_skip_quiet_cells()`


### `worker/tests/test_services.py` (38 lines)

- **function** `test_query_has_demo_box_and_product()`
- **function** `test_parse_keeps_missing_download_link_as_none()`
- **function** `test_search_stops_when_page_is_short_and_manifest_counts()`
- **function** `test_start_and_end_dates_become_a_temporal_range()`


### `worker/tests/test_strike_runner.py` (59 lines)

- **function** `test_ucdp_json_keeps_dated_events_with_coordinates()`
- **function** `test_csv_events_skip_bad_rows()`
- **function** `test_loader_accepts_the_real_damage_table_columns(tmp_path)`
- **function** `test_runner_reports_enrichment_from_csv_files(tmp_path)`


### `worker/tests/test_strike_tests.py` (40 lines)

- **function** `make_cells(n_near, n_far, p_near, p_far, seed)`
- **function** `test_enrichment_found_when_near_cells_are_flagged_more_often()`
- **function** `test_no_enrichment_when_flags_are_random()`
- **function** `test_too_few_cells_is_insufficient_not_a_number()`
- **function** `test_is_near_uses_distance_in_km()`


### `worker/tests/test_worker.py` (22 lines)

- **function** `test_no_invented_measurements()`
- **function** `test_version_mismatch_never_claims_damage()`


## Worker (jobs, loaders, agents)


### `worker/__init__.py` (2 lines)

_(package marker or data only)_


### `worker/agents/__init__.py` (3 lines)

Rule-based CIVISAR agents (doc 24, doc 25 U-05). They read computed tables only, never invent numbers, and report missing data as unknown.


### `worker/agents/assistant.py` (162 lines)

Decision assistant, rules only (doc 24 section 7, doc 25 U-05). "CIVISAR assistant".

- **function** `_date(t)`
- **function** `choose(item, f, alerts, role)`: Playbooks in priority order, at most 3, verification always offered.
- **function** `situation(item, alerts, sources)`
- **function** `next_review(alerts, sources, now)`
- **function** `advise(item, f, alerts, sources, role, now)`
- **function** `main(argv)`


### `worker/agents/budget.py` (117 lines)

Rebuild budget and duration estimator (doc 24 section 9, doc 25 U-05). Planning indication only.

- **function** `load_assumptions(path)`
- **function** `floor_areas(table)`: {class: {"residential"/"non_residential": {"low": m2, "high": m2}}} for candidate cells.
- **function** `estimate(areas, a, scope)`: scope: "per_neighbourhood" or "whole_demo_box" (selects the crew numbers).
- **function** `area_budget(table, area_id, assumptions)`
- **function** `main(argv)`


### `worker/agents/inputs.py` (115 lines)

Shared inputs for the agents: per-neighbourhood (H3 r8) facts from the building table, plus the published alerts and source status (worker/publish.py). Nothing here invents a value: a fact that cannot be computed is None, and the agents report it as unknown.

- **class** `AreaFacts`
- **function** `area_people(population)`: People per H3 r8 area from the population file (K-04: cell_id r9, pop_low, pop_high).
- **function** `area_facts(table, population)`: One AreaFacts per r8 area of the building table (pipelines/buildings/table.py).
- **function** `load_published(directory)`: (alerts, sources by id) from worker.publish output; empty when not published.
- **function** `source_ok(sources, name)`
- **function** `parse_time(value)`
- **function** `load_population(path)`: K-04 population file, or None when it is not there (people then stay unknown).
- **function** `load_table(path)`
- **function** `as_json(obj)`


### `worker/agents/insights.py` (115 lines)

Insights agent (doc 24 section 6.2): short template sentences built only from computed values.

- **function** `_insight(text, values, sources, date)`
- **function** `insights(ranking, facts, alerts, sources)`
- **function** `main(argv)`


### `worker/agents/publish_agents.py` (131 lines)

U-06: publish the agents' output for the API (doc 25). The API reads these files; it computes nothing.

- **function** `_write(path, obj)`
- **function** `radar_release(out)`
- **function** `building_features(table, base_path)`: GeoJSON features per r8 area. Geometry from U-01 (WGS84, 6 decimals). Column-wise for speed.
- **function** `publish_agents(out_dir, table_path, base_path, now, population_path)`


### `worker/agents/ranking.py` (186 lines)

Ranking agent (doc 24 section 6.1): orders incidents by a transparent 0-100 score.

- **function** `load_config(path)`
- **function** `part(status, value, detail)`: status: known, unknown or not_applicable; value 0-1 when known.
- **function** `incidents(alerts, facts)`
- **function** `score_parts(inc, f, area_alerts, sources, cfg, now)`
- **function** `rank(alerts, facts, sources, cfg, now)`
- **function** `main(argv)`


### `worker/alerts.py` (8 lines)

- **function** `firms_events()`
- **function** `black_marble()`
- **function** `ioda_outage()`
- **function** `corroborate()`


### `worker/evaluation/__init__.py` (2 lines)

Evidence tests for the damage model (task M1-04, model C). Owner: Thanoban.


### `worker/evaluation/events.py` (45 lines)

Event point loaders for the strike tests (task M1-04, model C). Standard library only.

- **function** `from_ucdp_json(payload, start, end)`: Parse a UCDP GED API response (`{"Result": [{...}]}`); keep events inside [start, end] dates.
- **function** `from_csv(lines, lat, lon, date, start, end)`: Parse a CSV export with latitude/longitude columns (UCDP GED download or similar).


### `worker/evaluation/run_strike_tests.py` (56 lines)

Run the strike-enrichment tests on Udula's damage table and a list of events (task M1-04).

- **function** `load_cells(path, id_col, class_col, district_col, lat_col, lon_col, flagged_classes)`
- **function** `main(argv)`


### `worker/evaluation/strike_tests.py` (72 lines)

Strike-enrichment test for the damage model (task M1-04, model C). Standard library only.

- **class** `Cell`
- **class** `Event`
- **function** `_km(lat1, lon1, lat2, lon2)`
- **function** `is_near(cell, events, near_km)`
- **function** `_share(cells)`
- **function** `strike_enrichment(cells, events, near_km)`


### `worker/geodata.py` (12 lines)

- **function** `area_grid()`
- **function** `ingest_sources()`
- **function** `population_baseline()`
- **function** `facility_inventory()`
- **function** `service_impacts()`
- **function** `shelter_candidates()`
- **function** `local_routes()`
- **function** `movement_trend()`


### `worker/interfaces.py` (26 lines)

- **class** `SceneManifest`
- **function** `compare_versions(before, after)`: True only if a future validated harmonization can be considered; never proof of comparability.
- **function** `validate_manifest(scene)`
- **function** `no_external_data(path)`


### `worker/jobs.py` (169 lines)

Worker jobs (M3-04): call Thanoban's M1-04 functions and store alerts and source status.

- **function** `now_utc()`
- **function** `fire_release_delay()`: Hours between detection and release to signed-in roles (team decision; default 0).
- **function** `alert_id(kind, area, start)`
- **function** `fire_alert(event, processed_at, snapshot_id)`: Alert row from a FireEvent (worker.services.fires). Neighbourhood level only.
- **function** `power_alert(event, processed_at, snapshot_id)`: Alert row from a power_loss_events() item; cells are H3 ids (r8 parent is published).
- **function** `store(engine, source_id, alerts, acquired_at, detail, replace_type)`: Upsert the alerts. With `replace_type`, alerts of that type missing from this successful run are removed so the map shows the current picture; alerts someone has reviewed are kept.
- **function** `record_failure(engine, source_id, error)`: Keep the last good alerts; only note the failed attempt (shown as Cached by the API).
- **function** `run_fires(engine, current_events)`
- **function** `run_power_loss(engine, history_path)`: Night-light alerts from Thanoban's per-cell history file (NIGHTLIGHT_HISTORY).
- **function** `prune(engine, audit_days)`: Daily retention (doc 07): audit rows older than 30 days and briefs past their expiry.


### `worker/live.py` (212 lines)

Live refresh jobs for the scheduler: night-light history, new NISAR passes, agents.

- **function** `last_night(history_path)`: Newest night in the per-cell history file, or None if the file is missing or empty.
- **function** `token_file()`: Path of a file holding the Earthdata token, writing EARTHDATA_TOKEN to the work dir if set.
- **function** `merge_history(history_path, new_path)`: Add the new nights to the history; rows for a night present in both come from the new file.
- **function** `refresh_history(history_path, today, builder)`: Download only the nights newer than the last one in the history, then merge them in.
- **function** `_run_builder(days, token, work, out)`
- **function** `run_nightlights(engine, history_path, refresher)`: Refresh the history (when a token is set), then run the power-loss rule on it.
- **function** `loaded_through()`: Newest NISAR pass already processed (env override, else the newest slider folder).
- **function** `check_radar(engine, search)`: Look for NISAR GCOV passes on the demo track/frame newer than the loaded ones.
- **function** `_py(*args)`
- **function** `refresh_agents(force, run, clock)`: Republish damage and alerts, rerun the agents and reload their output (at most once an hour).
- **function** `changed(result, previous)`: True when a job's alert count differs from its last run (so the agents need a rerun).


### `worker/loaders/__init__.py` (1 lines)

_(package marker or data only)_


### `worker/loaders/boundaries.py` (204 lines)

Lebanon administrative boundaries loader

- **function** `_clean(value)`
- **function** `_detect_level(row)`
- **function** `_standardize(frame)`
- **function** `_read_source(source)`
- **function** `_clip_to_demo(frame)`
- **function** `_simplify_to_limit(frame, max_bytes)`
- **function** `_write_manifest(row_count)`
- **function** `load_boundaries(source, write_outputs)`: Load Lebanon governorate/district boundaries clipped to the demo box.


### `worker/loaders/config.py` (47 lines)

Configuration for the Lebanon administrative boundaries loader


### `worker/loaders/facilities.py` (249 lines)

OpenStreetMap facilities loader (Kisara K-03).

- **function** `_is_excluded(tags)`: True if the OSM element carries an excluded tag.
- **function** `_type_from_tags(tags)`: Return one of hospital/clinic/school/water/power, or None.
- **function** `_element_lat_lon(element)`: Best-effort lat/lon for a node/way/relation element.
- **function** `_parse_elements(elements)`: Convert Overpass elements into facility row dicts.
- **function** `_overpass_query(west, south, east, north)`: Build an Overpass QL query for the demo box.
- **function** `_fetch_overpass(west, south, east, north)`: Query the Overpass API and return its parsed JSON response.
- **function** `load_facilities(source)`: Load facilities as a list of dicts.
- **function** `_counts_by_type(rows)`
- **function** `_write_csv(rows, path)`
- **function** `_write_manifest(counts, total, path, query_note)`
- **function** `load_facilities_file(source, output, manifest_path)`: Load facilities and write data/local/facilities.csv + manifest.


### `worker/loaders/grid.py` (173 lines)

H3 resolution-9 grid builder (Kisara K-02).

- **function** `_load_boundary_polygons(path)`: Return list of dicts with admin_id, name_en, level, shapely geometry.
- **function** `_shape_or_none(geom)`: Return a shapely geometry for a GeoJSON geometry, or None if invalid.
- **function** `_cells_in_box(west, south, east, north, resolution)`: H3 cells whose centre falls inside the WGS84 box (lng, lat).
- **function** `build_grid(boundaries_path, box, resolution)`: Build the res-9 grid for the demo box.
- **function** `_write_csv_gz(rows, path)`
- **function** `_write_manifest(cell_count, path)`
- **function** `build_grid_file(boundaries_path, output, manifest_path)`: Build grid and write data/local/grid_r9.csv.gz + data/manifests/grid.json.


### `worker/loaders/population.py` (208 lines)

Population-per-cell loader (Kisara K-04).

- **function** `_read_grid(grid_path)`: Read cell_id, lat, lon from the K-02 grid CSV.
- **function** `_cell_polygon(cell_id)`: H3 cell boundary as a shapely Polygon (lng, lat).
- **function** `_bounds_intersect(geom_bounds, src_bounds)`: True if geometry bounds overlap raster bounds.
- **function** `_zonal_sum(src, geom)`: Sum raster band values inside a geometry. None if no overlap.
- **function** `load_population(constrained_path, unconstrained_path, grid_path)`: Load population per H3 res-9 cell as a DataFrame.
- **function** `_write_csv_gz(df, path)`
- **function** `_write_manifest(df, path)`
- **function** `load_population_file(constrained_path, unconstrained_path, grid_path, output, manifest_path)`: Load population and write data/local/population.csv.gz + manifest.


### `worker/loaders/sources.py` (67 lines)

Source register loader (Kisara K-05).

- **function** `schema_errors(record)`: Contract errors for one record (empty when it matches SourceRecord).
- **function** `_contract_fields()`
- **function** `load_sources()`: Load and validate the source register.


### `worker/main.py` (34 lines)

- **function** `run_once()`


### `worker/publish.py` (166 lines)

Publish the ML outputs as small JSON artifacts the backend can serve (ML wiring step).

- **function** `_clean(value)`
- **function** `_read_table(path)`
- **function** `_iso(moment)`
- **function** `_end_date(pair)`: `2026-06-24..2026-07-18` gives the end of the after period, midnight UTC.
- **function** `_flag(value)`
- **function** `damage_artifacts(rows, processed_at)`: Return (damage.json, values.json) from the NISAR damage table. Scores are anomaly scores.
- **function** `alert_record(kind, area, detected, satellites, product, sources, processed_at, run, title)`
- **function** `power_loss_alerts(history_path, processed_at)`
- **function** `fire_alerts(processed_at)`
- **function** `publish(out_dir, damage, history, fires, now)`


### `worker/radar.py` (28 lines)

- **function** `discover_scenes(metadata_only)`
- **function** `process_gcov(before, after)`
- **function** `process_gslc(*args, **kwargs)`
- **function** `process_gunw(*args, **kwargs)`
- **function** `calculate_coherence(*args, **kwargs)`
- **function** `export_cog(*args, **kwargs)`


### `worker/scheduler.py` (81 lines)

Worker timer (M3-04). Real-data mode only; synthetic mode keeps `python -m worker.main --once`.

- **function** `history()`
- **function** `run_once(engine, agents)`
- **function** `_print(result)`
- **function** `main(argv)`


### `worker/services/__init__.py` (2 lines)

Night-light and fire models (task M1-04). Owner: Thanoban. Small data only.


### `worker/services/blackmarble_history.py` (166 lines)

Build the per-cell night-light history for the demo box (task M1-04, model A input).

- **function** `cmr_granules(short_name, start)`
- **class** `_NoRedirect`
- **method** `_NoRedirect.redirect_request(self, *args, **kwargs)`
- **function** `download(url, path, token)`: Fetch with the Earthdata bearer token; follow a signed redirect without the token.
- **function** `crop_rows(path, cell_index, n_cells, window)`
- **function** `main(days)`


### `worker/services/cmr.py` (91 lines)

Find Black Marble granules for the demo box with NASA's CMR search API.

- **class** `Granule`
- **function** `build_query(short_name, bbox, start, end, page_size, page_num)`
- **function** `_day(value, suffix)`: Accept YYYY-MM-DD or a full timestamp; empty stays empty (open-ended).
- **function** `parse_response(short_name, payload)`
- **function** `search(short_name, bbox, start, end, max_pages, fetch)`: Return granules newest first. `fetch(url) -> dict` can be replaced in tests.
- **function** `_fetch(url)`
- **function** `manifest(granules)`


### `worker/services/discover_nightlights.py` (33 lines)

Write data/manifests/nightlights_granules.json listing Black Marble granules for the demo box.

- **function** `main(argv)`


### `worker/services/evaluate_nightlights.py` (108 lines)

Run the night-light rule on the real per-cell history and measure its false-alarm rate.

- **function** `load(path)`
- **function** `evaluate(series, holdout)`
- **function** `agreement(series, holdout)`: Compare single-satellite flags with the rule "both satellites flag the same cell on the same date".
- **function** `main(argv)`


### `worker/services/fires.py` (98 lines)

Fire event model (task M1-04, model B). Standard library only.

- **class** `FirePoint`
- **class** `FireEvent`
- **function** `_when(value)`
- **function** `_km(a, b)`
- **function** `_cell(p)`
- **function** `permanent_spots(baseline, min_days)`: Grid cells with detections on at least `min_days` different days in the baseline period.
- **function** `keep(points, permanent)`
- **function** `cluster(points)`: Single-link grouping: a point joins an event if it is within 1 km and 12 h of any member.
- **function** `_event(group)`
- **function** `fire_events(points, baseline)`


### `worker/services/firms_feed.py` (66 lines)

Live fire points from NASA FIRMS public CSV files (task M1-04, model B input).

- **function** `feed_url(satellite, window)`
- **function** `_time(row)`
- **function** `parse_points(lines, satellite, bbox)`
- **function** `fetch_points(satellite, window, bbox, opener)`: Download one feed and keep only the points inside `bbox` (streamed, not stored).
- **function** `current_events(bbox, fetch)`: Fire events for the latest day in the 7-day feeds, with the 7-day points as the baseline.


### `worker/services/nightlights.py` (73 lines)

Night-light power-loss rule (task M1-04, model A). Pure functions, standard library only.

- **class** `Night`
- **class** `Assessment`
- **function** `_usable(nights)`
- **function** `baseline(history, nights)`: Median radiance of the latest clear nights in `history` (oldest first).
- **function** `assess(history, recent)`


### `worker/services/power_loss.py` (79 lines)

Callable night-light power-loss function for the alert plumbing (task M1-04, model A).

- **class** `CellPowerLoss`
- **function** `combine(cell, by_satellite)`: `by_satellite` maps a satellite name to (history, recent nights), oldest first.
- **function** `power_loss_events(series, recent_nights)`: Alert events for every cell flagged on its latest nights.


## Pipelines (radar and buildings processing)


### `pipelines/__init__.py` (1 lines)

_(package marker or data only)_


### `pipelines/buildings/__init__.py` (1 lines)

_(package marker or data only)_


### `pipelines/buildings/base.py` (176 lines)

U-01: building footprints and types for the demo box (doc 25).

- **function** `use_of(tag)`
- **function** `parse_levels(value)`: OSM building:levels as a number; junk or negative values become None.
- **function** `_polygonal(g)`
- **function** `build(table, box)`: table: columns id, building, building_levels, geom (WKB, WGS84). Returns rows and counts.
- **function** `run(src, out_path, manifest_path)`
- **function** `main(argv)`


### `pipelines/buildings/height_check.py` (190 lines)

U-03: check building heights against known heights and calibrate the GHSL ranges (doc 25).

- **function** `references(base, heights)`: Buildings with a known OSM level count and a GHSL value.
- **function** `fold_of(area)`
- **function** `_band(values, edges)`
- **function** `fit(df, q_lo, q_hi, use_footprint)`
- **function** `predict(table, ghsl_m, footprint_m2)`: (n, 3) array of mid, low, high; NaN where no row applies.
- **function** `scores(ref, mid, low, high)`
- **function** `cross_validate(df, q_lo, q_hi, use_footprint)`
- **function** `by_levels(df, mid, low, high)`
- **function** `run(base_path, heights_path, out_path)`
- **function** `main(argv)`


### `pipelines/buildings/heights.py` (239 lines)

U-02: building height ranges for the demo box (doc 25, doc 24 section 15).

- **function** `height_range(osm_levels, ghsl_m, use)`: (low, high, source) for one building, in the fixed priority order.
- **function** `_half_up(x)`
- **function** `floors(low_m, high_m, osm_levels)`: Floor range. OSM levels are used as tagged (2.5 -> 2 to 3); otherwise height / 3 m.
- **function** `match_obat(buildings_wkb, obat)`: For each building: mean GHSL height (weighted by OBAT footprint area), majority use, epoch.
- **function** `build(base, obat, calibration)`: calibration: the U-03 table (pipelines/buildings/height_check.py). With it, GHSL heights use the calibrated middle value and range for their band instead of the fixed minus 3 / plus 4.5 m.
- **function** `load_obat(path, box, margin)`
- **function** `sha256(path)`
- **function** `run(base_path, obat_csv, out_path, manifest_path, calibration_path)`
- **function** `main(argv)`


### `pipelines/buildings/table.py` (176 lines)

U-04: the building table, one row per building (doc 25, doc 24 section 15.1). The agents read it.

- **function** `residential_mask(use, use_ghsl)`
- **function** `spread(total, weights)`: Whole people per building, proportional to weights, summing exactly to round(total).
- **function** `add_residents(df, population)`
- **function** `build(base, heights, damage, population)`
- **function** `load_population(path)`
- **function** `sha256(path)`
- **function** `run(base_p, heights_p, damage_p, pop_p, out_p, manifest_p)`
- **function** `main(argv)`


### `pipelines/radar/__init__.py` (1 lines)

_(package marker or data only)_


### `pipelines/radar/nisar/__init__.py` (1 lines)

_(package marker or data only)_


### `pipelines/radar/nisar/change_images.py` (116 lines)

M1-02: map-ready change images (Cloud-Optimized GeoTIFF) for the NISAR layer and time slider.

- **function** `write_cog(path, db, mask, ref)`
- **function** `main(argv)`


### `pipelines/radar/nisar/coherence.py` (132 lines)

M1-02 (stretch): HH coherence on the 20 m GCOV crop grid.

- **function** `window_in(x, y, transform, shape, fy, fx)`: Rows/cols of a finer grid (fy x fx pixels per 20 m pixel) covering the crop exactly.
- **function** `valid_mask(m)`
- **function** `event_coherence(f1, f2, transform, shape)`
- **function** `before_coherence(f, transform, shape)`
- **function** `write(path, arr, ref)`
- **function** `main()`


### `pipelines/radar/nisar/crop.py` (146 lines)

M1-01: crop a NISAR GCOV file to the demo box and write one GeoTIFF per term.

- **function** `find_grid_group(h5, frequency)`: The GCOV grid group holding x/y coordinates and covariance terms.
- **function** `epsg_of(grid)`
- **function** `aoi_window(x, y, bbox, epsg)`: Row/column slices covering the WGS84 box in the product grid (edges densified).
- **function** `crop_file(src, out_dir, scene, bbox)`
- **function** `sha256(path)`
- **function** `main(argv)`


### `pipelines/radar/nisar/discover.py` (233 lines)

M1-01: find every NISAR scene for the demo track/frame and write a versioned manifest.

- **function** `load_config(path)`
- **function** `maturity_of(collection_name)`: BETA / PROVISIONAL / V1 from the CMR collection name.
- **function** `search_asf(cfg, product, timeout)`: Raw ASF features for one product level over the AOI box.
- **function** `to_record(feature)`
- **function** `on_demo_track(rec, cfg)`
- **function** `_in(date, window)`
- **function** `assign_tier(rec, cfg)`
- **function** `pick_version(versions)`: Highest maturity, then newest processing. All versions stay in the manifest.
- **function** `missing_passes(dates)`: Expected 12-day repeat dates between the first and last pass with no product.
- **function** `build_manifest(features, cfg)`
- **function** `main(argv)`


### `pipelines/radar/nisar/download.py` (142 lines)

M1-01: get the selected NISAR GCOV scenes for chosen tiers and crop them to the demo box.

- **function** `selected_scenes(manifest, tiers, products)`
- **function** `login()`
- **function** `fetch_full(ea, scene)`
- **function** `load_index()`
- **function** `main(argv)`


### `pipelines/radar/nisar/evaluate.py` (128 lines)

M1-03: collect the NISAR model's test results and write the hand-off manifests.

- **function** `strike_context(cells, events)`: Candidate rate near vs far from recorded events. Association only, not ground truth.
- **function** `main(argv)`


### `pipelines/radar/nisar/export_contract.py` (297 lines)

M1-03 hand-off: NISAR results as the team's contract records (docs/contracts/openapi.yaml).

- **function** `load_spec()`
- **function** `validator(spec, name)`
- **function** `iso(ts)`
- **function** `plus_delay(ts)`
- **function** `area_metrics(cells, metric_date, acquired_at, processed_at, run_id, source_ids, with_s1, tag)`: MetricValue rows per H3 r8 area from r9 cells (aggregation only, never single cells).
- **function** `missing_intervals(dates, step_days)`: Group missing 12-day passes into intervals (never interpolated).
- **function** `layer_records(change_index, crops, scenes, source_ids)`
- **function** `source_records(scenes, crops, s1, accessed)`
- **function** `validate_all(spec, name, records)`
- **function** `write(path, records)`
- **function** `main()`


### `pipelines/radar/nisar/features.py` (142 lines)

M1-02: per-cell radar change features from cropped GCOV GeoTIFFs.

- **function** `read_grid(path)`
- **function** `check_same_grid(paths)`: All dates must share one grid. Registration offsets are checked separately.
- **function** `mean_power(paths)`: Mean linear power over valid dates, and the count of valid dates per pixel.
- **function** `to_db(power)`
- **function** `pixel_features(before_hh, before_hv, after_hh, after_hv)`: Inputs are mean linear power. Outputs are dB differences (after minus before).
- **function** `_smooth_profile(values, window)`: Fill gaps by interpolation, then a centred running median.
- **function** `destripe(change, sample, window)`: Remove smooth column-wise then row-wise trends in a change image.
- **function** `pixel_cells(transform, shape, crs, where, res)`: H3 cell (as uint64) for each pixel centre where `where` is True; 0 elsewhere.
- **function** `cell_table(cells, built, feats, pixel_area_m2, incidence)`: One row per built-up H3 cell with median features and coverage counts.


### `pipelines/radar/nisar/model.py` (184 lines)

M1-02: unsupervised anomaly model for candidate damage per H3 cell.

- **class** `FitResult`
- **function** `quiet_cells(cells, events, radius_km)`: True where no reported event (lat, lon) lies within radius_km of the cell centre.
- **function** `spatial_blocks(cells, block_res)`
- **function** `split_blocks(blocks, seed, holdout_share)`
- **function** `usable_features(cells)`
- **function** `fit_and_score(cells, quiet, seed, method)`
- **function** `classify(cells, X, feats, thresholds, tail_ok)`
- **function** `wilson(k, n, z)`
- **function** `holdout_false_alarms(cells, fit)`: Share of untouched quiet hold-out cells above each training threshold.


### `pipelines/radar/nisar/process.py` (288 lines)

M1-02: tier A run — crops -> QA checks -> cell features -> anomaly model -> damage table.

- **function** `load_ucdp_events(path, start, end)`: Lebanon UCDP events with exact locations between the before and after passes.
- **function** `load_terrain_mask(ref)`: Layover, shadow and steep-slope mask from terrain.py (built on first use).
- **function** `water_mask(index)`: Water from mean HV over every cropped date (water is dark and stable in HV).
- **function** `tier_paths(index, tier, term)`
- **function** `built_mask(buildings, ref_path)`
- **function** `validity(index, scenes, shape)`: GCOV mask: 0 = partially focused / invalid, 255 = outside; anything else is valid.
- **function** `incidence_grid(raw_h5, ref_path)`: Incidence angle at ~500 m height from the radarGrid cube, interpolated to the crop grid.
- **function** `version_check(index, built, valid)`: Per-date median dB on built-up and on all valid pixels, grouped by product maturity.
- **function** `banding_check(d_hh, valid)`: Column- and row-wise median of the HH change; large swings suggest stripes or ramps.
- **function** `main(argv)`


### `pipelines/radar/nisar/s1_check.py` (218 lines)

M1 stretch: independent Sentinel-1 cross-check of the NISAR damage candidates.

- **function** `search(window)`
- **function** `granule_files(items)`: date -> list of VV/VH GeoTIFF URLs (HTTPS).
- **function** `plan()`
- **function** `download(manifest)`
- **function** `date_mosaic(date, pol, ref)`: Mean of all bursts of one date and polarization, reprojected onto the NISAR crop grid.
- **function** `period_mean(dates, pol, ref)`
- **function** `robust_z(v)`
- **function** `cross_check(buildings)`
- **function** `main(argv)`


### `pipelines/radar/nisar/terrain.py` (115 lines)

M1-02: terrain mask from NASADEM: radar layover, radar shadow and steep slopes -> Unknown.

- **function** `dem_on_grid(ref)`
- **function** `los_on_grid(raw_h5, ref)`: East/north line-of-sight components and incidence angle (deg) on the crop grid.
- **function** `terrain_mask(raw_h5, ref)`
- **function** `classify_terrain(dem, lx, ly, inc, px)`: Mask from a north-up DEM (rows run south), line-of-sight east/north parts and incidence.
- **function** `main()`


## Frontend (React + Cesium)


### `frontend/eslint.config.js` (15 lines)

_(package marker or data only)_


### `frontend/src/app/App.preview.test.tsx` (19 lines)

_(package marker or data only)_


### `frontend/src/app/App.test.tsx` (32 lines)

_(package marker or data only)_


### `frontend/src/app/App.tsx` (22 lines)

- **function** `App()`: Two public routes, no sign-in: the landing page and the dashboard (labelled sample data). */


### `frontend/src/app/usePageStyle.ts` (17 lines)

- **function** `usePageStyle(css: string, id: string)`: Adds a page's stylesheet while the page is mounted and removes it on unmount. The landing page and the dashboard use different designs with overlapping class names, so each route brings only its own CSS (imported with Vite's `?inline`).


### `frontend/src/components/Evidence.tsx` (10 lines)

- **function** `EvidenceLabel({label}:{label:string})`
- **function** `DataAge({freshness,cached}:{freshness:string;cached:boolean})`
- **function** `SystemState({kind,message}:{kind:'loading'|'error'|'empty'|'stale'|'unavailable';message:str)`


### `frontend/src/components/Icons.tsx` (34 lines)

Stroke icons used across the app (same set as the mockup).

- **type** `IconName`
- **function** `Icon({ name, size = 20 }: { name: IconName; size?: number })`
- **function** `Logo()`


### `frontend/src/config/runtime.test.ts` (10 lines)

_(package marker or data only)_


### `frontend/src/config/runtime.ts` (19 lines)

- **type** `PreviewEnvironment`
- **function** `isLocalPreview(environment: PreviewEnvironment)`: Local-only preview. Production builds cannot enable it with a VITE value. */


### `frontend/src/features/landing/Landing.tsx` (25 lines)

- **function** `Landing()`: Public landing page: 3D Earth story, sections and links into the dashboard (/map). No sign-in. */


### `frontend/src/features/landing/landingScene.js` (386 lines)

RescueForce landing scene: three.js Earth, scroll-driven dive to Khiam, fire and smoke, cards and reveals. Ported from docs/design/rescueforce-landing-mockup.html. Plain JS on purpose (DOM-heavy scene code); typed entry point in landingScene.d.ts.

- **function** `initLanding(root, navigate)`: Starts the scene inside `root`. `navigate(path)` routes in-app links. Returns a cleanup function. */


### `frontend/src/features/map/MapScreen.tsx` (247 lines)

- **function** `storedToken()`
- **type** `MapCtx`
- **function** `MapScreen()`: The dashboard. Public, no sign-in. Without a Cesium token it runs on flat ground; the token box opens only from the menu. */
- **function** `TokenBox({ onDone }: { onDone: (t: string | null)`


### `frontend/src/features/map/SourcesPanel.test.tsx` (56 lines)

_(package marker or data only)_


### `frontend/src/features/map/SourcesPanel.tsx` (56 lines)

- **type** `SourceCatalogueState`
- **function** `acquisition(record: SourceRecord)`
- **function** `publicUrl(value: string)`
- **function** `SourcesPanel({ catalogue, onClose }: { catalogue: SourceCatalogueState; onClose: ()`


### `frontend/src/features/map/analysis.test.ts` (30 lines)

_(package marker or data only)_


### `frontend/src/features/map/analysis.ts` (96 lines)

Pure helpers: distances, ranges and the per-incident impact analysis. No Cesium here, so it is unit-testable.

- **function** `dist`
- **function** `fmt`
- **function** `rng`
- **function** `fmtM`
- **function** `addHours`
- **function** `passIndex`
- **function** `visibleAt`
- **type** `Hazard`
- **type** `Analysis`
- **function** `analyse(d: MapData, inc: Incident, passIdx: number)`
- **type** `PathStats`
- **function** `pathStats(d: MapData, p: Path, passIdx: number)`: Marks the parts of a road route that pass close to a visible damage candidate. */
- **function** `runs(pts: LonLat[], near: boolean[])`: Splits a path into runs of "clear" and "near damage" segments. */
- **function** `rawPaths(d: MapData)`
- **function** `dms(v: number, pos: string, neg: string)`: Decimal degrees to D°MM′SS.S″ */


### `frontend/src/features/map/engine.ts` (624 lines)

CesiumJS map engine: globe, terrain, OSM buildings, overlays, fire/damage effects, camera flights. React owns the UI state and calls into this class; the class owns every Cesium object. Ported from docs/design/civisar-3d-map-mockup.html (the UI source of truth).

- **function** `css`
- **function** `reduceMotion`
- **type** `BuildingInfo`
- **type** `EngineEvents`
- **type** `Tagged`
- **type** `FxSystem`
- **type** `Particle`
- **function** `canvas(w: number, h = w)`
- **function** `radial(stops: [number, string][], size = 128)`
- **function** `ringImg()`
- **function** `pinImg(rank: number, color: string)`
- **function** `badgeImg(letter: string, shelter = false)`
- **function** `fxImages()`
- **function** `square(lon: number, lat: number, m: number)`
- **function** `ring`
- **function** `circle(lon: number, lat: number, r: number, n = 72)`
- **function** `FONT`
- **function** `label(text: string, o: Partial<C.LabelGraphics.ConstructorOptions> = {})`
- **function** `buildingStyle(alpha: number)`
- **function** `ESRI`
- **function** `REGION`
- **function** `cinematic`
- **class** `MapEngine`


### `frontend/src/features/map/panels.test.tsx` (51 lines)

_(package marker or data only)_


### `frontend/src/features/map/panels.tsx` (347 lines)

- **type** `LeftKey`
- **type** `RightView`
- **type** `Tab`
- **function** `Ev`
- **function** `Dmg`
- **function** `Note`
- **function** `Head({ kicker, title, onClose }: { kicker: string; title: string; onClose: ()`
- **function** `KBtn`
- **function** `Copy({ text }: { text: string })`
- **function** `HzTags({ hz }: { hz: Hazard[] })`
- **function** `Legend({ onClose }: { onClose: ()`
- **function** `fmtAcq`: Satellite acquisition time (not the processing time): "2026-11-14 10:20 UTC" or a plain date. */
- **function** `money(low: number, high: number, unit: string)`: Money range in readable units: US$0.40–4.27 billion. Sample data keeps its own unit. */
- **function** `fmtMonths`
- **function** `AssistantBlock({ a, weak }: { a: Assistant; weak: boolean })`
- **function** `RightPanel({ ctx, open, view, setView, onClose }: { ctx: MapCtx; open: boolean; view: Right)`
- **function** `IncidentPanel({ ctx, tab, setTab, onClose }: { ctx: MapCtx; tab: Tab; setTab: (t: Tab)`
- **function** `BuildingDetail({ ctx, b, back, onClose }: { ctx: MapCtx; b: BuildingInfo; back: ()`
- **function** `ShelterDetail({ ctx, id, back, onClose }: { ctx: MapCtx; id: string; back: ()`
- **function** `LeftPanel({ ctx, k, onClose }: { ctx: MapCtx; k: LeftKey | null; onClose: ()`
- **function** `LeftBody({ ctx, k, onClose }: { ctx: MapCtx; k: LeftKey; onClose: ()`


### `frontend/src/features/map/timeline.test.ts` (38 lines)

_(package marker or data only)_


### `frontend/src/features/map/timeline.ts` (55 lines)

- **function** `playablePassIndexes(passes: Pass[])`
- **function** `nextPlayablePassIndex(passes: Pass[], current: number)`


### `frontend/src/main.tsx` (6 lines)

_(package marker or data only)_


### `frontend/src/services/api.test.ts` (36 lines)

_(package marker or data only)_


### `frontend/src/services/api.ts` (73 lines)

- **type** `ApiError`
- **function** `apiErrorMessage(value: unknown, fallback = 'The requested data is unavailable.')`
- **function** `request(path: string, options: RequestInit = {})`
- **type** `SourceRecord`
- **type** `SourceList`


### `frontend/src/services/mapData.test.ts` (78 lines)

_(package marker or data only)_


### `frontend/src/services/mapData.ts` (239 lines)

- **type** `IncidentPart`
- **type** `ApiIncident`
- **type** `ApiInsight`
- **type** `ApiOption`
- **type** `ApiRecommendation`
- **type** `ApiIncidentDetail`
- **type** `ApiDamage`
- **type** `ApiLayer`
- **type** `ApiMetric`
- **type** `ApiAlert`
- **type** `ApiBudget`
- **type** `FrontendMapBundle`
- **function** `facilityCounts(c: Record<string, number> | undefined)`: Per-type counts for one area, without the `total` field and without types that have no sites. */
- **function** `centre(bundle: FrontendMapBundle, areaId: string)`
- **function** `damageClass(value: string | undefined)`
- **function** `passes(bundle: FrontendMapBundle)`
- **function** `affectedPeople(bundle: FrontendMapBundle, areaId: string)`
- **function** `cleanNote(note: string | undefined)`: Assistant text must not claim what the product does not do: officer choices are not logged anywhere. */
- **function** `assistant(rec: ApiRecommendation | undefined)`
- **function** `assumptionLines(value: unknown, path = '')`: Budget assumptions as readable lines (never "[object Object]"). URLs are dropped from the text. */
- **function** `toMapData(bundle: FrontendMapBundle)`: Convert the API bundle into the unchanged 3D-map view model. */


### `frontend/src/types/contracts.ts` (18 lines)

- **type** `AreaSummary`: These types are derived from the canonical JSON fixtures. H2 generated types will replace them.
- **type** `AlertDetail`
- **type** `Layer`
- **type** `RouteOption`
- **type** `ShelterCandidate`
- **type** `SourceRecord`
- **type** `MetricValue`


### `frontend/src/types/map.ts` (54 lines)

Shapes of the map data. They mirror docs/design/civisar-3d-sample.json, which is shaped like the future API.

- **type** `Evidence`: Shapes of the map data. They mirror docs/design/civisar-3d-sample.json, which is shaped like the future API.
- **type** `DamageClass`
- **type** `Range`
- **type** `LonLat`
- **type** `Pass`
- **type** `AssistantOption`
- **type** `Assistant`: The decision assistant's own output (agent U-05): options, not orders. */
- **type** `Suggestion`
- **type** `Incident`
- **type** `DamageCell`
- **type** `ChangeCell`
- **type** `Fire`
- **type** `NightCell`
- **type** `PopCell`
- **type** `Facility`
- **type** `Shelter`
- **type** `Route`
- **type** `Budget`
- **type** `RadarLayer`
- **type** `MapData`
- **type** `LayerKey`
- **type** `Layers`
- **type** `ViewMode`
- **type** `BaseMap`
- **type** `Path`: A road route: from the data ("route") or incident -> candidate shelter ("shelter"). */


### `frontend/vite.config.ts` (11 lines)

_(package marker or data only)_


## Scripts


### `scripts/__init__.py` (2 lines)

_(package marker or data only)_


### `scripts/check_secrets.py` (30 lines)

Reject obvious credential material in versioned project files.


### `scripts/create_demo_user.py` (30 lines)

Create a local synthetic demo account in ignored .env; no default password ships.


### `scripts/demo_setup.py` (126 lines)

One command to set up the real-data demo on this machine (local PostGIS in Docker).

- **class** `Step`
- **method** `Step.missing(self, root)`
- **function** `default_database_url()`
- **function** `plan(offline, docker)`
- **function** `wait_for_database(timeout_s)`
- **function** `main(argv)`


### `scripts/ingest_radar_artifact.py` (140 lines)

Offline, synthetic-only artifact gate. No database writes or HTTP handling.

- **class** `ArtifactRejected`
- **function** `require(condition, message)`
- **function** `utc(value)`
- **function** `validate_artifact(path)`: Validate a synthetic handoff without ingesting or publishing its contents.
- **function** `main()`


### `scripts/initialize_database.py` (6 lines)

_(package marker or data only)_


### `scripts/load_agent_outputs.py` (107 lines)

U-06: load the agents' published output into PostGIS (one transaction; replaces the previous load).

- **function** `_read(path)`
- **function** `_ts(value)`
- **function** `load_files(published)`
- **function** `load(engine, data)`
- **function** `main(argv)`


### `scripts/load_facilities.py` (91 lines)

Load Kisara's K-03 facility file into PostGIS (one transaction; replaces the previous load).

- **function** `_ts(value)`
- **function** `read(facilities, boundaries)`
- **function** `load(engine, rows, counts)`
- **function** `main(argv)`


### `scripts/load_radar_results.py` (207 lines)

M3-01 loader: put the M1 NISAR results into PostGIS in one transaction.

- **function** `stable_id(*parts)`
- **function** `to_dt(ts)`
- **function** `classify(row)`: One radar_area_results row, or None for 'no detected change' (absence = none detected).
- **function** `cell_polygon_wkt(cell)`
- **function** `file_sha256(path)`
- **function** `runs_to_load(scenes)`: Tier A plus every time-slider pass, with the acquisitions each compares.
- **function** `load(engine, replace)`
- **function** `main(argv)`


### `scripts/validate_scaffold.py` (19 lines)

Check inventory and safety defaults without external credentials.


## Repository tests


### `tests/geo/test_crop.py` (72 lines)

M1-01 crop tests on a small synthetic GCOV-like HDF5 file (no real scene).

- **function** `make_gcov(path, epsg, spacing)`
- **function** `test_crop_window_and_georeference(tmp_path)`
- **function** `test_invalid_power_becomes_nodata(tmp_path)`
- **function** `test_no_overlap_raises(tmp_path)`


### `tests/geo/test_manifest.py` (83 lines)

M1-01 manifest tests on synthetic ASF metadata (no network, no real scenes).

- **function** `feature(date, product, collection, crid, track, frame, processed, size)`
- **function** `test_maturity_names()`
- **function** `test_tiers()`
- **function** `test_gap_is_kept_not_filled()`
- **function** `test_wrong_track_rejected_and_duplicates_kept()`
- **function** `test_higher_maturity_wins()`
- **function** `test_manifest_has_run_id_and_tier_bytes()`


### `tests/geo/test_radar.py` (92 lines)

M1-02 feature tests on small synthetic rasters (no real scenes).

- **function** `write(path, arr, transform)`
- **function** `test_mean_of_linear_power_then_db(tmp_path)`
- **function** `test_invalid_dates_are_counted_out(tmp_path)`
- **function** `test_grid_mismatch_rejected(tmp_path)`
- **function** `test_features_and_cell_table()`
- **function** `test_destripe_removes_column_ramp_but_keeps_local_change()`


### `tests/geo/test_terrain.py` (48 lines)

M1-02 terrain mask tests on synthetic slopes (no real DEM).

- **function** `ramp_east(deg)`: DEM rising to the east by `deg` degrees (faces west, toward the sensor).
- **function** `test_flat_ground_is_kept()`
- **function** `test_slope_facing_sensor_beyond_incidence_is_layover()`
- **function** `test_slope_facing_away_beyond_90_minus_incidence_is_shadow()`
- **function** `test_moderate_slope_is_kept_and_steep_slope_masked()`


### `tests/security/__init__.py` (1 lines)

_(package marker or data only)_


### `tests/security/conftest.py` (42 lines)

Shared test setup: no real database. Real-data mode writes audit rows on sign-in, so every test gets an in-memory stand-in by default; tests that need richer answers patch their own engine.

- **class** `NullEngine`: Accepts every write and answers every read with no rows.
- **method** `NullEngine.__init__(self)`
- **method** `NullEngine._execute(self, sql, params)`
- **method** `NullEngine._ctx(self)`
- **function** `no_real_database(monkeypatch)`


### `tests/security/test_admin_and_areas.py` (600 lines)

Real-data area, source, review and admin routes against an in-memory database stand-in.

- **function** `validate(name, obj)`
- **function** `alert(alert_id, area, release, kind)`
- **function** `value(vid, date, release, metric)`
- **class** `StoreEngine`: Just enough of the tables for these routes.
- **method** `StoreEngine.__init__(self, down, fail_audit)`
- **method** `StoreEngine._execute(self, sql, p)`
- **method** `StoreEngine._ctx(self)`
- **function** `db(tmp_path, monkeypatch)`
- **function** `login(role, password)`
- **function** `test_roles_carry_capabilities(db)`
- **function** `test_login_rate_limit_and_anonymous_failures(db)`
- **function** `test_denials_are_audited_without_detail(db)`
- **function** `test_audit_list_is_admin_only_and_30_days(db)`
- **function** `test_role_change_ends_old_sessions_and_applies_at_next_login(db)`
- **function** `test_privileged_mutations_fail_closed_when_audit_insert_fails(db)`
- **function** `test_job_does_not_start_when_durable_audit_fails(db, monkeypatch)`
- **function** `test_login_fails_closed_when_store_is_down(db, monkeypatch)`
- **function** `test_review_only_visible_alerts_with_known_status(db)`
- **function** `test_job_retry_is_idempotent(db, monkeypatch)`
- **function** `test_failed_job_is_persisted_as_failed_not_running(db)`
- **function** `test_prune_job_reports_counts_and_failures()`
- **function** `test_area_list_is_scoped_r8_with_bbox(db)`
- **function** `test_area_values_hide_held_and_filter(db)`
- **function** `test_services_validation_facilities_people(db)`
- **function** `test_sources_are_public_and_paged(db)`
- **function** `test_sources_add_the_register_after_the_radar_export(db, tmp_path)`
- **function** `test_missing_operational_datasets_are_honestly_unavailable(db)`
- **function** `test_real_public_map_is_suppressed_without_claiming_synthetic_data(db)`


### `tests/security/test_agent_endpoints.py` (205 lines)

U-06 endpoints on PostGIS (in-memory stand-in): 72-hour hold, area scope, role-specific recommendations, insights only for whole-box users, bbox limits, no residents, contract shapes. All records are synthetic test values.

- **function** `validate(name, obj)`
- **function** `incident(iid, area, rank, kind)`
- **function** `rec(playbooks, checklist)`
- **function** `budget(area)`
- **function** `building(bid, cell)`
- **class** `AgentDB`
- **method** `AgentDB.__init__(self, loaded)`
- **method** `AgentDB._execute(self, sql, p)`
- **method** `AgentDB._ctx(self)`
- **function** `db(monkeypatch)`
- **function** `login(user)`
- **function** `test_logged_out_and_not_loaded(db)`
- **function** `test_incident_list_hold_scope_and_rank(db)`
- **function** `test_incident_detail_by_role(db)`
- **function** `test_budget_scope_and_hold(db)`
- **function** `test_buildings_bbox_limits_and_no_residents(db)`


### `tests/security/test_alerts_and_trace.py` (80 lines)

Real-data alerts, status and trace: pure rules (no database).

- **function** `event(lat, lon, start)`
- **function** `test_fire_alert_is_neighbourhood_level_without_cause()`
- **function** `test_power_alert_wording_and_corroboration()`
- **function** `test_freshness_bands()`
- **function** `test_alert_visibility_follows_scope_release_and_role()`
- **function** `test_failed_fetch_keeps_data_and_reports_failure()`


### `tests/security/test_facilities.py` (152 lines)

Real-data facilities (doc 07): sign-in, area scope, need-to-know subset for analysts (no location), point for officer and above, damage status from the cell's radar result (no detected change is never "undamaged"), 503 until loaded, and the loader keeps only sites inside Lebanon. Synthetic test valu

- **function** `facility(fid, kind, cell)`
- **class** `FacilityDB`
- **method** `FacilityDB.__init__(self, loaded)`
- **method** `FacilityDB._execute(self, sql, p)`
- **method** `FacilityDB._ctx(self)`
- **function** `db(monkeypatch)`
- **function** `login(user)`
- **function** `validate(obj)`
- **function** `test_signed_out_and_not_loaded(db)`
- **function** `test_analyst_gets_no_location(db)`
- **function** `test_officer_and_above_get_the_point(db, role)`
- **function** `test_scope_type_filter_paging_and_bad_area(db)`
- **function** `test_loader_keeps_lebanon_sites_only(tmp_path)`


### `tests/security/test_map_context.py` (129 lines)

- **function** `_empty_bundle()`
- **function** `test_map_context_requires_authentication(monkeypatch)`
- **function** `test_map_context_dispatches_for_scoped_identity(monkeypatch)`
- **function** `test_map_context_database_failure_is_503(monkeypatch)`
- **function** `test_bundle_uses_h3_centres_and_reports_missing_domains(monkeypatch)`


### `tests/security/test_public_map.py` (59 lines)

The real-mode public map remains hard-suppressed pending humanitarian review.

- **function** `validate(payload)`
- **function** `test_public_map_service_is_always_suppressed()`
- **function** `real_mode(monkeypatch)`
- **function** `test_configuration_cannot_enable_publication_or_construct_engine(real_mode)`
- **function** `test_public_bbox_is_validated_and_applied(real_mode)`


### `tests/security/test_radar_endpoints.py` (339 lines)

Real-data radar endpoints (DEMO_SYNTHETIC=false) on a tiny synthetic data folder.

- **function** `layer(layer_id, release_at, min_role)`
- **function** `data(tmp_path, monkeypatch)`
- **function** `signed_in(role)`
- **function** `test_logged_out_sees_no_layers_and_no_tiles(data)`
- **function** `test_analyst_sees_released_layers_for_their_role_only(data)`
- **function** `test_admin_does_not_bypass_the_hold(data)`
- **function** `test_tile_renders_png_inside_and_404_outside(data)`
- **function** `test_held_and_escaping_files_are_never_served(data)`
- **function** `test_manifest_file_download_is_exact_scoped_and_range_capable(data)`
- **function** `test_catalogue_paths_follow_custom_data_root(data)`
- **function** `test_series_requires_area_and_valid_dates(data)`
- **function** `test_damage_selects_latest_released_area_artifact_and_queries_by_artifact_id()`
- **function** `test_damage_does_not_mix_duplicate_run_ids_across_artifacts()`


### `tests/security/test_registry_real_mode.py` (53 lines)

The handler registry (C-01) serves sample data, so it must only answer in synthetic mode.

- **function** `test_registry_answers_only_in_synthetic_mode(monkeypatch, tmp_path)`
- **function** `test_synthetic_sources_never_relabel_real_records(monkeypatch, tmp_path)`: A real source register on disk must not be served stamped synthetic (labelling rule).


### `tests/security/test_scope_and_release.py` (76 lines)

M3-02 safety tests: area scopes, the 72-hour hold and scope enforcement on real requests. Synthetic locations only (no study-area result is used).

- **function** `test_aoi_scope_covers_cells_inside_the_box_only()`
- **function** `test_cell_scope_covers_its_children_not_siblings_or_parents()`
- **function** `test_fixture_scope_is_exact_and_junk_is_denied()`
- **function** `test_release_hold_boundaries()`
- **function** `client(monkeypatch)`
- **function** `test_scoped_user_passes_for_inside_area_and_is_denied_outside(client)`
- **function** `test_logged_out_user_is_rejected_before_scope()`


### `tests/security/test_summary_and_briefs.py` (354 lines)

Real-data area summary and briefs (DEMO_SYNTHETIC=false) against a fake database.

- **function** `validate(name, obj)`
- **function** `result(cell, level, release, label)`
- **class** `FakeEngine`: Answers the handful of queries the summary and briefs make.
- **method** `FakeEngine.__init__(self)`
- **method** `FakeEngine._execute(self, sql, params)`
- **method** `FakeEngine._ctx(self)`
- **function** `env(tmp_path, monkeypatch)`
- **function** `add_population(root)`
- **function** `signed_in(role)`
- **function** `people(summary)`
- **function** `test_no_population_means_unavailable_not_invented(env)`
- **function** `test_summary_ranges_follow_population_and_hold(env)`
- **function** `test_summary_without_eligible_artifact_is_unavailable(env)`
- **function** `test_summary_without_released_area_results_is_unavailable(env, rows)`
- **function** `test_released_non_candidate_observation_can_produce_genuine_zero(env)`
- **function** `test_summary_and_people_apply_historical_release_cutoff(env)`
- **function** `test_summary_scope_and_unknown_area(env)`
- **function** `test_brief_needs_csrf_valid_body_and_scope(env)`
- **function** `test_brief_round_trip_and_read_checks(env)`
- **function** `test_print_page_is_escaped_and_self_contained(env)`
- **function** `test_brief_expiry_is_eight_hours(env)`


### `tests/test_contract_integrity.py` (13 lines)

- **function** `test_contract_examples_are_synthetic()`


### `tests/unit/test_agent_assistant.py` (63 lines)

Decision assistant (doc 24 section 7, doc 25 U-05): options not orders, role limits, unknowns listed, no number that the inputs do not contain, no banned wording. Synthetic inputs.

- **function** `setup(fire, hit, corroborated)`
- **function** `test_options_and_role_limits()`
- **function** `test_unknowns_and_next_review()`
- **function** `test_numbers_come_from_inputs_and_no_banned_wording()`


### `tests/unit/test_agent_budget.py` (74 lines)

Budget estimator (doc 25 U-05: returns a range and lists its assumptions; no banned wording). Floor areas here are made up for the test.

- **function** `areas(res_low, res_high, cls)`
- **function** `test_worked_example()`
- **function** `test_shares_and_ranges()`
- **function** `test_label_assumptions_and_sources()`
- **function** `test_missing_source_is_refused(tmp_path)`
- **function** `test_no_banned_wording()`
- **function** `test_floor_areas_from_table()`


### `tests/unit/test_agent_insights.py` (52 lines)

Insights agent (doc 24 6.2): every sentence has sources and the values it was built from; every number in the text comes from those values; unknown data is said, not filled. Synthetic inputs.

- **function** `facts(area, cand, corroborated, unknown, hit)`
- **function** `build()`
- **function** `test_every_insight_is_sourced_and_numbers_come_from_values()`
- **function** `test_expected_sentences()`
- **function** `test_no_banned_wording()`


### `tests/unit/test_agent_ranking.py` (128 lines)

Ranking agent on synthetic incidents (doc 25 U-05: reasons and unknowns shown; a part with no data is unknown, not zero; no banned wording). All values are made up for the test.

- **function** `facts(area, people, cand, corroborated, assessed, mapped, hit)`
- **function** `alert(aid, area, kind, n, detected, review)`
- **function** `by_id(result)`
- **function** `test_unknown_is_not_zero_and_widens_the_range()`
- **function** `test_damaged_area_without_alert_is_listed_and_nothing_hidden()`
- **function** `test_reasons_and_order()`
- **function** `test_second_radar_counts_more_and_fire_feed_status_matters()`
- **function** `test_unknowns_do_not_push_an_incident_up()`
- **function** `test_time_rises_while_unreviewed()`
- **function** `test_weights_must_add_to_100(tmp_path)`
- **function** `test_no_banned_wording()`
- **function** `test_area_people_come_from_the_population_file_not_buildings()`


### `tests/unit/test_building_table.py` (91 lines)

U-04 building table on synthetic rows (doc 25: residents sum to the cell total; no building gets a damage class its cell does not have). All values are made up for the test.

- **function** `frames()`
- **function** `test_residents_sum_to_cell_totals()`
- **function** `test_people_left_unknown_not_zero()`
- **function** `test_damage_is_the_cell_result()`
- **function** `test_high_never_below_low_and_uncounted_people_reported()`
- **function** `test_spread_is_exact_and_proportional()`


### `tests/unit/test_buildings_base.py` (82 lines)

U-01 building table on a small synthetic fixture (doc 25: area right, unique ids, every building has a cell). Shapes here are made up for the test, not real buildings.

- **function** `rect(dx, dy, w, h)`
- **function** `table(rows)`
- **function** `fixture()`
- **function** `test_area_is_metric_and_right()`
- **function** `test_ids_unique_and_every_building_has_cells()`
- **function** `test_points_outside_and_broken_shapes_handled()`
- **function** `test_use_mapping_is_honest()`
- **function** `test_levels_parse()`


### `tests/unit/test_buildings_heights.py` (97 lines)

U-02 height ranges on synthetic fixtures (doc 25: priority order, floors = height / 3, low not above high, every building has a source). Values are made up for the test.

- **function** `rect(dx, dy, w, h)`
- **function** `ll(dx, dy)`
- **function** `test_priority_order()`
- **function** `test_ranges_and_floors()`
- **function** `test_small_neighbour_takes_nearby_ghsl_value()`
- **function** `test_matching_inside_nearest_and_too_far()`


### `tests/unit/test_demo_setup.py` (34 lines)

The demo setup runs every step in order and skips a step only when its private inputs are missing.

- **function** `test_plan_order_and_offline()`
- **function** `test_steps_skip_only_for_missing_inputs(tmp_path)`
- **function** `test_dry_run_runs_nothing(tmp_path, monkeypatch, capsys)`


### `tests/unit/test_evaluation.py` (48 lines)

M1-03 evaluation tests on synthetic cells and events (no real locations).

- **function** `cells_with_cluster()`
- **function** `test_strike_context_detects_enrichment()`
- **function** `test_unknown_and_sparse_cells_are_excluded()`
- **function** `test_wilson_interval_has_correct_denominator()`


### `tests/unit/test_export_contract.py` (73 lines)

Contract export tests on synthetic cells (no real locations or results).

- **function** `cells()`
- **function** `rows(df, with_s1)`
- **function** `test_every_row_matches_the_metricvalue_contract()`
- **function** `test_only_resolution_8_areas_are_published()`
- **function** `test_range_and_label_with_second_satellite()`
- **function** `test_unassessed_area_is_unknown_not_zero()`
- **function** `test_missing_passes_grouped_into_intervals()`


### `tests/unit/test_height_check.py` (54 lines)

U-03 calibration on synthetic numbers: band table, held-out scoring by area, honest scores.

- **function** `refs(n, seed)`
- **function** `test_table_covers_bands_and_ranges_are_ordered()`
- **function** `test_predict_uses_the_right_band()`
- **function** `test_held_out_folds_are_whole_areas()`
- **function** `test_scores_are_plain()`


### `tests/unit/test_model.py` (111 lines)

M1-02 anomaly model tests on synthetic cells (no war-zone geometry, no real scenes).

- **function** `synthetic_cells(n_damaged, n_other, seed)`
- **function** `test_damage_flagged_and_other_change_separated()`
- **function** `test_holdout_false_alarm_near_design_rate()`
- **function** `test_train_and_holdout_blocks_do_not_overlap()`
- **function** `test_low_coverage_is_unknown_not_no_damage()`
- **function** `test_reproducible_with_seed()`
- **function** `test_small_training_set_marks_tail_unreliable()`
- **function** `test_zscore_fallback_same_output_format()`
- **function** `test_quiet_cells_excludes_near_events()`
- **function** `test_too_few_quiet_cells_raises()`


### `tests/unit/test_publish_agents.py` (89 lines)

U-06 publish step on a tiny synthetic dataset: files written, release times carried for the 72-hour gate, role-specific recommendations, no residents per building. All values are made up.

- **function** `setup(tmp_path)`
- **function** `test_publish_writes_contract_shaped_files(tmp_path)`
- **function** `test_recommendations_follow_roles(tmp_path)`
- **function** `test_buildings_have_no_residents_and_cell_damage(tmp_path)`


### `tests/unit/test_s1_check.py` (26 lines)

Sentinel-1 cross-check helper tests (synthetic values only).

- **function** `test_robust_z_flags_strong_drops_only()`
- **function** `test_granule_name_parsing()`


### `tests/unit/test_worker_main.py` (50 lines)

worker/main.py keeps both entry points (Thanoban's review): one test per mode.

- **function** `run(monkeypatch, capsys, *args)`
- **function** `test_publish_mode(monkeypatch, capsys)`
- **function** `test_agents_mode(monkeypatch, capsys)`
- **function** `test_once_mode_and_no_mode(monkeypatch, capsys)`
