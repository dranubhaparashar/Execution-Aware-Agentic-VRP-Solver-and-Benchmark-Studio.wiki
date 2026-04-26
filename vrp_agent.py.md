# Function Reference — `vrp_agent.py`

> The Agentic AI layer. **960 lines · 1 class (`VRPOrchestrator`) · 19 methods · 8 callable tools.** Wraps Google Gemini 2.0 Flash with function-calling. The agent autonomously chains tool calls to answer questions, detect violations, and trigger re-optimization.

---

## Module-Level Constants

### `GEMINI_MODEL = "gemini-2.0-flash"` (line 49)
The free-tier Gemini model. 1,500 requests/day, 15 RPM, no credit card.

### `TOOLS: List[Dict[str, Any]]` (lines ~52-225)
JSON Schema definitions of the 8 tools the agent can call. Each entry has `name`, `description`, and `input_schema`. Format is **Anthropic Tools format** (compatible — converted to Gemini `FunctionDeclaration` at runtime via `_build_gemini_tools`).

### `SCENARIO_META: Dict[str, dict]` (lines ~228-247)
Lookup of all 18 scenarios with `label`, `area`, `mutation`. Used by `_tool_explain_scenario` and `_tool_get_scenario_list`.

### `CONFIG_SUGGESTIONS: Dict[str, dict]` (lines ~250-300)
Static recommendation rules used by `_tool_suggest_config`. Maps `goal` → `{backend: overrides_dict}` plus `reasoning`. Five goals supported:
- `reduce_distance`
- `eliminate_violations`
- `faster_runtime`
- `more_assignments`
- `reduce_routes`

---

## Class `VRPOrchestrator` (lines 301-960)

The single class in this file. Stateful (holds a Gemini chat session for multi-turn conversations).

### `__init__(self, inputs, config, existing_results=None, progress_cb=None)` [324-358]

**Initialization sequence:**

1. Stores references: `self.inputs = inputs`, `self.config = config`, `self.results = existing_results or {}`
2. Initializes empty tool calls log: `self._tool_calls_log = []`
3. Sets `self._chat_session = None` (created lazily on first `chat()` call)
4. Imports `google.generativeai as genai` (raises `RuntimeError` if package missing)
5. Reads `os.environ["GOOGLE_API_KEY"]` (raises if not set)
6. Calls `genai.configure(api_key=...)`
7. Stores `self._genai = genai` for later use
8. Creates the model:
   ```python
   self._model = genai.GenerativeModel(
       model_name=GEMINI_MODEL,
       tools=self._build_gemini_tools(),
       system_instruction=self._build_system_prompt(),
   )
   ```

**Why lazy chat session:** The first `chat()` call creates `start_chat()` which costs nothing until the first `send_message`. This lets you instantiate the agent without consuming quota.

---

### `chat(self, user_message: str) -> str` [360-370]

**The primary public method.** Sends a message to Gemini, runs the agentic loop, returns the final text response.

**Logic:**
1. If no chat session yet, create one: `self._chat_session = self._model.start_chat(enable_automatic_function_calling=False)`
2. Calls `self._run_agent_loop(user_message)`
3. Returns the result

**Why `automatic_function_calling=False`:** We want manual control of the loop so we can log tool calls, stream progress to UI, and prevent runaway loops with `max_iterations=10`.

---

### `handle_event(self, scenario_key: str, reason: str) -> str` [372-383]

**Reactive entry point.** Used by the 4 reactive event buttons in the AI Agent tab.

**Logic:** Builds a structured prompt:
```
A real-time event has occurred: {reason}.
This maps to scenario {scenario_key} ({label from SCENARIO_META}).
Analyze the current situation, determine the best response,
and take action autonomously. Then summarize what you did and what changed.
```

Then calls `self.chat(prompt)`. The system prompt instructs the agent to chain tool calls without asking for confirmation.

---

### `autonomous_improve(self, backend_name: str = "OR-Tools EA") -> str` [385-401]

**Fully autonomous improvement loop.** Used by the "🔄 Auto re-optimize" quick-action button.

Builds a prompt asking the agent to:
1. Analyze existing results
2. Detect violations
3. Trigger re-optimization if needed
4. Return before/after comparison

Calls `self.chat(prompt)`. The agent decides which tools to call.

---

### `reset_conversation(self)` [403-406]

Clears `self._chat_session = None` and `self._tool_calls_log = []`. The next `chat()` call starts a fresh conversation. Used by the "Reset agent conversation" button in the UI.

---

### `get_tool_calls_log(self) -> List[Dict[str, Any]]` [408-410]

Returns the full log of tool calls made during the current session. Each entry: `{tool, input, result_preview}`. Used by the "Tool calls log" expander in the UI.

---

