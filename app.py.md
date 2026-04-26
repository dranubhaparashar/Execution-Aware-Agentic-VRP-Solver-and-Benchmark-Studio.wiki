# Function Reference — `app.py`

> Streamlit UI orchestration layer. 845 lines, 6 tabs, sidebar controls, run loop, AI Agent integration. Imports from `base_engine.py`, `compare_backends.py`, and `vrp_agent.py`.

---

## File Structure

`app.py` is a single Streamlit script (no `if __name__ == "__main__"` — Streamlit re-executes top-to-bottom on every interaction). It has 8 helper functions and ~700 lines of inline UI code organized as:

1. Imports & path setup (lines 1-43)
2. Helper functions (lines 45-100)
3. Page config & sidebar (lines 102-340)
4. Main run loop (lines 350-470)
5. 6 result tabs (lines 475-845)

---

## Module-Level Constants & Imports

| Lines | Purpose |
|---|---|
| 1-15 | Standard library imports: `os`, `re`, `time`, `json`, `random`, `pathlib.Path`, `typing` |
| 17-22 | Third-party: `streamlit as st`, `pandas as pd`, `numpy as np`, `plotly.express as px`, `streamlit_folium.st_folium` |
| 24-28 | Local imports from `base_engine` (5 agents + helpers) and `compare_backends` (BackendConfig, run_backend_suite, save/load helpers) |
| 30 | `st.set_page_config(page_title="VRP Backend Live Compare", layout="wide")` — wide layout, full-width charts/tables |
| 32-43 | `LOCAL_SYNTHETIC_DATA_CANDIDATES` and `LOCAL_NOTEBOOK_ARTIFACTS_CANDIDATES` lists — auto-discovery paths checked in priority order: env var → `./data` → `./synthetic_data` → `../data` → `../synthetic_data`. This is what makes the app HF-Spaces-portable. |

---

## Helper Functions

### `_pick_first_match(candidates: List[str]) -> Optional[Path]`

**Lines:** 45-51 · **Returns:** First Path that exists, or `None`

```python
def _pick_first_match(candidates: List[str]) -> Optional[Path]:
    for c in candidates:
        if not c:
            continue
        p = Path(c).expanduser()
        if p.exists():
            return p
    return None
```

**What it does:** Walks a list of candidate paths (skips empty strings), expands `~`, returns the first one that physically exists on disk. Used to auto-discover the data folder without hardcoded WSL paths.

---

### `find_local_input_files() -> Dict[str, Optional[Path]]`

**Lines:** 53-77 · **Returns:** Dict mapping logical file names → resolved Paths (or None)

**What it does:** Scans the discovered data folder for the 5 required CSVs. Recognises both versioned filenames (`orders_40000.csv`, `routes_400.csv`) and generic names (`orders.csv`, `routes.csv`).

**Logic:**
1. Calls `_pick_first_match(LOCAL_SYNTHETIC_DATA_CANDIDATES)` to find the data folder
2. Returns `{"orders": None, "routes": None, ...}` if nothing found
3. Otherwise builds a `glob`-based lookup for each file type:
   - `orders` matches `orders*.csv` (e.g., `orders_40000.csv`)
   - `routes` matches `routes*.csv`
   - `depots` matches `depots*.csv`
   - `accounts` matches `accounts*.csv`
   - `goal_profiles` matches `goal_profiles*.csv`
4. For each, picks the first match found in the folder

**Why this matters:** The user can drop a fresh dataset into `./data/` and the app picks it up automatically — no UI uploads needed.

---

### `find_default_artifact_root() -> str`

**Lines:** 79-89 · **Returns:** String path to artifacts folder (auto-created if missing)

**What it does:** Returns the first existing artifact path from the candidate list, or falls back to creating `./artifacts` next to `app.py`. Used to pre-fill the sidebar text input for "Notebook artifacts root folder."

---

### `progress_cb(message: str)`

**Lines:** 402-405 · **Defined inside the run-loop block**

**What it does:** A closure that wraps `st.empty()` and updates a status placeholder during the long-running backend solves. Passed into `run_backend_suite()` as the `progress_callback` parameter.

```python
def progress_cb(message: str):
    progress_placeholder.info(f"⚙️ {message}")
```

**Why it's a closure:** It needs to reference `progress_placeholder` from the enclosing scope. Without this, you'd see no feedback during the 10-15 minute solve.

---

### `_safe_scenario_list(df: pd.DataFrame) -> List[str]`

**Lines:** 503-507 · **Returns:** Sorted list of unique scenario IDs

**What it does:** Defensive helper that returns `df["Scenario"].unique()` sorted, but returns `[]` if the column is missing or the df is empty. Used in the dropdowns of tabs 1-3.

---

### `_safe_filter_scenario(df: pd.DataFrame, scenario_key: str) -> pd.DataFrame`

**Lines:** 509-513 · **Returns:** Filtered DataFrame

**What it does:** Returns `df[df["Scenario"] == scenario_key]` but handles missing columns gracefully.

---

### `_run_quick(prompt: str)` (inside AI Agent tab)

**Lines:** 720-735 · **Closure inside `with tabs[5]:`**

**What it does:** Wraps the agent's `chat()` method for the 8 quick-action buttons. Sequence:
1. Appends user prompt to `st.session_state["agent_messages"]`
2. Wraps `agent.chat(prompt)` in a `try/except` and `st.spinner` for UX feedback
3. Updates a status placeholder via callback
4. Appends the response to message history

