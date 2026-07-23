# mlogger-pota — Project Plan

> Parks On The Air activation logger — Electron desktop app + Python API backend
> leveraging mlogger-lib for shared ham radio logging primitives.

---

## 1. Overview

**mlogger-pota** is a graphical logging application for Parks On The Air (POTA)
activations. It runs as an Electron desktop app with a JavaScript frontend that
communicates with a FastAPI Python backend via REST + WebSocket. The backend
delegates to **mlogger-lib** (v0.1.0) for rig control (FLRig), WSJT-X message
handling, QSO data models, ADIF encoding, and SQLite persistence.

**Core value:** A lightweight, offline-first POTA logger that lets an activator
log contacts, see rig frequency/mode, receive WSJT-X auto-logged QSOs, and
export POTA-compliant ADIF — all from a single laptop with no internet required.

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Electron App                          │
│  ┌──────────────────────┐  ┌──────────────────────────┐ │
│  │   JS Frontend (Svelte)│  │   Electron Main Process  │ │
│  │                      │  │                          │ │
│  │  • QSO entry form    │  │  • Spawns Python backend │ │
│  │  • Log table         │◄─┤  • Manages lifecycle     │ │
│  │  • Rig status panel  │  │  • IPC bridge            │ │
│  │  • WSJT-X activity   │  └──────────┬───────────────┘ │
│  │  • ADIF export       │             │                 │
│  └──────────┬───────────┘             │                 │
│             │ REST + WebSocket        │                 │
└─────────────┼─────────────────────────┼─────────────────┘
              │                         │
              ▼                         ▼
┌─────────────────────────────────────────────────────────┐
│                FastAPI Backend (Python)                   │
│                                                          │
│  ┌─────────────┐ ┌──────────┐ ┌────────┐ ┌───────────┐ │
│  │ REST API    │ │ WS Hub   │ │ Rig    │ │ WSJT-X    │ │
│  │ /api/qsos   │ │ /ws/     │ │ Poller │ │ Listener  │ │
│  │ /api/export │ │          │ │        │ │           │ │
│  └──────┬──────┘ └────┬─────┘ └───┬────┘ └─────┬─────┘ │
│         │              │           │             │       │
│         ▼              ▼           ▼             ▼       │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                  mlogger-lib                         │ │
│  │  • FlrigClient  • WSJTXListener  • LogStore (SQLite)│ │
│  │  • QSO model    • LogBook        • ADIF encode/dec  │ │
│  │  • util.freq    • util.time                         │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Transport Layers

| Channel   | Direction        | Use Case                                        |
|-----------|------------------|-------------------------------------------------|
| REST      | UI → Backend     | CRUD QSOs, export ADIF, config reads/writes     |
| WebSocket | Backend → UI     | Real-time rig freq/mode changes, WSJT-X events,  |
|           |                  | new QSO notifications, connection status         |

---

## 3. Technology Stack

### Frontend
- **Electron** — desktop shell, manages Python backend process lifecycle
- **Svelte** (or SvelteKit) — lightweight, reactive, good fit for tool-oriented UIs
- **Vite** — dev server + bundler
- **WebSocket client** — native browser WebSocket API or `reconnecting-websocket`

### Backend
- **Python 3.10+** (matches mlogger-lib requirement)
- **FastAPI** — async REST + WebSocket support, auto-generated OpenAPI docs
- **Uvicorn** — ASGI server (run as embedded server or standalone)
- **Pydantic** — request/response validation (ships with FastAPI)

### Shared Library
- **mlogger-lib 0.1.0** — installed via `pip install -e /path/to/mlogger-lib`
  or as a git submodule + editable install

### Database
- **SQLite** (WAL mode) — via `mlogger.log.store.SQLiteStore`

---

## 4. Project Structure

