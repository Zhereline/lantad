# Lantad

A public map of government land purchases in Quezon City and Pasig City. It compares each project's declared price per sq m with the market price in its barangay and flags unusual prices for review.

## Submission Links

| Item | Link |
|---|---|
| Live site (Vercel) | [add link] |
| Live site (GitHub Pages) | [add link] |
| Video demo | [add link] |
| Presentation deck | [add link] |
| Written documentation | [add link] |
| Shared Drive folder | [add link] |
| GitHub repo | [add link] |

## Project Overview and Scope

*Problem:* Information on how local governments buy land is public, but it is scattered across ordinances, procurement notices and news reports. It is hard for ordinary people to tell whether a price looks reasonable.

*Intended users:* Citizens, journalists and auditors.

*Dataset:* The records combine enacted Pasig City ordinances (2025) with simulated Commission on Audit (COA) outlier cases for Quezon City. The Quezon City records are test scenarios, not real findings.

*In scope*
- Land purchases and lot acquisitions by Quezon City and Pasig City governments, covering six baseline barangays
- A price check on each record, using the declared price, the lot area and the barangay's market rate
- A map, filters, an inspection drawer with source links, a What-If Price Simulator and a staff Admin page

*Out of scope*
- Construction progress and project implementation
- Building or construction contracts that are not land purchases
- Deciding whether a purchase was legal or proper

*Benchmark rule*
1. Price per sq m = Declared Price ÷ Lot Area
2. Ratio = Declared Price ÷ (Lot Area × Market Rate per sq m)

| Ratio | Status |
|---|---|
| 0.5× to 2.0× | Within Market Range |
| Below 0.5× or above 2.0× | Flagged for Review |

A flag means the price is unusually far from the market rate and deserves a closer look. It is not proof of wrongdoing.

## System Architecture and Data Flow

Lantad has four tiers:

1. *Frontend:* index.html, css/styles.css, css/ux.css and js/app.js (state, benchmark engine, simulator, map markers and admin UI).
2. *Integration:* js/supabase-client.js exposes window.LantadDB. It wraps the Supabase SDK and maps camelCase JS fields to snake_case database columns.
3. *Backend:* Supabase provides PostgreSQL 15, a PostgREST API, and Auth with row-level security (RLS). Everyone can read. Only authenticated staff can write.
4. *Hosting and map:* Leaflet.js with OpenStreetMap tiles, and Vercel and GitHub Pages deployed from the main branch.

*Request flow*

Browser UI (app.js) <-> LantadDB (supabase-client.js) <-> Supabase (PostgREST + Auth) <-> PostgreSQL
                              |
                              +--> localStorage cache

*Data loading order*
1. On startup, the app fetches records from Supabase and caches them in localStorage.
2. If Supabase is unreachable, it loads the cached records from localStorage.
3. If storage is empty, it loads data/land_projects.json, then the built-in DEFAULT_PROJECTS seed in app.js.
4. Each record is cleaned and checked against the 0.5×–2.0× rule.

## Feature Walkthrough and Error Handling

| View | What it does |
|---|---|
| Landing / KPIs | Shows total projects, within-range count, flagged count and total declared value. Clicking a KPI opens the Map Explorer pre-filtered. Quick links open Quezon City, Pasig or both. |
| What-If Price Simulator | Sliders and inputs for lot area, market rate and declared price show the ratio live. Presets: Pasig Normal (1.00×), QC Flagged High (3.20×) and Pasig Flagged Low (0.30×). |
| Map Explorer | Green pins for within-range records and red pins for flagged ones. Hovering a list card highlights its pin. Includes city and status filters, search, sorting and CSV export. |
| Inspection Drawer | Shows area, market rate, price per sq m, acceptable price band, ratio, status, coordinates, site photo and source links. "Copy link" creates a ?project=<ID> link. |
| About / Team | Explains the project and shows the seven team members with portraits, roles and contributions. |
| Staff Login | Staff sign in with Supabase Auth. Wrong credentials show an error alert. |
| Admin | Add, edit and delete records with a live flag preview and barangay quick-fill presets. Also a batch price check, JSON import, export and reset, and a Team Profiles manager. A header badge shows whether edits go to Supabase or to local fallback storage. |

