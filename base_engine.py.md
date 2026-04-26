# Function Reference — `base_engine.py`

> Core domain layer. 933 lines, 5 agents (Intake, Policy, Assignment, Explain, Scenario), plus utility functions for I/O, geometry, scenario orchestration, and Folium map rendering. This file defines the fundamental data model and the `run_all_scenarios()` baseline solver that all 8 backends in `compare_backends.py` build on.

---

## Module Constants

### `DEFAULT_SCENARIOS` (lines 17-37)

A list of 18 tuples `(scenario_id, label, area)` — the canonical scenario catalogue used everywhere in the system. Three areas: `BASE`, `Execution-Aware Scheduling` (EAS_1-4), `Real-Time Scheduling` (RT_1-7), `Goal-Based Scheduling` (GB_1-6).

---

## Top-Level Functions

### `load_inputs_from_uploads(orders_file, routes_file, accounts_file, depots_file, goal_profiles_file)` [lines 40-88]

**Returns:** `Dict[str, pd.DataFrame]` with keys: `orders`, `routes`, `accounts`, `depots`, `goal_profiles`

**Inputs:** 5 file-like objects (Streamlit `UploadedFile` or `Path`). Falls back to None for any missing.

**What it does:**
1. Reads each CSV via `pd.read_csv` with try/except for schema robustness
2. **Coerces datetime columns** — `TimeWindowStart1`, `TimeWindowEnd1`, `EarliestStartTime`, `LatestStartTime` to `pd.Timestamp` via `pd.to_datetime(errors="coerce")`
3. **Joins accounts → orders** on `AccountId` to inject `GoalProfile` per order
4. **Defensive type coercion** — `Priority` to int, `SLAFlag` to int, lat/lon to float
5. Returns the dict; raises if any required CSV missing

**Why this matters:** Every backend calls this once at the top of its run. Inconsistent date parsing across CSVs would corrupt time-window math.

---

### `extract_notebook_headings(uploaded_file)` [lines 91-99]

**Returns:** `List[str]` of `# heading`, `## heading` strings from a Jupyter notebook

**What it does:** Reads a `.ipynb` via `nbformat.read()`, walks markdown cells, regex-extracts top-level headings. Used by the optional "upload notebook" button to pre-fill scenario action descriptions.

---

### `haversine_km(lat1, lon1, lat2, lon2)` [lines 102-110]

**Returns:** `float` distance in kilometres

**Formula:**
```python
R = 6371.0  # Earth radius in km
phi1, phi2 = radians(lat1), radians(lat2)
dphi = radians(lat2 - lat1)
dlam = radians(lon2 - lon1)
a = sin(dphi/2)**2 + cos(phi1)*cos(phi2)*sin(dlam/2)**2
return 2 * R * asin(sqrt(a))
```

**Why this matters:** Used everywhere as the default distance metric. Fast (no HTTP call) but approximates great-circle, not road distance. OSRM backend overrides this with real road routing.

---

### `_skill_set(value)` [lines 113-116]

**Returns:** `set[str]` of skill tags

**What it does:** Splits a string like `"electrical,fiber,coax"` on commas, strips whitespace, lowercases. Returns empty set if value is null/NaN.

---

### `goal_weights(goal_profiles_df, profile_name, override=None)` [lines 119-140]

**Returns:** `Dict[str, float]` with keys: `travel`, `rating`, `sla`, `overtime`, `skill`, `priority`, `depot_mismatch`, `load_ratio`

**What it does:**
1. Looks up `profile_name` in `goal_profiles_df`
2. Falls back to defaults if profile not found: `{travel:1.0, rating:0.4, sla:0.6, overtime:0.5, skill:0.9, priority:0.4}`
3. Applies `override` dict if provided (merges on top of profile)
4. Returns the merged weight dict

**Why this matters:** Drives the GB scenarios (GB_1 sets `travel=2.2`, GB_4 sets `sla=2.8`). Every assignment cost calculation reads this.

---

### `build_impacted_subset(orders, routes, depots, max_orders, max_routes, depot_focus, random_seed, sample_by_priority)` [lines 143-189]

**Returns:** Tuple `(orders_subset, routes_subset, depots_subset, focus_depot_name)`