### `_run_agent_loop(self, user_message: str) -> str` [414-485]

**The agentic loop. ~71 lines. The most important method.**

**Pipeline:**

1. Initialize: `iteration = 0`, `current_message = user_message`, `max_iterations = 10`
2. **Loop:**
   - `iteration += 1`
   - Call `self._chat_session.send_message(current_message)` — Gemini processes and returns either text or function calls
   - **Collect function calls** from response:
     ```python
     fn_calls = []
     for candidate in response.candidates:
         for part in candidate.content.parts:
             if hasattr(part, "function_call") and part.function_call.name:
                 fn_calls.append(part.function_call)
     ```
   - **If no function calls** (Gemini returned pure text): collect text from all parts, return it. **Loop exits.**
   - **If function calls present:** for each call:
     - Extract `tool_name = fn_call.name` and `tool_input = dict(fn_call.args)`
     - If `progress_cb`: notify UI ("Agent calling: detect_violations(...)")
     - Call `self._dispatch_tool(tool_name, tool_input)` → get result dict
     - Append to `self._tool_calls_log`
     - Build a `genai.protos.Part(function_response=FunctionResponse(name=tool_name, response={"result": json.dumps(result)}))`
   - Build `current_message` as a `Content(role="user", parts=fn_responses)` containing all results
   - Continue loop
3. **If max_iterations exceeded:** return error message.

**Why iterations matter:** A complex query like "Run OR-Tools EA and Adaptive, then compare them" requires 3+ tool calls. The agent might call `run_backend` twice and `compare_backends` once — that's 3 iterations of the loop.

---

### `_build_system_prompt(self) -> str` [487-520]

Returns the system prompt that primes Gemini's behavior. Includes:

1. Persona: "expert agentic AI assistant embedded in the VRP Backend Benchmark Studio"
2. Current dataset stats: order count, route count, depot count, list of backends already run
3. **Capabilities** (5 enumerated)
4. **Decision rules:**
   - "Always call analyze_results or detect_violations BEFORE suggesting"
   - "For violation complaints: call detect_violations, then trigger_reoptimization"
   - "Chain tool calls — don't ask permission between tool calls"
   - "Always end with a clear plain-English summary"
5. Tone: "Concise, data-driven, actionable. No filler. Lead with numbers."

**Why this matters:** Gemini will follow the system prompt strictly. Tweaking these rules changes agent behavior dramatically. For example, removing "don't ask permission" makes the agent become conversational and stop being autonomous.

---

### `_build_gemini_tools(self) -> list` [522-582]

**Converts the Anthropic-format `TOOLS` list into Gemini `FunctionDeclaration` objects.** The two formats are similar but not identical — Gemini wants `genai.protos.Schema` not raw JSON Schema dicts.

#### Inner function `_json_type_to_gemini(prop: dict) -> Schema` [529-562]

Recursive converter. Maps:
- `"string"` → `genai.protos.Type.STRING`
- `"integer"` → `genai.protos.Type.INTEGER`
- `"number"` → `genai.protos.Type.NUMBER`
- `"boolean"` → `genai.protos.Type.BOOLEAN`
- `"object"` → `genai.protos.Type.OBJECT` (recursively converts `properties`)
- `"array"` → `genai.protos.Type.ARRAY`

Carries through `description`, `enum`, `required`.

#### Main loop [564-580]

For each `tool` dict in `TOOLS`:
1. Extract `name`, `description`, `input_schema`
2. Build `parameters` Schema from `input_schema.properties`
3. Create `FunctionDeclaration(name, description, parameters)`
4. Add to list

Returns a list with **one** `genai.protos.Tool(function_declarations=[...])` containing all 8 declarations.

**Why this design:** Keeping tool definitions in Anthropic format (a dict) makes them human-readable and lets us swap to Anthropic later if needed. The conversion happens once at init.

---

### `_dispatch_tool(self, tool_name: str, tool_input: Dict[str, Any]) -> Any` [584-603]

The tool router. Maps tool name → handler method via a dict:

```python
dispatch = {
    "get_scenario_list":      self._tool_get_scenario_list,
    "explain_scenario":       self._tool_explain_scenario,
    "analyze_results":        self._tool_analyze_results,
    "detect_violations":      self._tool_detect_violations,
    "compare_backends":       self._tool_compare_backends,
    "suggest_config":         self._tool_suggest_config,
    "run_backend":            self._tool_run_backend,
    "trigger_reoptimization": self._tool_trigger_reoptimization,
}
```

Calls `fn(**tool_input)` with `try/except`. On error, returns `{"error": str(exc), "tool": ..., "input": ...}` so the agent can recover. Returning the error to Gemini lets it adjust its strategy on the next iteration.

---

## The 8 Tool Implementations

