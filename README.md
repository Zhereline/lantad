# Lantad

A public map of government land purchases in Quezon City and Pasig City. It compares each project's declared price per sq m with the market price in its barangay and flags unusual prices for review.

## Submission Links

| Item | Link |
|---|---|
| Live site (GitHub Pages) | [add link] |
| Video demo | [add link] |
| Presentation deck | [add link] |
| Written documentation | [add link] |
| Shared Drive folder | [add link] |
| GitHub repo | [add link] |

## Project Overview and Scope

*Problem:* Information on how local governments buy land is public, but it is scattered across ordinances, procurement notices and news reports. It is hard for ordinary people to tell whether a price looked reasonable.

*Intended users:* Citizens, journalists and auditors.

*In scope*
- Land purchases and lot acquisitions by Quezon City and Pasig City governments
- A price check on each record, using the declared price, the lot area and the barangay's market rate
- A map, filters, a detail drawer with source links, and a staff Admin page

*Out of scope*
- Construction progress and project implementation
- Building or construction contracts that are not land purchases
- Deciding whether a purchase was legal or proper

*Benchmark rule:*
1. Price per sq m = Declared Price ÷ Lot Area
2. Ratio = Declared Price ÷ (Lot Area × Market Rate per sq m)

| Ratio | Status |
|---|---|
| 0.5× to 2.0× | Within Market Range |
| Below 0.5× or above 2.0× | Flagged for Review |

A flag means the price is unusually far from the market rate and deserves a closer look. It is not proof of wrongdoing.

## System Architecture and Data Flow

1. The browser loads index.html, css/ and js/.
2. js/app.js fetches data/land_projects.json.
3. Each record is cleaned and checked against the 0.5×–2.0× rule.
4. The map is drawn with Leaflet.js, grouped with MarkerCluster, on OpenStreetMap tiles.
5. Admin edits are saved in the browser's localStorage and do not change the JSON file.

land_projects.json --> js/app.js --> Map (Leaflet + MarkerCluster + OSM)
                          |
                          +--> localStorage (admin edits)

## Feature Walkthrough and Error Handling

| View | What it does |
|---|---|
| Landing / KPIs | Shows summary numbers and entry points to Quezon City and Pasig |
| About / Team | Explains the project and lists the team |
| Map Explorer | Map and list with city and status filters, search, sorting and CSV export |
| Inspection Drawer | Shows one project's area, market rate, price per sq m, ratio, status and source links |
| Staff Login | Staff sign-in. Wrong credentials show an "invalid credentials" error alert |
| Admin (CRUD) | Add, edit and delete records, with a live flag preview. Supports JSON import, export and reset |

*Error handling:* Wrong login details show an error alert. Empty search results show a "no matching projects" message. Toast messages confirm actions such as sign-in and saved changes.

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Leaflet.js (with MarkerCluster)
- OpenStreetMap tiles

## Folder Structure

lantad/
├── index.html
├── css/
├── js/
│   └── app.js
├── data/
│   └── land_projects.json
└── docs/
    └── notes.md
[Update this tree to match the repo.]

## Demo Credentials (prototype only)

- Email: admin@lantad.ph
- Password: lantad2026

## Deployment

The site is deployed with GitHub Pages. It updates automatically each time changes are pushed to the main branch.

## Known Limitations and Future Work

*Limitations*
- Login and data storage are client-side prototype features. The login is not secure, and admin edits are saved only in the user's own browser.
- Market rates may be outdated, some records are incomplete, and map pins are approximate.
- The check compares price only. It does not consider a lot's condition, shape or exact location, and it does not track what happened to the land after purchase.
- Some land records have no stated price or only a proposed offer, so they cannot be checked.

*Proposed improvements*
- A full backend API.
- A Supabase/PostgreSQL database with row-level security: public read-only, staff add, edit and delete.
- Real staff authentication.

## Team

| Member | Role |
|---|---|
| Denzel | Project manager, UI/UX |
| Jomari Academia | Map Integration |
| Tristan Aragon | Frontend Assistant |
| Dimart Cebuano | Backend Developer |
| Zhereline Manalo | Documentation & Quality Assurance |
| Brayden Naral | Data Gatherer |
| Gian Parilla | Frontend Assistant |

## Appendix

- [Project notes](docs/notes.md)
- [Dataset](data/land_projects.json)