**What it does:** Reduces 40,000 orders + 400 routes down to a manageable 150 / 20 subset for solving:
1. Picks the focus depot — either the explicit `depot_focus` param or the depot with the most orders
2. Filters orders with `PreferredDepot == focus_depot_name` (or no preference)
3. **Smart sampling** — if `sample_by_priority=True`, sorts by `(SLAFlag DESC, Priority DESC)` then takes top `max_orders`. Otherwise random sample with `random_seed`
4. Filters routes with `StartDepotName == focus_depot_name`, takes top `max_routes`
5. Filters depots to just the focus one

**Why subsetting:** OR-Tools and PyVRP cannot solve 40K orders in reasonable time. The subset preserves operational realism (same depot, mix of priorities) while staying solvable.

---

### `map_catalog_to_requirements()` [lines 673-705]

**Returns:** `pd.DataFrame` with columns: `Requirement`, `ScenarioKeys`, `Area`

**What it does:** Static lookup that maps high-level requirements (e.g., "handle technician sick calls") to scenario keys (e.g., `["RT_6"]`). Used to build the requirement_checklist sheet in the Excel export.

---

### `run_all_scenarios(inputs, max_orders, max_routes, depot_focus, random_seed, speed_kmph, fast_mode, sample_by_priority, use_agents, use_two_opt, strict_skill_bias, progress_cb)` [lines 708-822]

**Returns:** Full bundle dict with `scenario_summary`, `route_output_all`, `stop_output_all`, etc.

**What it does:** The **baseline solver** that the Greedy backend uses, also called by other backends as the "first solve" before re-optimization. Loop:

```
for scenario_key, label, area in DEFAULT_SCENARIOS:
    1. apply ScenarioAgent.apply(scenario_key, orders, routes)
       → mutated orders, routes
    2. instantiate AssignmentAgent + PolicyAgent
    3. call AssignmentAgent.assign_and_sequence(...)
       → routes_df, stops_df, summary
    4. call ExplainAgent.actions_for(scenario_key)
       → human-readable action list
    5. accumulate into all_summaries, all_routes, all_stops
    6. progress_cb(f"Scenario {scenario_key} done")
```

After all 18 scenarios complete:
- Concatenates DataFrames
- Adds `Backend="Impacted-Subset Greedy + 2-opt"` column
- Builds run_meta with timing
- Returns the bundle

**Why this matters:** This is the canonical reference implementation. All 8 backends produce results in the same shape, so the UI doesn't need backend-specific logic.

---

### `build_download_bundle(bundle)` [lines 825-836]

**Returns:** `bytes` (xlsx file)

**What it does:** Writes a single backend's bundle to an in-memory Excel file with sheets: `scenario_summary`, `scenario_actions`, `route_output_all`, `stop_output_all`, `order_output_all`, `scenario_timings`, `requirement_checklist`, `run_meta`.

Used by `save_backend_artifacts()` in `compare_backends.py` to persist results to disk.

---

### `render_route_map(stops_df, depots_df, scenario_name, route_name=None)` [lines 839-933]

**Returns:** `folium.Map` object (rendered by Streamlit via `st_folium()`)

**What it does:** Renders an interactive Leaflet map showing routes for a given scenario:
1. Filters `stops_df` to the scenario (and optionally a single route)
2. Computes map bounds + centre from coordinates
3. Creates `folium.Map(tiles="CartoDB Positron")` for clean monochrome basemap
4. Plots depots as **home icons** (`folium.Icon(icon="home")`)
5. For each route, picks a colour from a 10-colour palette (`PALETTE` list at line 845)
6. Draws **circle markers** at each stop with popup containing OrderId, sequence, ETA, late minutes
7. Draws **polylines** connecting stops in sequence order
8. Calls `_empty_map()` if no stops (returns blank map with text)

**Helper:** `_empty_map()` at line 845 — returns a base Folium map for the empty case.

---

## `IntakeAgent` Class (lines 192-202)

Validates inputs are present and minimally well-formed.

### `__init__(self, inputs)` [193-194]
Stores the inputs dict.

### `summarize(self) -> Dict[str, int]` [196-202]
Returns `{"order_count": N, "route_count": N, "depot_count": N, "account_count": N, "goal_profile_count": N}`. Raises `RuntimeError` if any required column missing.