```
mlogger-pota/
├── pyproject.toml              # Python project metadata + deps
├── README.md
├── Makefile                    # Dev convenience targets
│
├── backend/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app factory, lifespan, CORS
│   ├── config.py               # App settings (Pydantic BaseSettings)
│   ├── api/
│   │   ├── __init__.py
│   │   ├── qsos.py             # CRUD endpoints for QSOs
│   │   ├── session.py          # POTA activation session management
│   │   ├── export.py           # ADIF export (download, preview)
│   │   ├── rig.py              # Rig status & settings
│   │   └── wsjtx.py            # WSJT-X connection status & settings
│   ├── ws/
│   │   ├── __init__.py
│   │   └── hub.py              # WebSocket connection manager + event bus
│   ├── services/
│   │   ├── __init__.py
│   │   ├── rig_service.py      # FLRig polling loop (uses mlogger.rig.flrig)
│   │   ├── wsjtx_service.py    # WSJT-X listener (uses mlogger.wsjtx.listener)
│   │   ├── log_service.py      # Log persistence (uses mlogger.log.store)
│   │   └── pota_service.py     # POTA-specific session/activation logic
│   └── adif/
│       ├── __init__.py
│       └── pota_export.py      # POTA-flavored ADIF with SIG_INFO fields
│
├── frontend/
│   ├── package.json
│   ├── svelte.config.js
│   ├── vite.config.js
│   ├── src/
│   │   ├── App.svelte          # Main layout
│   │   ├── main.ts             # Entry point
│   │   ├── lib/
│   │   │   ├── api.ts          # REST client wrapper
│   │   │   ├── ws.ts           # WebSocket client + reconnection
│   │   │   ├── stores.ts       # Svelte stores (reactive state)
│   │   │   └── types.ts        # TypeScript types matching Pydantic models
│   │   ├── components/
│   │   │   ├── QSOEntry.svelte     # Manual QSO input form
│   │   │   ├── LogTable.svelte     # Scrollable QSO list
│   │   │   ├── RigPanel.svelte     # Freq/mode/status display
│   │   │   ├── WSJTXPanel.svelte   # Decode/activity display
│   │   │   ├── SessionInfo.svelte  # Park ref, callsign, grid, status
│   │   │   ├── StatusBar.svelte    # Connection status, QSO count, clock
│   │   │   └── ExportDialog.svelte # ADIF preview + download
│   │   └── routes/
│   │       └── +page.svelte        # Main logging view
│   └── electron/
│       ├── main.ts             # Electron main process
│       ├── preload.ts          # Context bridge for IPC
│       └── backend-manager.ts  # Spawn/monitor Python backend process
│
├── tests/
│   ├── backend/
│   │   ├── conftest.py
│   │   ├── test_api_qsos.py
│   │   ├── test_api_export.py
│   │   ├── test_rig_service.py
│   │   ├── test_wsjtx_service.py
│   │   └── test_pota_export.py
│   └── frontend/
│       └── (Svelte component tests if needed)
│
└── docs/
    ├── ARCHITECTURE.md
    ├── API.md                  # Auto-generated or hand-written API reference
    └── DEVELOPMENT.md          # Setup guide for contributors
```

---

## 5. POTA-Specific Data Model

### Activation Session

A POTA activation session groups QSOs under a park reference:

```python
@dataclass
class PotaSession:
    """A POTA activation session at a specific park."""
    park_ref: str              # e.g. "K-1234"
    park_name: str             # Human-readable name (for display)
    activator_call: str        # Station callsign (e.g. "NQ0M")
    my_grid: str               # Maidenhead grid of activation site
    start_time: datetime       # When activation started
    end_time: Optional[datetime] = None
    tx_power: Optional[int] = None
    comments: str = ""
    qsos: list[QSO] = []
```

### QSO Fields for POTA

Standard QSO fields (already in mlogger-lib) plus POTA-specific ADIF fields:

| Field         | ADIF Tag        | Source                    |
|---------------|-----------------|---------------------------|
| `dx_call`     | `CALL`          | Manual / WSJT-X           |
| `mode`        | `MODE`          | Manual / WSJT-X / FLRig   |
| `dial_freq`   | `FREQ`          | Manual / FLRig / WSJT-X   |
| `band`        | `BAND`          | Derived from freq         |
| `rst_sent`    | `RST_SENT`      | Manual / WSJT-X           |
| `rst_rcvd`    | `RST_RCVD`      | Manual / WSJT-X           |
| `time_on`     | `QSO_DATE/TIME_ON` | Manual / WSJT-X        |
| `dx_grid`     | `GRIDSQUARE`    | Manual / WSJT-X           |
| `my_grid`     | `MY_GRIDSQUARE` | From session config       |
| `tx_power`    | `TX_PWR`        | From session / FLRig      |
| `pota_ref`    | `MY_SIG_INFO`   | From session (see §7.1)   |
| `station_call`| `STATION_CALLSIGN` | From session            |
| `operator`    | `OPERATOR`      | From session              |

### POTA ADIF Requirements

POTA expects these fields in uploaded ADIF for each QSO:
- `SIG:POTA` — identifies the logging program's activity type
- `SIG_INFO:<park_ref>` — the park reference being activated (MY_SIG_INFO for the activator)
- `MY_SIG:POTA` — on each QSO record
- `MY_SIG_INFO:<park_ref>` — the park being activated