### `_tool_get_scenario_list(self) -> dict` [605-612]

**Input params:** None
**Returns:** `{scenarios: [{id, label, area}, ...], total: 18}`

Just iterates `SCENARIO_META`. Used when the agent needs to know what scenarios exist.

---

### `_tool_explain_scenario(self, scenario_key: str) -> dict` [614-628]

**Input params:** `scenario_key`
**Returns:** `{scenario_key, label, area, mutation, operational_meaning}`

Looks up in `SCENARIO_META`, returns enhanced dict. `operational_meaning` is a sentence-form description for the LLM to relay to the user.

---

### `_tool_analyze_results(self, backend_name: str, scenario_key: str = "all") -> dict` [630-678]

**Input params:** `backend_name` (or "all"), optional `scenario_key`
**Returns:** Summary metrics dict

**Logic:**
1. If no `self.results`: return `{"status": "no_results"}`
2. `targets = list(self.results.keys()) if backend_name == "all" else [backend_name]`
3. For each backend:
   - Read `bundle["scenario_summary"]`
   - Filter to scenario if specified
   - Compute mean/sum metrics:
     - `avg_assigned`, `avg_unassigned`, `avg_distance_km`
     - `total_late_min`, `total_overtime_min`
     - `avg_routes_used`
     - `zero_violations` (bool: total_late_min == 0 AND total_overtime_min == 0)
4. Adds `total_runtime_s` from `bundle["scenario_timings"]` if present
5. Returns `{results: [...], backends_analyzed: N}`

**Why this is the agent's most-called tool:** Almost every user question starts with "show me what's there".

---

### `_tool_detect_violations(self, backend_name: str, scenario_key: str = "BASE", violation_type: str = "both") -> dict` [680-744]

**Input params:** `backend_name`, optional `scenario_key`, `violation_type` ∈ {"late", "overtime", "both"}
**Returns:** Detailed violation report

**Logic:**
1. Read `bundle["route_output_all"]` and `bundle["stop_output_all"]`
2. Filter to scenario
3. **Per-route violations:**
   - `late_routes`: routes with `LateMinutes > 0` (top 10 by amount)
   - `overtime_routes`: routes with `OvertimeMinutes > 0`
4. **Per-stop late detection:**
   - From `stop_output_all`, find stops with `LateMinutes > 0` (top 20 by amount)
5. Sums: `total_late_min`, `total_overtime_min`
6. Returns:
   ```
   {
     backend, scenario, total_late_min, total_overtime_min,
     routes_with_late: int, routes_with_overtime: int,
     late_routes: [{route, late_min, assigned_orders}, ...],
     overtime_routes: [{route, overtime_min}, ...],
     late_stops_sample: [{order_id, route, late_min, sequence}, ...],
     has_violations: bool,
   }
   ```

**Why this is the violation-fixing keystone:** When user says "fix problems", agent calls this first to know exactly what to fix.

---

### `_tool_compare_backends(self, scenario_key: str = "BASE", priority: str = "balanced") -> dict` [746-809]

**Input params:** `scenario_key`, `priority` ∈ {"distance", "no_violations", "speed", "balanced"}
**Returns:** Ranked backend list with winner

**Logic:**
1. For each backend in `self.results`:
   - Extract scenario row
   - Read corresponding runtime from `scenario_timings`
   - Build row: `{backend, assigned, unassigned, distance_km, late_min, overtime_min, routes, runtime_s, zero_violations}`
2. **Sort according to `priority`:**
   - `"distance"`: sort by `(has_violations, distance_km)` — violations push to bottom
   - `"no_violations"`: sort by `(not zero_violations, distance_km)` — clean solutions first
   - `"speed"`: sort by `(not zero_violations, runtime_s)`
   - `"balanced"` (default): sort by `(not zero_violations, unassigned, distance_km, runtime_s)`
3. Returns `{scenario, priority, ranking: [...], winner: top_backend, winner_reason: explanation}`

---

### `_tool_suggest_config(self, goal: str, current_backend: str = "OR-Tools EA") -> dict` [811-831]

**Input params:** `goal` ∈ {"reduce_distance", "eliminate_violations", "faster_runtime", "more_assignments", "reduce_routes"}, `current_backend`
**Returns:** Config recommendations

**Logic:**
1. Read `CONFIG_SUGGESTIONS[goal]` (a dict)
2. Get backend-specific overrides: `suggestions.get(current_backend, suggestions.get("default", {}))`
3. Get general overrides: `suggestions.get("default", {})`
4. Merge: `merged = {**general, **backend_specific}` (backend-specific wins)
5. Returns `{goal, backend, suggested_overrides, reasoning, how_to_apply}`