---

## `PolicyAgent` Class (lines 205-215)

Computes assignment cost weights per order based on its goal profile.

### `__init__(self, goal_profiles, strict_skill_bias)` [206-208]
Stores `goal_profiles_df` and the `strict_skill_bias` flag (when True, clamps `skill_weight >= 0.95`).

### `weights_for_order(self, order_row, override=None) -> Dict[str, float]` [210-215]
Reads `order_row["GoalProfile"]`, calls top-level `goal_weights(...)` to resolve, optionally clamps skill weight. Returns the weights dict.

---

## `AssignmentAgent` Class (lines 218-531)

The core solver. ~313 lines. Implements greedy nearest-neighbour insertion with 2-opt refinement.

### `__init__(self, depots_df, speed_kmph, use_two_opt)` [219-222]
Stores the depot DataFrame and speed in km/h. Caches a depot lat/lon lookup dict.

### `_score_route(self, order, route, weights, route_state) -> float` [224-260]

The cost function. Returns a scalar where lower = better assignment.

**Formula breakdown:**
```python
score = weights["travel"]   * distance_km
      + weights["rating"]   * (5.5 - tech_rating) * 10
      + weights["sla"]      * eta_pressure_score
      + weights["overtime"] * (overtime_risk_min / 60)
      + weights["skill"]    * skill_mismatch * (90 + 30 * mismatch_severity)
      + 4.0 * depot_mismatch_flag
      + 12.0 * load_ratio  # current_orders / MaxOrderCount
      - weights["priority"] * priority_value  # 1-5
```

**Components:**
- `distance_km`: from current route end (or depot if empty) to the order via `haversine_km`
- `eta_pressure_score`: `max(0, expected_arrival - TimeWindowStart1) / 60` — penalises late arrival
- `overtime_risk_min`: `max(0, projected_route_end - OvertimeStartTime)` — penalises overflow
- `skill_mismatch`: 1.0 if order requires skills the route doesn't have, 0.0 otherwise (or 0.5 partial)
- `depot_mismatch_flag`: 1 if order's `PreferredDepot != route.StartDepotName`

**Why this matters:** Every backend that uses greedy insertion (Greedy, Hybrid, Adaptive, OSRM) calls a variant of this. Tweaking the constants `(5.5, 10, 60, 90-120, 4, 12)` rebalances the global trade-off.

### `_improve_route_two_opt(self, df, depot_lat, depot_lon) -> pd.DataFrame` [262-286]

Standard 2-opt refinement. Iterates through all pairs `(i, j)` in the route sequence, checks if reversing the segment `[i:j+1]` reduces total path distance, applies if so. Repeats until no improvement.

**Complexity:** O(n²) per pass, typically converges in 3-5 passes for `n=20` stops per route.

### `_path_distance(self, coords) -> float` [288-292]
Sums haversine distances along a list of (lat, lon) tuples.

### `assign_and_sequence(self, orders_df, routes_df, policy_agent, scenario_name, area, override_weights=None) -> Tuple[pd.DataFrame, pd.DataFrame, dict]` [294-531]

The main solver. ~237 lines. **Pipeline:**

1. **Sort orders by urgency** (line ~310): `(SLAFlag DESC, Priority DESC, TimeWindowEnd1 ASC)` — most urgent first
2. **Initialize route states** (line ~325): per-route dict tracking `current_lat/lon`, `current_time`, `assigned_orders`, `total_distance`, `late_minutes`, etc.
3. **Greedy insertion loop** (lines 340-450):
   - For each order in urgency order:
     - For each route, call `_score_route(order, route, weights, route_state)`
     - Pick the route with lowest score that has remaining capacity
     - If no route can fit, mark order as unassigned with reason
     - Otherwise update the route state (add order, advance time, accumulate distance)
4. **2-opt refinement** (line ~452): if `use_two_opt=True`, call `_improve_route_two_opt` per route
5. **Build output DataFrames** (lines 460-525):
   - `routes_df` with one row per route: AssignedOrders, TotalDistanceKm, LateMinutes, OvertimeMinutes, etc.
   - `stops_df` with one row per stop: Sequence, ArrivalTime, ServiceStart, DepartTime, late detection