**Why it's needed:** The 8 quick-action buttons (Analyze all, Detect violations, etc.) all call `_run_quick(...)` with different fixed prompts. Without this helper you'd duplicate the spinner/error/append logic 8 times.

---

### `agent_progress(msg)` (closure inside AI Agent tab)

**Lines:** 686-688 · **Closure**

**What it does:** Updates `agent_status` (an `st.empty()` placeholder) with a progress message. Passed into `VRPOrchestrator(progress_cb=agent_progress)` so the agent can stream tool-call status to the UI ("Agent calling: detect_violations(...)").

---

## Inline UI Code (the other ~700 lines)

These aren't functions but they're the bulk of the file. Reference by section:

### Sidebar (lines 102-340) — `with st.sidebar:`

| Line range | Component | Purpose |
|---|---|---|
| 105-156 | File uploaders (5 × `st.file_uploader`) + auto-load fallback to `find_local_input_files()` | Lets user upload CSVs OR auto-loads from `./data/` |
| 160-172 | `selected_backends = st.multiselect(...)` with all 7 backends + Esri | Which backends to compare |
| 175-185 | `notebook_artifacts_root = st.text_input(...)` | Path to artifacts folder |
| 187-225 | Per-backend radio: "Run live now" vs "Load saved workbook from artifacts" | **NEW:** auto-detects which artifacts exist and defaults to load when found |
| 227-275 | Esri radio (4 options including upload) with auto-detection of saved artifact | Esri requires special handling |
| 277-340 | BackendConfig dataclass fields exposed as 28 sliders/text inputs | Solver tuning |

### Run loop (lines 350-470) — `if st.sidebar.button("▶️ Build comparison"):`

| Line range | Purpose |
|---|---|
| 350-395 | Validates inputs are loaded, shows error if any CSV missing |
| 396-405 | Creates `progress_placeholder = st.empty()` and the `progress_cb` closure |
| 407-465 | Calls `run_backend_suite(backends=selected, config=cfg, progress_callback=progress_cb, ...)` — the main solve. Wraps in try/except. |
| 466-470 | Stores result in `st.session_state["results"]` for the tabs to read |

### Tab 0 — Overview (lines 477-492)

Reads `results` from session state, displays:
- 4 KPIs (`st.metric`): backend count, scenarios per backend, orders, routes
- Concatenated `scenario_summary` table across all backends
- Concatenated `scenario_timings` table

### Tab 1 — KPI Comparison (lines 494-523)

`st.selectbox` for scenario filter + 6 Plotly bar charts via `px.bar(...)`:
1. AssignedOrders by backend
2. RoutesUsed by backend
3. TotalDistanceKm by backend
4. TotalTravelMinutes by backend
5. LateMinutes by backend
6. RuntimeSeconds by backend (from `scenario_timings`)

### Tab 2 — Map Explorer (lines 525-569)

Three cascading dropdowns (backend → scenario → route) + `st_folium(render_route_map(...), width=1100, height=600)`. Calls `render_route_map()` from `base_engine.py`.

### Tab 3 — Scenario Tables (lines 571-630)

Two dropdowns (backend + scenario), then 4 expanders:
- Summary metrics
- Scenario actions (human-readable changes)
- Routes detail
- Stops detail (per-order timing)

### Tab 4 — Export (lines 632-650)

Single `st.download_button` calling `build_compare_excel(results)` from `compare_backends.py`. The Excel contains 4 sheets per backend (32 sheets for 8 backends).

### Tab 5 — AI Agent (lines 652-845)

Detailed breakdown:

| Line range | What it does |
|---|---|
| 654-684 | Imports `VRPOrchestrator`, instantiates it once per session via `st.session_state["vrp_agent"]`. Re-syncs `agent.results = results` on every rerun so it sees the latest backend runs. |
| 690-712 | 4 quick-action button columns calling `_run_quick(...)` with fixed prompts |
| 714-740 | 4 reactive event button columns (sick technician, urgent order, cancellation, shift change) — each builds a contextual prompt for the agent |
| 745-775 | Conversation display: iterates `st.session_state["agent_messages"]` and renders via `st.chat_message` |
| 777-810 | `st.chat_input(...)` block — when user types, calls `agent.chat(...)` with the same spinner/status pattern |
| 812-825 | Tool calls log expander — shows every `agent.get_tool_calls_log()` entry |
| 827-845 | "Example prompts" expander listing 8 starter questions |

---

## Streamlit Session State Keys

| Key | Type | Purpose |
|---|---|---|
| `results` | `Dict[str, dict]` | All backend bundles, keyed by backend name |
| `vrp_agent` | `VRPOrchestrator` | Persists agent across reruns (saves Gemini chat session) |
| `agent_messages` | `List[dict]` | Chat history for AI Agent tab |
| `source_mode__{backend}` | `str` | Per-backend run-vs-load radio choice |

---

## Key Things to Know When Modifying This File

1. **Streamlit reruns on every widget interaction.** The whole script executes top to bottom every time a button is clicked. State only persists via `st.session_state` or `@st.cache_data`.

2. **`results` is read at module top-level.** Tab code can simply do `if results:` because results is set during the run-button block.

3. **Adding a new backend** requires three places:
   - Sidebar `selected_backends` multiselect options (line 164)
   - The artifact auto-detection loop (line 192)
   - The corresponding `run_*_backend` function in `compare_backends.py`

4. **Adding a new tab** requires:
   - Adding to `tabs = st.tabs([...])` at line 475
   - Adding a `with tabs[N]:` block at the bottom

5. **The auto-load logic** depends on filename matching `_sanitize_name(backend_name)` — see `compare_backends.py` line 3876.
