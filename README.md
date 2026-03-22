# maya-docs

**Maya Charge — Documentation & Design Assets**

All non-code artifacts for the Maya Charge EV charging platform: brand identity, research, technical specs, product documents, and interactive UI prototypes.

---

## Repository Structure

```
maya-docs/
├── brand/
│   └── brand_identity.html       # Full Maya brand system (colors, typography,
│                                 # logo logic, sub-brand architecture)
│
├── research/
│   ├── rgbi2026_full_package.html # Complete RGBI 2026 grant research package
│   ├── concept_note.html          # RGBI 2026 Concept Note (5 pages)
│   ├── full_proposal.html         # RGBI 2026 Full Research Proposal
│   └── pitch_deck.html            # Investor / grant pitch deck
│
├── tech/
│   ├── techstack_summary.html     # Tech stack decision matrix (all layers)
│   ├── techstack_cost.html        # Infrastructure cost breakdown
│   └── db_schema_reference.html   # PostgreSQL schema visual reference
│                                  # (15 tables, 21 triggers, 43 indexes)
│
├── product/
│   ├── SRS.html                   # Software Requirements Specification
│   ├── financial_model.html       # Revenue model + payback calculator
│   └── ev_simulation.html         # Interactive EV charging ROI simulator
│
└── prototypes/
    ├── driver_app.html            # Interactive mobile UI prototype (6 screens)
    ├── operator_dashboard.html    # Interactive web dashboard (6 sections)
    └── host_portal.html           # Interactive host portal (5 pages)
```

---

## Brand Identity (`brand/`)

**`brand_identity.html`** — Open in browser. Contains:
- Brand name rationale (Maya = Sanskrit māyā, creative force)
- Primary palette: Terracotta `#C4562A` + Indonesian earth tones
- Maya Charge accent: Teal `#1A8C7A` + Lime `#5DBF6E`
- Typography: Playfair Display (display) + Plus Jakarta Sans (UI)
- Sub-brand color system (Motor / Charge / Workshop / Music)
- Logo construction rules and spacing

---

## Research (`research/`)

Documents prepared for the **RGBI 2026 grant submission** (deadline: 30 Maret 2026, 17:00 WIB).

| Document | Pages | Contents |
|---|---|---|
| `rgbi2026_full_package.html` | ~40 | Complete package: market analysis, EV growth data, policy landscape (PP No. 28/2025), competitive analysis |
| `concept_note.html` | 5 | Concise concept note for initial submission |
| `full_proposal.html` | ~20 | Full research proposal with methodology and budget |
| `pitch_deck.html` | 12 slides | Visual pitch for investors and grant committee |

**⚠️ Before submitting RGBI documents:** Fill in researcher name, jabatan, universitas, and nilai hibah — these are marked as `[PENDING]` in the documents.

---

## Technical Documentation (`tech/`)

**`techstack_summary.html`** — Full tech stack decision matrix:
- Flutter (mobile + web) vs React Native analysis
- Go vs Node.js for OCPP WebSocket server
- Mapbox vs Google Maps (OSM-based, free tier, full customization)
- EMQX MQTT vs other brokers
- Fly.io vs Railway for persistent WebSocket

**`techstack_cost.html`** — Monthly infrastructure cost breakdown by phase:
- Phase 1 (1–5 chargers): ~Rp 800K/month
- Phase 2 (6–20 chargers): ~Rp 2.5M/month
- Phase 3 (21–100 chargers): ~Rp 8M/month

**`db_schema_reference.html`** — Visual reference for the PostgreSQL schema:
- All 15 tables with column types and constraints
- ENUM values
- Trigger descriptions
- Index list with rationale

---

## Product Documents (`product/`)

**`SRS.html`** — Software Requirements Specification:
- Functional requirements (FR-001 through FR-092)
- Non-functional requirements (performance, security, compliance)
- Use cases for all 4 user roles (driver, operator, host, admin)
- System boundary and integration points

**`financial_model.html`** — Revenue model analysis:
- Model A (direct ownership) vs Model B (revenue share) vs Model D (aggregator)
- Pessimistic / realistic / optimistic scenario projections
- Payback period calculator per business model

**`ev_simulation.html`** — Interactive ROI simulator:
- Adjust daily sessions, kWh per session, tariff, host share
- Real-time payback period and monthly net income calculation
- Break-even visualization

---

## UI Prototypes (`prototypes/`)

All three are fully interactive — open in any browser, no server needed.

### `driver_app.html`
Mobile app prototype (390×844px phone frame). All screens interactive:
1. **Map** — tap charger pins, select from bottom sheet cards
2. **QR Scan** — animated viewfinder, tap "Simulasi Scan QR" to trigger result sheet
3. **Live Charging** — kWh and cost counter ticks up every second in real time
4. **Session History** — tap any session to open receipt modal
5. **Wallet** — select top-up amounts and payment methods
6. **Subscription** — Maya Plus plan comparison

### `operator_dashboard.html`
Full-width web dashboard. All sections interactive via sidebar:
- **Overview** — KPI cards, 7-day revenue bar chart, payment method donut, session table
- **Live Map** — animated pulsing charger pins, real-time status table with remote stop
- **Sites** — site cards with utilization bars
- **Sessions** — full session list
- **Analytics** — revenue + energy trend lines, billing breakdown, utilization per site
- **Hosts** — host cards with payout status

### `host_portal.html`
Teal-themed read-only portal for host location owners:
- **Overview** — welcome banner, revenue breakdown stacked bar, 7-day chart
- **Payouts** — paid/pending/upcoming timeline
- **Chargers** — live kWh counter (synced with driver app prototype)
- **Sessions** — read-only table
- **Contract** — terms, bank details, signed status

---

## Opening the Files

All HTML files are self-contained — no server, no npm, no build step needed:

```bash
# macOS
open prototypes/driver_app.html

# Linux
xdg-open prototypes/driver_app.html

# Windows
start prototypes/driver_app.html

# Or just drag any .html file into a browser tab
```

---

**Maya Motor Group · Maya Charge · 2026**