*Error handling:* Wrong login details show an error alert. Empty search results show a "no matching projects" message. Toast messages confirm actions such as sign-in and saved changes. If Supabase is blocked or offline, the app falls back to localStorage and the Admin header shows "Local Storage Fallback Mode".

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3 and vanilla JavaScript (ES6+), with no build step |
| Map | Leaflet.js on OpenStreetMap tiles, using circle markers |
| Backend and database | Supabase: PostgreSQL 15, PostgREST, row-level security |
| Authentication | Supabase Auth (JWT staff sessions) |
| Client integration | Supabase JS SDK v2 |
| Offline fallback | localStorage, data/land_projects.json and built-in seed data |
| Source control | Git and GitHub |
| Hosting | Vercel and GitHub Pages |

## Folder Structure

lantad/
├── index.html
├── css/
│   ├── styles.css
│   └── ux.css
├── js/
│   ├── app.js
│   └── supabase-client.js
├── data/
│   └── land_projects.json
├── supabase/
│   └── migrations/
│       └── second_pass_schema.sql
└── docs/
    └── notes.md

## Database

The schema and RLS policies are in supabase/migrations/second_pass_schema.sql.

- public.land_projects: id, title, city, barangay, lat, lng, area, market_rate, declared, image, sources, created_at, updated_at.
- public.team_members: key, name, role, badge, initials, photo, summary, contributions, sort_order, updated_at.
- *Policies:* Public read (SELECT) for everyone. INSERT, UPDATE and DELETE only for authenticated staff.

## Demo Credentials (prototype only)

- Email: admin@lantad.ph
- Password: lantad2026

If Supabase is blocked on your network, these credentials work through the offline fallback. Use a real Supabase staff account for cloud sync.

## Deployment

The site is deployed on Vercel and GitHub Pages. Both update automatically when changes are merged into the main branch. Production URLs are added to the Supabase Authentication URL configuration so staff login works. Work is done on feature branches and merged through pull requests.

## Known Limitations and Future Work

*Limitations*
- Market rates are curated by hand for each barangay. They are not synced with official BIR zonal values and may be outdated.
- Quezon City records are simulated audit cases, and some records are incomplete. Map pins are approximate.
- Edits made offline stay in localStorage and do not sync back to Supabase when the connection returns.
- Some Philippine ISPs block .supabase.co unless encrypted DNS (such as 1.1.1.1 or 8.8.8.8) is enabled.
- All staff accounts have the same full add, edit and delete permissions.
- The check compares price only. It ignores a lot's condition, shape and exact location, and it does not track what happened to the land afterward.
- Some land records have no stated price or only a proposed offer, so they cannot be checked.

*Proposed improvements*
- Automatic data collection from BIR zonal valuation tables and PhilGEPS award notices.
- A two-way offline sync queue.
- A custom-domain proxy for Supabase traffic, to avoid ISP blocks.
- Role-based access (Encoder, Reviewer, Admin) with an audit log.
- Lot boundary polygons from NAMRIA or LGU cadastral data instead of circle markers.

## Team

| Member | Role |
|---|---|
| Denzel Balbin | Project Manager, UI/UX |
| Jomari Academia | Map Integration |
| Tristan Aragon | Frontend Assistant |
| Dimart Cebuano | Backend Developer |
| Zhereline Manalo | Documentation & Quality Assurance |
| Brayden Naral | Data Gatherer |
| Gian Parilla | Frontend Assistant |

## Appendix

- [Project notes](docs/notes.md)
- [Dataset](data/land_projects.json)
- [Dataset](data/land_projects.json)
- [Database schema](supabase/migrations/second_pass_schema.sql)