**Example output for `goal="eliminate_violations"`, `current_backend="OR-Tools EA"`:**
```python
{
  "suggested_overrides": {"ortools_allow_drop_orders": False, "ortools_max_runtime_seconds": 60},
  "reasoning": "Disable drop_orders to force assignment. OR-Tools EA already guarantees zero violations.",
  ...
}
```

---

### `_tool_run_backend(self, backend_name: str, config_overrides: Optional[Dict[str, Any]] = None) -> dict` [833-876]

**Input params:** `backend_name`, optional `config_overrides`
**Returns:** Summary metrics from a fresh live solve

**The most expensive tool.** Calls `compare_backends.run_backend_suite` directly:

1. Imports `BackendConfig` and `run_backend_suite` from `compare_backends`
2. Builds new config: `cfg_dict = vars(self.config)`, then overlays `config_overrides`
3. Coerces types via `type(getattr(self.config, k))(v)` to preserve dtypes
4. Creates `new_config = BackendConfig(**cfg_dict)`
5. **Runs the solve:** `bundle_map = run_backend_suite(inputs=self.inputs, config=new_config, backends=[backend_name])`
6. Stores result in `self.results[backend_name]` for future calls
7. Returns summary metrics from the bundle

**Why this is the agent's most powerful capability:** It actually runs solvers in real time. A single call can take 5-15 minutes for slow backends like Adaptive.

---

### `_tool_trigger_reoptimization(self, backend_name: str, reason: str, scenario_key: str = "BASE") -> dict` [878-960]

**Input params:** `backend_name`, `reason` (free-form string), optional `scenario_key`
**Returns:** Before/after comparison dict

**~82 lines.** The autonomous improvement workflow. **Pipeline:**

1. **Capture before-state:** read current results for this backend+scenario, extract `{distance_km, late_min, overtime_min, assigned}`
2. **Determine config improvements based on reason** (heuristic NLP):
   - If reason contains "late", "sla", "time window", "violation":
     - Bump `ortools_max_runtime_seconds` by +30s
     - Set `ortools_allow_drop_orders = False`
   - If reason contains "sick", "unavailable", "short", "capacity":
     - Reduce `max_routes` by 2
   - If reason contains "urgent", "priority", "new order":
     - Set `sample_by_priority = True`
   - If reason contains "distance", "travel", "km":
     - Bump `ortools_max_runtime_seconds` by +45s
   - Default fallback: bump runtime by +20s
3. **Re-run:** call `self._tool_run_backend(backend_name, config_overrides)`
4. **Capture after-state** from the new run
5. **Compute deltas:**
   - `distance_km_delta`, `late_min_delta`, `overtime_delta`, `assignment_delta`
6. **Return:**
   ```python
   {
     trigger_reason, backend, config_changes,
     before, after, delta,
     improved: (late_delta <= 0 AND distance_delta <= 0),
     elapsed_s,
   }
   ```

**Why the heuristic NLP is good enough:** Gemini already understands the user intent — by the time it calls this tool, the `reason` parameter is well-formed. The keyword matching just chooses sensible config defaults; Gemini reads the result and tells the user whether the improvement worked.

---

## Key Things to Know When Modifying This File

1. **Adding a new tool:**
   - Add a JSON Schema definition to `TOOLS` list (~225 lines from top)
   - Add a `_tool_my_new_tool(self, ...)` method
   - Add to `_dispatch_tool`'s dict
   - That's it — `_build_gemini_tools` automatically picks up the new entry

2. **Switching to Claude:** Replace `__init__` to use `anthropic` package instead. Keep `TOOLS` list as-is (it's already in Anthropic format). Replace `_run_agent_loop` to use Anthropic's `messages.create()` + `tool_use`/`tool_result` flow.

3. **Switching to OpenAI:** Same idea but rename `tool_use_id` → `tool_call_id`, `tool_result` → `tool` role messages.

4. **Tuning the system prompt:** `_build_system_prompt` is the single most important lever. Common adjustments:
   - Make the agent more conservative: add "Always confirm with the user before running any solve"
   - Make it shorter: reduce the response style instructions
   - Add domain-specific terms: "Note that 'route' refers to a technician's route, not a navigation path"

5. **Cost control:** Set `max_iterations` lower (e.g., 5) to cap runaway tool chains. Each iteration is a Gemini API call.

6. **The agent has full read access to `self.results`.** This lets tools share state. But it also means a tool that **modifies** `self.results` (like `_tool_run_backend`) affects subsequent tool calls in the same conversation.

7. **`progress_cb` is optional but recommended.** Without it, the user sees no UI feedback during long tool calls — and `_tool_run_backend` can take 10+ minutes.

8. **Tool calls log persistence:** It only lives in `self._tool_calls_log` (in-memory). To persist, write to a file at the end of each `chat()` call. Useful for debugging and audit trails.