Per-QSO POTA fields for the **contacted station** are not typically required
(the DX station's park ref is optional metadata).

---

## 6. API Design

### REST Endpoints

#### Session Management
```
GET    /api/session                    # Current activation session
POST   /api/session                    # Create new session (park_ref, call, grid)
PUT    /api/session                    # Update session fields
DELETE /api/session                    # End/close current session
GET    /api/session/history            # List past activation sessions
```

#### QSO CRUD
```
GET    /api/qsos                       # List all QSOs (with pagination, filters)
POST   /api/qsos                       # Log a new QSO (manual entry)
GET    /api/qsos/{id}                  # Get single QSO
PUT    /api/qsos/{id}                  # Edit QSO
DELETE /api/qsos/{id}                  # Delete QSO
GET    /api/qsos/duplicate/{call}      # Check if callsign already worked (band/mode)
```

#### Export
```
GET    /api/export/adif                # Download full ADIF file
GET    /api/export/adif/preview        # Preview ADIF (first N QSOs, for validation)
GET    /api/export/stats               # Session statistics (QSO count, bands, modes)
```

#### Rig Control
```
GET    /api/rig/status                 # Current rig frequency, mode, online status
GET    /api/rig/settings               # FLRig host/port configuration
PUT    /api/rig/settings               # Update FLRig connection settings
POST   /api/rig/reconnect              # Force reconnect attempt
```

#### WSJT-X
```
GET    /api/wsjtx/status               # Listener status (connected, last message)
GET    /api/wsjtx/settings             # Bind address, port, instance ID
PUT    /api/wsjtx/settings             # Update listener settings
GET    /api/wsjtx/decodes              # Recent decodes (for activity panel)
```

### WebSocket Events

```
WS /ws/events
```

**Server → Client events:**
```json
{"type": "rig.status",     "data": {"freq": 7074000, "mode": "FT8", "online": true}}
{"type": "rig.changed",    "data": {"freq": 14074000, "mode": "FT8"}}
{"type": "wsjtx.qso",      "data": { /* QSO object */ }}
{"type": "wsjtx.decode",   "data": { /* Decode object */ }}
{"type": "wsjtx.status",   "data": { /* StatusMessage object */ }}
{"type": "wsjtx.heartbeat","data": {"version": "2.7.0"}}
{"type": "qso.added",      "data": { /* new QSO object */ }}
{"type": "session.updated","data": { /* updated session */ }}
{"type": "connection.rig", "data": {"online": true/false}}
{"type": "connection.wsjtx","data": {"connected": true/false}}
```

---

## 7. mlogger-lib Integration & Required Enhancements

### Current Capabilities Used Directly

| Component | Usage |
|-----------|-------|
| `mlogger.rig.flrig.FlrigClient` | Read VFO frequency and mode via polling |
| `mlogger.wsjtx.listener.WSJTXListener` | Receive QSO logged events, decodes, status |
| `mlogger.log.models.QSO` | QSO data model with `pota_ref` field |
| `mlogger.log.models.LogBook` | Group QSOs, generate ADIF |
| `mlogger.log.store.SQLiteStore` | Persistent storage with WAL mode |
| `mlogger.log.adif.adif_encode` | Encode QSOs to ADIF format |
| `mlogger.util.freq` | Band derivation, frequency conversion |

### Required Enhancements to mlogger-lib

#### 7.1 POTA ADIF SIG_INFO Support (HIGH PRIORITY)

**Problem:** The current `FIELD_MAP` in `mlogger/log/adif.py` maps `pota_ref`
to the ADIF field `POTA_REF`, but POTA's upload format uses:

```
<SIG:4>POTA <MY_SIG:4>POTA <MY_SIG_INFO:6>K-1234
```

**Solution — DECIDED: Option A (extend mlogger-lib).**

Add `sig` / `my_sig` / `my_sig_info` fields to the QSO dataclass and FIELD_MAP
in mlogger-lib. This keeps the library generic — any activity that uses
SIG_INFO (COTA, GMA, etc.) can use it. GitHub issue filed against nq0m/mlogger-lib.

```python
# In models.py QSO dataclass:
sig: Optional[str] = None           # e.g. "POTA"
my_sig: Optional[str] = None        # e.g. "POTA"
my_sig_info: Optional[str] = None   # e.g. "K-1234"

# In adif.py FIELD_MAP:
"sig": "SIG",
"my_sig": "MY_SIG",
"my_sig_info": "MY_SIG_INFO",
```

mlogger-pota populates these when building QSOs for a POTA activation session:
- `my_sig = "POTA"`
- `my_sig_info = "K-1234"` (the park reference)

#### 7.2 Session/Activation Model (MEDIUM PRIORITY)

mlogger-lib's `LogBook` has `activity_type` and basic metadata but no concept
of a "session" with start/end times and park-specific fields. Options:

- **Option A:** Extend `LogBook` with optional session metadata fields
- **Option B:** Keep PotaSession as a mlogger-pota-only concept, mapping to
  LogBook at export time

**Recommendation:** Option B — keeps mlogger-lib activity-agnostic.

#### 7.3 Async/Thread-Safe Store Access (MEDIUM PRIORITY)

`SQLiteStore` currently uses a single `sqlite3.Connection` which isn't safe
across async contexts. The FastAPI backend will need either:
- Per-request connections with `check_same_thread=False`
- A connection pool or queue-based access pattern
- Running store operations in a thread executor

**Recommendation:** Add a `thread_safe=True` option to `SQLiteStore.__init__`
that sets `check_same_thread=False` and uses a threading lock for writes.
This keeps the lib change minimal.

---

## 8. mlogger-lib Integration — Updated After PR

**Status:** ✅ **COMPLETE** — mlogger-lib now has full support for POTA ADIF fields
via the generic `extra` dict pattern. See Section 7.1 for details.

**What changed:**
- `QSO` dataclass gained `extra: dict[str, str] = field(default_factory=dict)`
- `adif_encode()` emits all entries in `extra` as raw ADIF tags
- `QSO.from_adif_record()` recognizes 8 known extra tags (SIG, MY_SIG, MY_SIG_INFO,
  SIG_INFO, POTA_REF, SOTA_REF, WWFF_REF, CONTEST_ID) and populates `extra` on decode
- Both JSONL and SQLite stores serialize/deserialize `extra` correctly
- All 129 tests pass

**How mlogger-pota will use it:**

```python
from mlogger.log.models import QSO

# Create a POTA QSO with SIG_INFO fields
qso = QSO(
    dx_call="W1AW",
    mode="FT8",
    dial_freq=14074000,
    time_on=datetime.now(timezone.utc),
    rst_sent="-08",
    rst_rcvd="-12",
    operator="NQ0M",
    station_callsign="NQ0M",
    extra={
        "SIG": "POTA",
        "MY_SIG": "POTA",
        "MY_SIG_INFO": "K-1234"  # The park reference being activated
    }
)

# ADIF output:
# <SIG:4>POTA <MY_SIG:4>POTA <MY_SIG_INFO:6>K-1234 <EOR>
```

**No further mlogger-lib changes are needed for mlogger-pota's core ADIF export.**

---

## 8. Electron Application Design

### Process Lifecycle

```
Electron Main Process
├── Spawns Python backend: `python -m mlogger_pota.backend`
├── Waits for health check: GET /api/health (poll up to 10s)
├── Opens BrowserWindow loading frontend
├── On quit: sends SIGTERM to Python, waits for graceful shutdown
└── If Python crashes: shows error dialog, offers restart
```

### Frontend ↔ Backend Connection

- Frontend connects to `http://localhost:<port>` (REST) and `ws://localhost:<port>/ws/events`
- Port is configurable, default `8765`
- Backend binds to `127.0.0.1` only (no external exposure)

### Key Behaviors

- **Offline-first:** No internet needed. All data is local SQLite.
- **Auto-save:** Every QSO is persisted immediately via LogStore.append().
- **Graceful degradation:** If FLRig is offline, freq/mode fields show "N/A"
  but logging continues. Same for WSJT-X.
- **Window close:** Backend continues running until explicitly stopped or
  Electron main process exits.

---

## 9. UI Design (Greenfield)

### Main Layout

```
┌─────────────────────────────────────────────────────────────────┐
│ [Session: K-1234 NQ0M FN20]            [●Rig] [●WSJT-X] [⚡32]│
├───────────────────────────┬─────────────────────────────────────┤
│                           │                                     │
│   QSO Entry Form          │   Rig Status Panel                  │
│                           │                                     │
│   Callsign: [________]    │   Freq: 14.074.1 MHz               │
│   Mode:     [FT8    ▾]    │   Mode: FT8                         │
│   Freq:     [14074100]    │   S-Meter: S7                       │
│   RST S:    [599    ]     │                                     │
│   RST R:    [599    ]     │─────────────────────────────────────│
│   Grid:     [________]    │                                     │
│   Comments: [________]    │   WSJT-X Activity                   │
│                           │   [-12] CQ NQ0M FN20               │
│   [Log QSO]  [Clear]     │   [-08] K6GTE CM97                  │
│                           │   [-15] CQ DX W1AW                  │
├───────────────────────────┴─────────────────────────────────────┤
│                                                                 │
│   Log Table (sortable, filterable)                              │
│   #  │ Call   │ Freq     │ Mode │ RST S │ RST R │ Grid │ Time  │
│   1  │ K6GTE  │ 14.074   │ FT8  │ -08   │ -12   │ CM97 │ 2103Z │
│   2  │ W1AW   │ 14.074   │ FT8  │ -10   │ -15   │ FN31 │ 2105Z │
│   ...                                                              │
├─────────────────────────────────────────────────────────────────┤
│ Status: Online | QSOs: 32 | Parks: 1 | Time: 02:15:33        │
└─────────────────────────────────────────────────────────────────┘
```

### Views / Panels

1. **Session Header** — Park reference, activator callsign, grid, status indicators
2. **QSO Entry** — Manual entry form, auto-populated from rig/WSJT-X
3. **Rig Panel** — Live frequency, mode, S-meter (read-only from FLRig)
4. **WSJT-X Panel** — Scrolling decode activity, status
5. **Log Table** — Full QSO list, sortable by any column, searchable
6. **Status Bar** — Connection indicators, QSO count, session timer
7. **Export Dialog** — Preview ADIF, download to file

### UX Principles

- **Big targets** — field-friendly UI, easy to hit with cold/fat fingers
- **Minimal clicks to log** — auto-fill from rig + WSJT-X, one-click log
- **Dark theme default** — outdoor visibility
- **Keyboard shortcuts** — Enter to log, Ctrl+E to export, etc.
- **No blocking operations** — everything async, spinner states for exports

---

## 10. Development Phases

### Phase 1: Foundation (Week 1-2)
- [ ] Set up project structure (backend + frontend skeletons)
- [ ] FastAPI app with health endpoint
- [ ] Electron shell that spawns backend, shows placeholder UI
- [ ] mlogger-lib editable install, basic import smoke test
- [ ] SQLite store integration (create/read QSOs via API)
- [ ] Update mlogger-lib with SIG/MY_SIG/MY_SIG_INFO fields (see §7.1 — issue filed)

### Phase 2: Core Logging (Week 3-4)
- [ ] REST API: full QSO CRUD
- [ ] Frontend: QSO entry form + log table
- [ ] Manual QSO logging end-to-end
- [ ] Session management (create/activate/end)
- [ ] Duplicate detection ("already worked on this band/mode")
- [ ] Basic dark theme UI

### Phase 3: Rig + WSJT-X Integration (Week 5-6)
- [ ] Rig service: FLRig polling loop, WebSocket broadcast
- [ ] WSJT-X service: listener, QSO auto-log, WebSocket events
- [ ] Frontend: rig status panel, WSJT-X activity panel
- [ ] Auto-populate QSO form from rig freq/mode
- **Auto-log WSJT-X QSOs immediately** on receipt — no confirmation dialog (configurable via settings if needed later)
- [ ] Connection status indicators

### Phase 4: POTA ADIF Export (Week 7)
- [ ] POTA-flavored ADIF generator (SIG_INFO, MY_SIG_INFO)
- [ ] Export dialog with preview
- [ ] File save dialog (Electron native)
- [ ] Session statistics (QSO count, band/mode breakdown)
- [ ] ADIF validation (basic field completeness checks)

### Phase 5: Polish & Offline Hardening (Week 8)
- [ ] Auto-save verification (data survives crash)
- [ ] Graceful degradation when rig/WSJT-X unavailable
- [ ] Keyboard shortcuts
- [ ] Error handling & recovery dialogs
- [ ] Package as AppImage via electron-builder + AppImage tooling (Linux primary)
- [ ] README + development docs

### Future (Post-MVP)
- [ ] POTA API integration (park lookup, log upload)
- [ ] Multi-park activations (multi-ref sessions)
- [ ] QSL card generation
- [ ] LotW upload integration
- [ ] Cross-platform packaging (Windows, macOS)
- [ ] FlatPak / Snap distribution
- [ ] Import ADIF from other loggers

---

## 11. Key Design Decisions to Confirm

1. **SIG_INFO approach** — Option A (extend mlogger-lib QSO dataclass) vs
   Option B (POTA post-processor in mlogger-pota)? (§7.1)

2. **JS framework** — Svelte is recommended, or do you prefer React/Vue/something else?

3. **WSJT-X auto-log behavior** — Auto-log every QSO immediately, or show
   a confirmation prompt before logging? Or make it configurable?

4. **Port selection** — Hardcoded default (8765) or auto-pick an available port?

5. **Python distribution** — Ship with embedded Python (via PyInstaller/cx_Freeze),
   or require user to have Python installed?

6. **Multiple simultaneous activations** — Single session at a time, or
   support multiple parks in one session (multi-ref activation)?

---

## 12. Dependencies

### Python (backend)
```
fastapi>=0.104
uvicorn>=0.24
pydantic>=2.0
pydantic-settings>=2.0
mlogger-lib>=0.2.0   # Requires the `extra` dict support for POTA ADIF fields
websockets>=12.0
```

**Note:** mlogger-lib v0.2.0+ is required for the `extra` dict pattern that
enables POTA SIG_INFO ADIF export. Install from PyPI once v0.2.0 is published,
or via editable install from the mlogger-lib repo for development.

### Node (frontend + Electron)
```json
{
  "dependencies": {
    "electron": "^28.0",
    "svelte": "^4.0",
    "reconnecting-websocket": "^4.4"
  },
  "devDependencies": {
    "vite": "^5.0",
    "@sveltejs/vite-plugin-svelte": "^3.0",
    "typescript": "^5.0",
    "electron-builder": "^24.0"
  }
}
```

---

## 13. Testing Strategy

- **Backend unit tests** — pytest, test each API endpoint, mock mlogger-lib
  where needed (FlrigClient, WSJTXListener)
- **Backend integration tests** — real SQLite store, test full CRUD flow
- **WebSocket tests** — verify event delivery using `websockets` test client
- **ADIF export tests** — generate ADIF, validate field presence and format
- **Frontend tests** — Vitest for component tests (if warranted)
- **End-to-end smoke test** — launch Electron, verify backend health, log a
  manual QSO, export ADIF

---

## 14. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| mlogger-lib SQLiteStore not thread-safe | Concurrent REST + WSJT-X writes corrupt DB | Add thread_safe mode (§7.3) or use per-request connections |
| FLRig polling blocks async event loop | UI freezes on rig timeout | Run rig poller in background thread, not in async handler |
| WSJT-X UDP messages arrive faster than UI can render | Laggy activity panel | Throttle/batch WebSocket broadcasts (e.g. max 10/sec) |
| Electron + Python packaging complexity | Users can't install/run | Start with dev-only (documented setup), package later |
| POTA ADIF format changes | Exports rejected | Keep ADIF generation isolated, easy to update |

---

## 15. Design Decisions (Resolved)

| # | Question | Decision |
|---|----------|----------|
| 1 | SIG_INFO approach (§7.1) | **Generic `extra` dict** — mlogger-lib QSO dataclass now has `extra: dict[str, str]` that can hold any ADIF tag not in FIELD_MAP. This is **better than Option A** (explicit sig/my_sig/my_sig_info fields) because it's more flexible and works for any activity program. GitHub issue #1 closed as completed. |
| 2 | Frontend framework | **Svelte** (with SvelteKit if routing grows) |
| 3 | WSJT-X auto-log behavior | **Immediate** — log the contact as soon as WSJT-X sends the log message, no confirmation prompt |
| 4 | Backend port | **Dynamic** — pick an available port at runtime at startup. Electron discovers it via the backend's stdout or a known IPC channel. |
| 5 | Python distribution | **AppImage** for initial distribution; FlatPak/Snap deferred to later. |
| 6 | Multi-park session support | **Deferred** to post-MVP. Single park per session for now. |

### Port Discovery Strategy

Since the backend picks a random available port, the Electron main process needs
to learn which port was chosen. Two viable approaches:

1. **Stdout line protocol** — Backend prints `MLOGGER_POTA_PORT=XXXXX` to stdout
   on startup; Electron's spawned process reads it before showing the UI.
2. **Well-known lock file** — Backend writes port to
   `$XDG_RUNTIME_DIR/mlogger-pota/port` on startup; Electron reads it.

**Recommended:** Option 1 (stdout protocol) — simpler, no filesystem state to
clean up, and works the same on all platforms.

---

*Plan created: 2026-07-20*
*Based on: mlogger-lib v0.1.0, mlogger-fd architecture patterns*