6. **Compute summary**: total distance, total late, total overtime, route count
7. Returns `(routes_df, stops_df, summary_dict)`

**Why this is the heart of the system:** Every backend produces output in this shape. The cost function and urgency sort are the two main knobs.

---

## `ExplainAgent` Class (lines 534-556)

### `actions_for(self, scenario_key) -> List[str]` [535-556]

Static lookup table from scenario_key → list of human-readable action strings. For example:

```
"RT_6" → [
    "Detected technician unavailability for top-rated route",
    "Removed route entirely from scope",
    "Re-optimized assignments across remaining technicians",
    "Validated zero late or overtime in result",
]
```

Used to populate the "Scenario Actions" tab in Streamlit.

---

## `ScenarioAgent` Class (lines 559-670)

The mutation engine. Applies the scenario-specific transformation to orders/routes.

### `__init__(self, random_seed)` [560-561]
Seeds Python's `random` module.

### `apply(self, scenario_key, orders, routes) -> Tuple[pd.DataFrame, pd.DataFrame]` [563-670]

The main dispatcher. ~108 lines. Big `if/elif` chain over `scenario_key`:

| Scenario | What it mutates |
|---|---|
| BASE | No-op, returns inputs unchanged |
| EAS_1 | `pick_order(orders)` then `TimeWindowStart1 += 60min`, `TimeWindowEnd1 += 60min` |
| EAS_2 | `pick_order(orders)` then `ServiceTime += 40` |
| EAS_3 | `pick_order(orders)` then `PreferredDepot = different_depot`, `Priority = 5` |
| EAS_4 | Two orders mutated: order 1 ServiceTime +30, order 2 TimeWindowStart1 +45 |
| RT_1 | **Inject new order** with Priority=5, SLAFlag=1, TimeWindowEnd-Start = 120 min |
| RT_2 | Drop top-priority order entirely (`orders = orders.drop(top_idx)`) |
| RT_3 | Multiply ServiceTime by 1.35 on 3 random orders |
| RT_4 | `pick_route(routes)` then `EarliestStartTime += 90min`, `MaxOrderCount -= 6` |
| RT_5 | 3 orders: `TimeWindowEnd1 = TimeWindowStart1 + 90 min` (shrink to 90min window) |
| RT_6 | Drop the top-rated route entirely (`routes = routes.drop(top_route_idx)`) |
| RT_7 | Combine EAS_2 + EAS_1 + RT_4 mutations sequentially |
| GB_1-6 | No order/route mutation — just signal to the caller to use override weights (returned via `actions_for`) |

### Helper methods inside `apply()`:

#### `pick_order(orders) -> int` [573-575]
Returns the index of the highest-priority order (used as the "top" in EAS scenarios).

#### `pick_route(routes) -> int` [577-579]
Returns the index of the highest-rated route.

**Why this design:** Centralizing all mutations in one place means new backends don't need to re-implement scenario logic — they just call `ScenarioAgent.apply()` and solve the result.

---

## Helper Function

### `_empty_map() -> folium.Map` [845-855]

Returns a base Folium map centred on `[39.5, -98.35]` (geographic centre of US) with a "No data" text overlay. Used when `render_route_map` is called with empty inputs.

---

## Key Things to Know When Modifying This File

1. **Adding a new scenario** requires:
   - Adding to `DEFAULT_SCENARIOS` list at line 17
   - Adding an `elif scenario_key == "X":` branch in `ScenarioAgent.apply()`
   - Adding actions in `ExplainAgent.actions_for()`

2. **Tweaking the cost function** — modify `_score_route()` at line 224. Be careful: the magnitudes interact (a `weights["sla"]` change of 0.1 has very different effects depending on the eta_pressure constant).

3. **Speed/distance changes** — `haversine_km()` is the only distance source for non-OSRM backends. Replacing it with a different metric (e.g., Manhattan) only requires changing this one function.

4. **Time arithmetic** — every backend assumes minutes as the unit. Don't mix seconds/hours.

5. **Folium map customization** — `PALETTE` list at line 845 controls route colors. The map uses CartoDB Positron tiles for a clean look.
