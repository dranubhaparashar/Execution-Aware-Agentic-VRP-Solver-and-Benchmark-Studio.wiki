# Function Reference — `compare_backends.py`

> The solver collection. **5,438 lines · 4 classes · 99 functions · 8 backends.** Each backend implements `run_*_backend(inputs, config, progress_cb) -> bundle`. Shared helpers do scenario diff detection, locked-prefix preparation, OR-Tools setup, and Excel I/O.

---

## Table of Contents

- [Module-Level Classes](#module-level-classes)
  - [BackendConfig](#backendconfig-lines-29-68)
  - [OSRMClient](#osrmclient-lines-71-101)
  - [OSRMAssignmentAgent](#osrmassignmentagent-lines-104-357)
- [Shared Utility Functions](#shared-utility-functions)
- [Locked-Prefix Mechanism](#locked-prefix-mechanism)
- [Hybrid Backend (15 helpers)](#hybrid-backend-15-helpers)
- [Adaptive Backend](#adaptive-backend)
- [PyVRP Backend](#pyvrp-backend)
- [OR-Tools Backend](#or-tools-backend)
- [Greedy Backend](#greedy-backend)
- [OSRM Backend](#osrm-backend)
- [Esri Backend](#esri-backend)
- [OR-Tools EA (winner) Backend](#or-tools-ea-backend-winner)
- [Common Bundle & Artifact I/O](#common-bundle--artifact-io)
- [Top-Level Suite Runner](#top-level-suite-runner)

---

## Module-Level Classes

### `BackendConfig` (lines 29-68)

Python `@dataclass` with all 28 tuning parameters. Passed by reference to every backend. Key fields:

| Field | Default | Used By |
|---|---|---|
| `speed_kmph: float` | 35.0 | All — haversine fallback speed |
| `use_two_opt: bool` | True | Greedy, OSRM |
| `strict_skill_bias: bool` | True | All — clamps skill weight |
| `random_seed: int` | 42 | Sampling reproducibility |
| `max_orders: int` | 350 | `build_impacted_subset` |
| `max_routes: int` | 24 | `build_impacted_subset` |
| `depot_focus: Optional[str]` | None | `build_impacted_subset` |
| `sample_by_priority: bool` | True | `build_impacted_subset` |
| `hybrid_*` (14 fields) | various | Hybrid + Adaptive |
| `osrm_base_url: str` | router.project-osrm.org | OSRM |
| `osrm_auto_reduce: bool` | True | OSRM scope clamping |
| `pyvrp_max_runtime_seconds: int` | 5 | PyVRP |
| `ortools_max_runtime_seconds: int` | 5 | OR-Tools, OR-Tools EA |
| `ortools_allow_drop_orders: bool` | True | OR-Tools, OR-Tools EA |
| `esri_*` (4 fields) | "" | Esri |

---

### `OSRMClient` (lines 71-101)

HTTP wrapper for the OSRM `/route/v1/driving/...` endpoint with in-memory caching.

#### `__init__(self, base_url, profile, timeout)` [72-76]
Stores config. Initializes `self._cache = {}`.

#### `travel(self, lat1, lon1, lat2, lon2) -> Tuple[float, float]` [78-101]
**Returns:** `(distance_km, travel_minutes)`

**Logic:**
1. Builds cache key `(lat1, lon1, lat2, lon2)`
2. If cached, returns immediately
3. Otherwise builds URL `{base_url}/route/v1/{profile}/{lon1},{lat1};{lon2},{lat2}?overview=false`
4. Calls `requests.get(url, timeout=self.timeout)`
5. Parses JSON: `route = response["routes"][0]; distance_km = route["distance"]/1000; minutes = route["duration"]/60`
6. Caches and returns
7. **On HTTP error:** falls back to haversine + speed-based time estimate

**Why caching:** The OSRM public demo rate-limits aggressively. A 150-order solve with 20 routes can trigger 3,000+ travel queries — without the cache, the solve takes hours.

---

### `OSRMAssignmentAgent` (lines 104-357)

Variant of `AssignmentAgent` that uses `OSRMClient.travel()` instead of haversine.

#### `__init__(self, depots_df, osrm_client, speed_kmph, use_two_opt)` [105-107]
Stores OSRM client + depot lookup.

#### `_travel_between(self, lat1, lon1, lat2, lon2) -> Tuple[float, float]` [109-110]
Thin wrapper: `return self.osrm_client.travel(lat1, lon1, lat2, lon2)`

#### `_score_route(self, order, route, weights, route_state) -> float` [112-144]
Same cost formula as base `AssignmentAgent._score_route`, but `distance_km` comes from OSRM. Heavier compute but more realistic.

#### `_path_distance(self, coords) -> float` [146-151]
Sums OSRM distances along a route.

#### `assign_and_sequence(self, ...) -> Tuple[DataFrame, DataFrame, dict]` [153-357]
Same structure as base agent's `assign_and_sequence` (~204 lines). Differences:
- Travel time/distance from OSRM
- `_improve_route_two_opt` operates on OSRM distances
- All time arithmetic uses OSRM `duration` not `distance/speed`

---

## Shared Utility Functions

### `_skill_set(value) -> Set[str]` [360-363]
Same as `base_engine._skill_set` — split CSV string to lowercased set.

### `_is_public_osrm(base_url) -> bool` [366-371]
Returns True if URL contains `router.project-osrm.org` (the rate-limited public demo).

### `_effective_osrm_scope(config) -> Tuple[int, int]` [374-377]
**Returns:** `(max_orders, max_routes)` — clamped to demo limits if using public OSRM and `osrm_auto_reduce=True`.

### `_base_time_for_routes(routes_df) -> pd.Timestamp` [381-386]
Returns the earliest `EarliestStartTime` across routes. Used as anchor for OR-Tools time-dimension offsets.

### `_safe_timestamp(value, default) -> pd.Timestamp` [389-393]
Defensive `pd.to_datetime` with fallback to `default`.

### `_safe_float_compare(value) -> float` [396-404]
Coerces value to float for comparison; returns NaN-safe value.

### `_rows_changed(left, right, cols) -> bool` [407-413]
**Returns:** True if any value differs in `cols` between two `pd.Series` rows. Used for scenario diff detection.

---

## Locked-Prefix Mechanism

The keystone of execution-aware solving. These functions identify which stops are **already in progress** and lock them in place during re-optimization.

### `_changed_order_ids(base_orders, scenario_orders) -> Set[str]` [416-435]
**What it does:** Compares two order DataFrames. Returns the set of OrderIds that:
- Appear in scenario but not base (added)
- Appear in base but not scenario (removed)
- Have different values in `Latitude, Longitude, ServiceTime, TimeWindowStart1, TimeWindowEnd1, Priority, SLAFlag, PreferredDepot, SpecialtyNames` (modified)

### `_changed_route_names(base_routes, scenario_routes) -> Set[str]` [438-457]
Same idea for routes. Compares `EarliestStartTime, MaxOrderCount, OvertimeStartTime, MaxTotalTime, TechnicianRating, SpecialtyNames`.

### `_route_depot_lookup(routes_df) -> Dict[str, Tuple[float, float]]` [460-466]
Cache of route → depot lat/lon for fast lookup.

### `_nearest_route_names(order_rows, scenario_routes, depots_df, top_n=3) -> List[str]` [469-483]
**What it does:** Finds the `top_n` routes geographically nearest to a set of orders (by haversine distance from depot to order centroid). Used in RT_1/RT_6/RT_7 to identify which routes get partially unlocked.

### `_prepare_locked_prefixes(scenario_key, subset_orders, subset_routes, scenario_orders, scenario_routes, baseline_result, depots_df) -> dict` [486-574]

**The orchestrator function for the locked-prefix logic.** ~88 lines.

**Returns dict with:**
- `locked_prefixes: Dict[str, pd.DataFrame]` — per-route, the stops to keep verbatim
- `fully_locked_routes: Set[str]` — routes with no changes at all
- `locked_order_ids: Set[str]` — orders that won't enter the solver
- `changed_order_ids: Set[str]` — for diagnostic reporting
- `impacted_route_names: Set[str]` — routes that need re-optimization

**Logic:**
1. Get baseline stops from `baseline_result["stop_output_all"]` (BASE scenario)
2. Compute `changed_order_ids` and `changed_route_names`
3. Build `impacted_route_names = changed_routes ∪ {routes containing changed orders}`
4. **For each route in baseline:**
   - If route in `impacted_route_names`: empty prefix (full re-solve on this route)
   - If route has zero changes: `fully_locked` — copy verbatim, no solver call
   - Otherwise: take stops up to first impacted sequence, lock those, free the rest
5. **Special handling for RT_1, RT_6, RT_7:** call `_nearest_route_names()` to find top-3 routes nearest to changed orders, unlock their last 2 stops to give the solver more flexibility

**Why this matters:** Without locked prefixes, every scenario triggers a full re-solve of all 150 orders. With them, typically 130 orders stay in their assigned routes (locked), and only 10-20 orders enter the solver. This is the **11% runtime improvement** for OR-Tools EA.

---

## Hybrid Backend (15 helpers)

The Hybrid Execution-Aware Rolling VRP Solver uses regret insertion + rolling local search. All helper functions prefixed `_hybrid_*`.

### `_urgency_value(order) -> float` [580-588]
Computes a scalar urgency: `SLAFlag * 1000 + Priority * 10 + (TimeWindowEnd_seconds inverted)`. Used for sorting orders.

### `_hybrid_filter_candidate_routes(order, routes_df, route_states, strict_skill_bias, max_candidates) -> List[str]` [590-625]
**Returns:** Up to `max_candidates` route names that could potentially serve this order.

**Logic:**
1. Filter routes with remaining capacity (`assigned_orders < MaxOrderCount`)
2. If `strict_skill_bias`: filter to routes with matching skills
3. Sort by haversine distance from route's last stop to order
4. Return top `max_candidates` (default 10)

### `_hybrid_hard_late_cap(order, fallback_minutes) -> float` [628-632]
Returns the maximum tolerable lateness for an order. Reads `MaxViolationTime1` if present, else `fallback_minutes` (default 30).

### `_hybrid_route_fixed_penalty(order, route, weights, resulting_load_ratio, apply_continuity_bias) -> float` [635-667]
The penalty component of the cost function. Sums:
- `rating_penalty = (5.5 - rating) * 10 * weights["rating"]`
- `skill_penalty = mismatch * 90 * weights["skill"]`
- `depot_penalty = mismatch_flag * 4`
- `load_penalty = resulting_load_ratio * 12`
- `continuity_bonus`: -5 if `apply_continuity_bias` and route already has same skill set

### `_hybrid_route_anchor(route_row, locked_df, depots_lookup) -> Tuple[float, float, datetime]` [670-707]
**Returns:** `(anchor_lat, anchor_lon, anchor_time)` — the position and time the route is at after its locked prefix.

If `locked_df` empty: returns `(depot_lat, depot_lon, EarliestStartTime)`. Otherwise: position of last locked stop and its `DepartTime`.

### `_hybrid_simulate_sequence(route_row, locked_df, tail_df, depots_lookup, speed_kmph, hard_late_cap_minutes, shift_buffer_minutes) -> dict` [710-800]

The **simulation engine**. Given a candidate sequence of stops (locked + tail), computes:
- `total_distance_km`
- `total_travel_minutes`
- `total_service_minutes`
- `late_minutes` (per stop, summed)
- `overtime_minutes` (route end vs `OvertimeStartTime`)
- `feasible` (bool — within hard caps)

Used to **score** every candidate insertion before committing.

### `_hybrid_metrics_cost(metrics) -> float` [803-825]
Aggregates simulation metrics into a single scalar cost:
```
cost = travel_weight * distance + distance_weight * travel_min + 1000 * late_min + 500 * overtime_min
```

### `_hybrid_metrics_rank(metrics) -> Tuple[bool, float, float]` [828-834]
**Returns:** Tuple suitable for `min(...)` comparison. Format: `(infeasible_flag, late_min, distance_km)`. Infeasible solutions sort last.

### `_hybrid_is_better_metrics(candidate_metrics, current_metrics) -> bool` [837-865]
Pareto-style comparison. Returns True if candidate dominates current on `(feasible, late_min, distance, overtime)`.

### `_hybrid_best_position(route_row, locked_df, seq_ids, order_lookup, depots_lookup, speed_kmph, hard_late_cap_minutes, shift_buffer_minutes, travel_weight, distance_weight, require_zero_late_overtime) -> Tuple[int, dict]` [868-919]
**The insertion search.** For a given route and a new order:
1. Tries inserting the order at every position in the route (after the locked prefix)
2. Calls `_hybrid_simulate_sequence` for each candidate
3. Returns `(best_index, best_metrics)` according to `_hybrid_is_better_metrics`

### `_hybrid_total_state_cost(route_states) -> float` [922-939]
Sums `_hybrid_metrics_cost` across all routes — the global solution quality.

### `_hybrid_compact_sparse_routes(route_states, ...)` [942-1091]
**~150 lines.** Tries to close sparsely-populated routes by relocating their stops to other routes. Activates on `compact_passes` config. Each pass:
1. Identifies routes with fewer than `compact_route_limit` orders
2. For each stop, tries to move it to another route via `_hybrid_best_position`
3. If moving improves global cost, commits the move
4. After all stops moved, the source route's `total_distance_km` drops to zero — it's effectively closed

### `_hybrid_global_exchange_improve(route_states, ...)` [1095-1328]
**~234 lines.** Cross-route relocation and 2-swap moves. Two phases:
- **Relocate phase**: try moving each order from route A to route B (best position)
- **Swap phase**: try swapping order pairs between routes A and B
- Each move evaluated by simulating both modified routes and checking `_hybrid_is_better_metrics`

### `_hybrid_local_route_search(route_row, locked_df, seq_ids, ...)` [1330-1433]
Per-route improvement: 2-opt + or-opt moves on a single route's tail (open stops only). Stops after `no_improve_rounds` consecutive failed passes.

### `_hybrid_assign_open_orders(open_orders_df, ...)` [1436-1677]
**~241 lines.** The main insertion loop. **Regret-based:**

1. **Initial pass:** For each unassigned order, find best+second-best routes via `_hybrid_best_position`
2. **Regret value** = `cost_2nd_best - cost_best`. High regret = "if we don't assign this now, we'll pay a lot later"
3. **Frontier:** Pick top `frontier_size` (28) orders by regret value
4. **Insert:** Choose order with highest regret, insert at its best position
5. Re-evaluate other orders after insertion (positions may have shifted)
6. Continue until all orders assigned or no feasible position remains

### `_build_hybrid_result(...)` [1680-1803]
Builds the canonical bundle dict (scenario_summary row, route_output_all rows, stop_output_all rows) from the hybrid solver's state.

### `_hybrid_reason_maps(scenario_orders, locked_order_ids, locked_prefixes, assignments_by_route, dynamic_reason)` [1806-1828]
For unassigned orders, returns a dict mapping OrderId → human-readable reason ("locked from baseline", "no feasible route", etc.).

### `_run_hybrid_solver_once(scenario_key, area, ...)` [1832-1937]
Single-scenario invocation. Pipeline:
1. Apply `ScenarioAgent.apply` (mutate orders/routes)
2. Call `_prepare_locked_prefixes`
3. Initialize `route_states` from locked prefixes
4. Call `_hybrid_assign_open_orders` to assign open orders
5. Call `_hybrid_compact_sparse_routes` and `_hybrid_global_exchange_improve` for refinement
6. Call `_build_hybrid_result` to produce output
7. Returns single-scenario result dict

### `run_hybrid_execution_aware_backend(inputs, config, progress_cb) -> dict` [1940-2103]
**Public entry point.** ~163 lines. Loops over all 18 scenarios:
1. Calls `_run_hybrid_solver_once` for each
2. Concatenates results
3. Calls `_build_common_bundle` → returns the canonical 8-DataFrame bundle

---

## Adaptive Backend

Adaptive runs the Hybrid solver **multiple times** with parameter randomization, picks the best result.

### `_adaptive_result_score(result) -> float` [2106-2117]
Single-scenario quality score: `(infeasible_count, total_late, total_overtime, total_distance)`. Lower is better.

### `_copy_result_frames(result) -> dict` [2120-2127]
Deep copy result DataFrames to avoid aliasing.

### `run_adaptive_execution_aware_metaheuristic_backend(inputs, config, progress_cb) -> dict` [2130-2339]
**~209 lines.** For each scenario:
1. Generate K parameter perturbations (different `frontier_size`, `compact_passes`, `random_seed`)
2. Run `_run_hybrid_solver_once` K times
3. Pick best result by `_adaptive_result_score`
4. Continue to next scenario

This is why Adaptive is the slowest backend (~6,472s total) but also produces the best zero-violation distance among metaheuristics.

---

## PyVRP Backend

### `_scalar_float(value, default)` [2343-2352] — defensive cast
### `_scalar_int(value, default)` [2355-2364] — defensive cast
### `_scenario_base_time(orders_df, routes_df) -> pd.Timestamp` [2367-2381] — earliest reference time
### `_minute_offset(value, base_ts, default)` [2384-2388] — datetime → minutes since base
### `_priority_prize(order_row, override_weights) -> float` [2391-2398] — disjunction prize for "drop this order"

### `run_pyvrp_backend(inputs, config, progress_cb) -> dict` [2401-2813]

**~412 lines.** PyVRP is a powerful HGS metaheuristic but **does not natively respect time windows** for VRPTW the way OR-Tools does. Pipeline per scenario:

1. Apply scenario mutation
2. Build PyVRP `ProblemData`:
   - `Client`: each order with coords, demand=1, service_duration, tw_early/tw_late
   - `Vehicle`: each route with depot, capacity, allowed start/end window
   - `Depot`: route start locations
3. Build distance matrix (haversine × 1000 → integer)
4. Configure `pyvrp.Model` with `MaxRuntime(pyvrp_max_runtime_seconds)` stop criterion
5. Solve via `model.solve()`
6. Translate PyVRP `Result.best` back to canonical bundle format
7. **Compute lateness post-hoc** — PyVRP doesn't enforce TW strictly so we re-check every stop
8. Returns single-scenario result

After all 18 scenarios: `_build_common_bundle`.

---

## OR-Tools Backend

### `_ortools_allowed_vehicle_ids(routes_df, order_row, strict_skill_bias) -> List[int]` [2816-2840]
Returns the indices of routes (vehicles in OR-Tools terminology) that can serve a given order. Honors skill matching when `strict_skill_bias=True`.

### `run_ortools_backend(inputs, config, progress_cb) -> dict` [2843-3343]

**~500 lines.** Full CVRPTW formulation in OR-Tools per scenario:

1. Apply scenario mutation
2. Build distance matrix `dist_km_matrix[i][j]` (haversine)
3. Build travel time matrix `travel_min_matrix[i][j] = dist_km / speed_kmph * 60`
4. Set up `RoutingIndexManager(num_nodes, num_vehicles, depot_indices)`
5. Create `RoutingModel(manager)`
6. Register transit callbacks (distance, time)
7. Add `SetArcCostEvaluatorOfAllVehicles` for distance
8. Add **time dimension** with per-vehicle slack and shift end constraints
9. Add **capacity dimension** based on `MaxOrderCount`
10. Add **time window constraints** per node (`time_dimension.CumulVar(index).SetRange(tw_start, tw_end)`)
11. Add **disjunctions** if `ortools_allow_drop_orders=True` (with priority-based prize)
12. Configure search:
    - `first_solution_strategy = PATH_CHEAPEST_ARC`
    - `local_search_metaheuristic = GUIDED_LOCAL_SEARCH`
    - `time_limit = ortools_max_runtime_seconds`
13. Call `routing.SolveWithParameters(search_params)`
14. Translate solution back to bundle format

---

## Greedy Backend

### `run_current_backend(inputs, config, progress_cb) -> dict` [3386-3405]
**Thin wrapper.** Calls `base_engine.run_all_scenarios()` with the config's parameters and renames the backend to "Impacted-Subset Greedy + 2-opt".

---

## OSRM Backend

### `run_osrm_backend(inputs, config, progress_cb) -> dict` [3408-3459]
Same shape as Greedy but instantiates `OSRMClient` + `OSRMAssignmentAgent` instead of base agent. Auto-clamps scope when using public OSRM demo.

---

## Esri Backend

### `_ensure_columns(df, defaults)` [3462-3467]
Adds missing columns with default values. Used for Esri output normalization.

### `_prepare_orders_routes_for_esri(orders_df, routes_df, depots_df) -> Tuple[FeatureSet, FeatureSet, FeatureSet]` [3470-3510]
Converts pandas DataFrames into ArcGIS `FeatureSet` objects (the format Esri expects).

### `_featureset_to_df(fs) -> pd.DataFrame` [3513-3545]
Converts ArcGIS `FeatureSet` back to pandas. Handles attribute → column mapping.

### `_extract_esri_output(result, key)` [3548-3563]
Pulls a named output table (e.g., "out_routes", "out_stops") from the Esri solver result.

### `_normalize_esri_stop_route_names(stops_df, routes_df)` [3566-3586]
Esri appends suffixes to route names (e.g., `Route_1_v2`); this strips them back to the canonical form.

### `_series_from(df, value, default)` [3589-3598] — column or scalar fallback
### `_num_series(df, value, default)` [3601-3602] — numeric coercion
### `_dt_series(df, value)` [3605-3636] — datetime coercion

### `run_esri_backend(inputs, config, progress_cb) -> dict` [3639-3834]
**~196 lines.** Calls `arcgis.network.analysis.solve_vehicle_routing_problem(...)`:
1. Authenticates to portal via `GIS(url, username, password)`
2. Prepares input feature sets via `_prepare_orders_routes_for_esri`
3. Submits the solve job
4. Polls until complete
5. Extracts output tables
6. Translates to canonical bundle format

---

## Common Bundle & Artifact I/O

### `_build_common_bundle(backend_name, inputs, subset_orders, subset_routes, scenario_results, timings, actions_rows, config) -> dict` [3346-3383]

**The result aggregator.** Concatenates per-scenario results into the canonical 8-DataFrame bundle. **Every backend ends with this call.**

Returns:
```python
{
  "backend": str,
  "scenario_summary": pd.DataFrame,       # 18 rows
  "scenario_actions": pd.DataFrame,
  "route_output_all": pd.DataFrame,        # ~360 rows (20 routes × 18)
  "stop_output_all": pd.DataFrame,         # ~2700 rows (150 × 18)
  "order_output_all": pd.DataFrame,
  "scenario_timings": pd.DataFrame,        # 18 rows with RuntimeSeconds
  "requirement_checklist": pd.DataFrame,
  "run_meta": dict,
}
```

### `_default_scenario_meta()` [3839-3843] — fallback scenario list
### `_normalize_uploaded_scenario_key(value)` [3846-3860] — upload format normalization
### `_ffill_scenario_columns(df)` [3863-3868] — forward-fill for sparse Excel uploads
### `_sanitize_name(value: str) -> str` [3876-3878]

```python
text = re.sub(r"[^A-Za-z0-9._-]+", "_", str(value).strip())
return text.strip("._") or "item"
```

Used for filesystem-safe folder names. **This is the function that determines artifact folder names.** "OR-Tools Execution-Aware" → `OR-Tools_Execution-Aware`.

### `_backend_artifact_dir(root_dir, backend_name) -> Path` [3881-3882]
Returns `root_dir / _sanitize_name(backend_name)`.

### `build_backend_workbook(bundle) -> bytes` [3885-3897]
Writes a single backend's bundle to an in-memory xlsx (8 sheets).

### `load_saved_backend_artifacts(root_dir, backend_name) -> dict` [3900-3934]
**Public.** Reads `vrp_scenario_results_full.xlsx` from the backend's folder, validates required sheets, returns the bundle dict. Raises `FileNotFoundError` or `RuntimeError` if invalid.

### `_save_png_route_map(stops_df, depots_df, scenario_name, png_path, route_name=None)` [3937-4001]
Renders a static PNG route map via matplotlib (alternative to interactive Folium). Used during artifact save.

### `save_backend_artifacts(root_dir, backend_name, bundle, inputs)` [4004-4068]
**Public.** Saves a backend's bundle to disk:
1. Creates `{root_dir}/{sanitized_name}/`
2. Writes `vrp_scenario_results_full.xlsx`
3. Writes `run_meta.json`
4. Renders Folium maps to `maps_html/`
5. Renders PNG previews to `maps_png/`

### `_read_excel_sheet_if_present(xls, sheet_name)` [4071-4074] — defensive read

### `load_uploaded_esri_workbook(workbook, inputs, config, backend_name) -> dict` [4077-4343]
**~266 lines.** Reads a user-uploaded Esri-format Excel and converts to canonical bundle format. Handles column renames, scenario key normalization, missing columns. Used for the "Upload already-inferenced Esri workbook" flow.

---

## OR-Tools EA Backend (winner)

The split-solve implementation. The most innovative backend.

### `_ortools_ea_solve_scenario(scenario_key, scenario_label, area, scenario_orders, scenario_routes, depots_df, config, override_weights, locked_prefixes, baseline_stops_df) -> dict` [4346-4706]

**~360 lines. The heart of OR-Tools EA.** Per scenario:

1. **Build `route_anchor` dict**: for each route, compute `(lat, lon, depart_time)` after the locked prefix using `_hybrid_route_anchor`
2. **Determine open vs locked orders**: `locked_order_ids = ∪ {prefix.OrderId}`, `open_orders_df = orders[~OrderId.isin(locked_order_ids)]`
3. **Build OR-Tools model with only the open orders**:
   - Nodes = anchor nodes + open order nodes
   - Distance matrix computed only between these nodes
   - Capacity dimension uses `MaxOrderCount - n_locked`
4. **Solve** with `PATH_CHEAPEST_ARC + GUIDED_LOCAL_SEARCH`, full `ortools_max_runtime_seconds` budget
5. **If solution found**: call `_ortools_ea_build_merged_output`
6. **If no solution**: call `_ortools_ea_build_output_from_locks` (locked-only)
7. **Greedy fallback**: any orders the OR-Tools model couldn't fit are inserted greedily into the route with most capacity remaining

### `_ortools_ea_build_merged_output(...)` [4709-5064]
**~355 lines.** Merges:
- Locked stops from `baseline_stops_df` (verbatim)
- Open stops from OR-Tools solution
- Recomputes timing from each route's anchor
- Validates lateness/overtime

Returns the per-scenario result dict.

### `_ortools_ea_build_output_from_locks(...)` [5067-5183]
**~117 lines.** Edge case: when **all** orders are locked (e.g., in a "no-change" scenario) and OR-Tools doesn't need to be invoked at all. Just copies the baseline result with the new scenario label.

### `_ortools_ea_empty_result(scenario_key, scenario_label, area, scenario_orders) -> dict` [5186-5207]
Edge case: empty input. Returns valid bundle with zero rows.

### `run_ortools_execution_aware_backend(inputs, config, progress_cb) -> dict` [5210-5393]

**~183 lines. Public entry.** Pipeline:
1. Build impacted subset
2. Run baseline solve once (using `base_engine.run_all_scenarios` with just BASE)
3. For each of 18 scenarios:
   - Apply mutation
   - Call `_prepare_locked_prefixes`
   - Call `_ortools_ea_solve_scenario`
   - Time the call
4. `_build_common_bundle` and return

---

## Top-Level Suite Runner

### `run_backend_suite(inputs, config, backends, progress_cb) -> Dict[str, dict]` [5396-5425]

**Public — called from `app.py`.** Dispatches to the appropriate backend function for each name in `backends`:

```python
DISPATCH = {
  "Impacted-Subset Greedy + 2-opt": run_current_backend,
  "Hybrid Execution-Aware Rolling VRP Solver": run_hybrid_execution_aware_backend,
  "Adaptive Execution-Aware Metaheuristic Solver": run_adaptive_execution_aware_metaheuristic_backend,
  "OSRM": run_osrm_backend,
  "PyVRP": run_pyvrp_backend,
  "OR-Tools": run_ortools_backend,
  "OR-Tools Execution-Aware": run_ortools_execution_aware_backend,
  "Esri": run_esri_backend,
}
```

Returns `{backend_name: bundle, ...}`.

### `build_compare_excel(results) -> bytes` [5428-5438]

Multi-sheet Excel writer. For each backend in `results`, writes 4 sheets prefixed with backend name:
- `{backend}_summary`
- `{backend}_routes`
- `{backend}_stops`
- `{backend}_timings`

Returns xlsx bytes for download.

---

## Key Things to Know When Modifying This File

1. **Adding a new backend** requires:
   - A new `run_my_backend(inputs, config, progress_cb)` function
   - Returning a bundle via `_build_common_bundle`
   - Adding to `DISPATCH` in `run_backend_suite`
   - Adding to the multiselect in `app.py`

2. **Tweaking OR-Tools EA** — edit `_ortools_ea_solve_scenario`. Common changes:
   - Increase `time_limit` for higher quality
   - Adjust disjunction prizes (line ~4600)
   - Change `first_solution_strategy` or `local_search_metaheuristic`

3. **Locked-prefix tuning** is in `_prepare_locked_prefixes`. Specifically:
   - Lines 540-560: which scenarios trigger nearest-route unlocking
   - The `top_n=3` parameter in `_nearest_route_names`

4. **Hybrid cost weights** are scattered across `_hybrid_metrics_cost`, `_hybrid_route_fixed_penalty`, and `_hybrid_simulate_sequence`. Changing these has compound effects.

5. **OSRM caching** is in-memory only — doesn't persist across runs. For production, replace with disk-backed cache (e.g., `diskcache` library).

6. **PyVRP is fundamentally different** — it doesn't enforce TW strictly. Lateness is computed post-hoc. Don't expect zero-violation results from it.
