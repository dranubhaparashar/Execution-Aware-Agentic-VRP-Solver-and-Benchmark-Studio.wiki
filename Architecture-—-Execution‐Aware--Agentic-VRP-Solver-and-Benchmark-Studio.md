
> Full system architecture with Mermaid diagrams covering every layer: data ingestion, agent system, solver backends, agentic AI orchestration, scenario engine, output pipeline, and deployment.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Top-Level Data Flow](#2-top-level-data-flow)
3. [File Structure and Responsibilities](#3-file-structure-and-responsibilities)
4. [Input Data Model](#4-input-data-model)
5. [Agent Layer — base_engine.py](#5-agent-layer--base_enginepy)
6. [Scenario Engine — 18 Scenarios](#6-scenario-engine--18-scenarios)
7. [Solver Backend Architecture](#7-solver-backend-architecture)
8. [OR-Tools Execution-Aware — Split-Solve Deep Dive](#8-or-tools-execution-aware--split-solve-deep-dive)
9. [Locked-Prefix Mechanism](#9-locked-prefix-mechanism)
10. [Agentic AI Layer — vrp_agent.py](#10-agentic-ai-layer--vrp_agentpy)
11. [Gemini Agent Loop](#11-gemini-agent-loop)
12. [8 Agent Tools](#12-8-agent-tools)
13. [4 Agentic Behaviors](#13-4-agentic-behaviors)
14. [Output Bundle Structure](#14-output-bundle-structure)
15. [Streamlit UI — Tab Architecture](#15-streamlit-ui--tab-architecture)
16. [Policy Weight System](#16-policy-weight-system)
17. [BackendConfig Parameters](#17-backendconfig-parameters)
18. [Benchmark Results](#18-benchmark-results)
19. [Deployment and Setup](#19-deployment-and-setup)

---

## 1. System Overview

The studio is a three-layer system:

- **UI layer** — Streamlit app with 6 tabs including an AI Agent chat interface
- **Orchestration layer** — `VRPOrchestrator` using Google Gemini 2.0 Flash with function-calling for agentic behavior
- **Solver layer** — 8 VRP solver backends covering greedy, metaheuristic, constraint programming, and cloud-API approaches

```mermaid
graph TB
    U([User]) -->|plain English / click| ST[Streamlit app.py<br/>6 tabs · progress callbacks · artifact I/O]
    EV([Real-time events<br/>sick · urgent · cancel · shift]) -->|reactive trigger| ST

    ST -->|BackendConfig + inputs| ORC[VRPOrchestrator<br/>vrp_agent.py<br/>Gemini 2.0 Flash · FREE]
    ST -->|run_backend_suite| CBS[compare_backends.py<br/>8 solver backends · 5,438 lines]

    ORC -->|function-calling tool calls| CBS
    ORC -->|reads existing bundles| STORE[(agent.results<br/>in-memory store)]
    CBS -->|_build_common_bundle| STORE

    CBS -->|calls agents| BE[base_engine.py<br/>IntakeAgent · PolicyAgent<br/>AssignmentAgent · ScenarioAgent<br/>ExplainAgent]

    STORE -->|display| ST
    CBS -->|build_compare_excel| XL[/Excel .xlsx\]
    CBS -->|save_backend_artifacts| ART[/notebook_artifacts/\]

    style ORC fill:#E1F5EE,stroke:#0F6E56,color:#085041
    style CBS fill:#E6F1FB,stroke:#185FA5,color:#0C447C
    style BE  fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    style ST  fill:#EAF3DE,stroke:#3B6D11,color:#27500A
```

---

## 2. Top-Level Data Flow

Every backend run follows the same pipeline regardless of which solver is chosen.

```mermaid
flowchart LR
    A[/"5 CSV files\n orders · routes\n depots · accounts\n goal_profiles"/]
    --> B[load_inputs_from_uploads\nparse · coerce types\njoin accounts→orders]
    --> C[build_impacted_subset\ndepot filter\npriority sample · cap]
    --> D[ScenarioAgent.apply\nmutate orders/routes\nper scenario_key]
    --> E{Backend\nSolver}

    E --> F1[OR-Tools EA]
    E --> F2[OR-Tools]
    E --> F3[Hybrid]
    E --> F4[Adaptive]
    E --> F5[Greedy]
    E --> F6[PyVRP]
    E --> F7[OSRM]
    E --> F8[Esri]

    F1 & F2 & F3 & F4 & F5 & F6 & F7 & F8
    --> G[_build_common_bundle\nconcat scenario results]
    --> H[/"Output Bundle\n8 DataFrames"/]
    --> I[Streamlit UI\n+ Excel export\n+ route maps]
```

---

## 3. File Structure and Responsibilities

```mermaid
graph LR
    subgraph "app.py  ~809 lines"
        AP1[Sidebar config → BackendConfig]
        AP2[run_backend_suite call]
        AP3[6 tabs: Overview · KPI · Map\nScenario Tables · Export · AI Agent]
        AP4[Progress callbacks]
        AP5[Artifact save/load]
    end

    subgraph "base_engine.py  ~933 lines"
        BE1[load_inputs_from_uploads]
        BE2[build_impacted_subset]
        BE3[haversine_km]
        BE4[goal_weights · PolicyAgent]
        BE5[IntakeAgent · AssignmentAgent]
        BE6[ScenarioAgent · ExplainAgent]
        BE7[render_route_map · Folium]
        BE8[DEFAULT_SCENARIOS · 18 items]
    end

    subgraph "compare_backends.py  ~5438 lines"
        CB1[BackendConfig dataclass]
        CB2[8 run_* backend functions]
        CB3[_prepare_locked_prefixes]
        CB4[_build_common_bundle]
        CB5[_ortools_ea_solve_scenario]
        CB6[_hybrid_* 15 helpers]
        CB7[OSRMClient · cache]
        CB8[build_compare_excel]
        CB9[save/load_backend_artifacts]
    end

    subgraph "vrp_agent.py  ~960 lines"
        VA1[VRPOrchestrator class]
        VA2[Gemini 2.0 Flash client]
        VA3[8 tool definitions + implementations]
        VA4[_run_agent_loop agentic loop]
        VA5[_build_gemini_tools converter]
        VA6[SCENARIO_META · CONFIG_SUGGESTIONS]
    end

    AP1 --> CB1
    AP2 --> CB2
    AP3 --> VA1
    BE5 --> CB2
    BE6 --> CB2
    CB2 --> CB4
    VA1 --> CB2
    VA4 --> VA3
```

---

## 4. Input Data Model

Five CSV files are required. `accounts.csv` is joined to orders to add `GoalProfile`.

```mermaid
erDiagram
    ORDERS {
        string Name PK
        float Latitude
        float Longitude
        float ServiceTime
        datetime TimeWindowStart1
        datetime TimeWindowEnd1
        int Priority
        int SLAFlag
        string PreferredDepot
        string SpecialtyNames
        float MaxViolationTime1
        string AccountId FK
        string WorkType
        string GoalProfile
    }

    ROUTES {
        string Name PK
        string StartDepotName FK
        string EndDepotName
        datetime EarliestStartTime
        datetime LatestStartTime
        int MaxOrderCount
        float OvertimeStartTime
        float MaxTotalTime
        float TechnicianRating
        string SpecialtyNames
    }

    DEPOTS {
        string Name PK
        float Latitude
        float Longitude
    }

    ACCOUNTS {
        string AccountId PK
        string GoalProfile FK
    }

    GOAL_PROFILES {
        string GoalProfile PK
        float minimize_travel_time
        float prefer_higher_rated_technicians
        float maximize_sla_adherence
        float reduce_overtime
    }

    ORDERS ||--o{ ACCOUNTS : "AccountId join"
    ACCOUNTS }o--|| GOAL_PROFILES : "GoalProfile"
    ROUTES }o--|| DEPOTS : "StartDepotName"
    ORDERS }o--o{ DEPOTS : "PreferredDepot"
```

---

## 5. Agent Layer — base_engine.py

Five agents handle distinct responsibilities. They are instantiated once per backend run.

```mermaid
classDiagram
    class IntakeAgent {
        +validate_inputs(orders, routes, depots, accounts) dict
        +returns: order_count, route_count, depot_count, account_count
        +raises: RuntimeError if required columns missing
    }

    class PolicyAgent {
        +weights_for_order(order, goal_profiles_df) dict
        +goal_weights(goal_profiles_df, profile_name, override) dict
        +defaults: travel=1.0 rating=0.4 sla=0.6 overtime=0.5 skill=0.9 priority=0.4
        +strict_skill_bias: clamps skill >= 0.95
    }

    class AssignmentAgent {
        +assign_orders(orders, routes, depots, config) bundle
        +_score_route(order, route, weights) float
        +_nearest_neighbour_sequence(stops) list
        +_two_opt(route_stops) list
        +urgency_sort: SLAFlag DESC, Priority DESC, TW_End ASC
    }

    class ScenarioAgent {
        +apply(scenario_key, orders, routes) tuple
        +_eas_1(orders, routes) shifts time windows
        +_eas_2(orders) extends ServiceTime
        +_eas_3(orders) changes PreferredDepot
        +_eas_4(orders) downstream cascade
        +_rt_1(orders) inject urgent order
        +_rt_2(orders) drop top-priority order
        +_rt_3(orders) duration changes x1.35
        +_rt_4(routes) shift delay +90min
        +_rt_5(orders) shrink location hours
        +_rt_6(routes) drop top-rated route
        +_rt_7(orders, routes) combined EAS+RT
        +_gb_1_to_6(orders, routes) override weights
    }

    class ExplainAgent {
        +actions_for(scenario_key) list[str]
        +_ACTION_MAP: dict[str, list[str]]
        +returns: human-readable descriptions per scenario
    }

    AssignmentAgent --> PolicyAgent : uses weights
    ScenarioAgent --> AssignmentAgent : mutates inputs for
```

---

## 6. Scenario Engine — 18 Scenarios

The `DEFAULT_SCENARIOS` list drives all 18 runs. Each backend iterates over this list.

```mermaid
mindmap
  root((18 Scenarios))
    BASE
      Baseline impacted-subset solve
      No mutation applied
    EAS - Execution-Aware
      EAS_1
        TimeWindow shifted +60 min
        Top-priority order
      EAS_2
        ServiceTime +40 min
        Top-priority order
      EAS_3
        PreferredDepot changed
        Priority raised to 5
      EAS_4
        ServiceTime +30 on order 1
        TimeWindow +45 on order 2
    RT - Real-Time
      RT_1
        Inject urgent order
        Priority=5 SLAFlag=1 2hr window
      RT_2
        Drop top-priority order
        Cancellation scenario
      RT_3
        ServiceTime x1.35
        Applied to 3 orders
      RT_4
        EarliestStart +90 min
        MaxOrderCount minus 6
      RT_5
        TimeWindowEnd = Start+90min
        3 orders affected
      RT_6
        Drop top-rated route
        Technician sick scenario
      RT_7
        EAS_2 + EAS_1 + RT_4 combined
        All scenarios in real-time
    GB - Goal-Based
      GB_1
        travel=2.2 rating=0.1
        Minimize travel time
      GB_2
        rating=2.2 travel=0.45
        Prefer rated technicians
      GB_3
        skill=2.6 travel=0.5
        Prefer specialised
      GB_4
        sla=2.8 overtime=0.9
        Maximize SLA adherence
      GB_5
        overtime=3.0 sla=1.1
        Reduce overtime
      GB_6
        Uses goal_profiles.csv
        Customer-defined weights
```

---

## 7. Solver Backend Architecture

All 8 backends share the same entry signature and return the same output bundle via `_build_common_bundle`.

```mermaid
graph TB
    BS[run_backend_suite\nbackends: List[str]\nconfig: BackendConfig]

    BS --> B1[run_current_backend\nGreedy + 2-opt\n22s · violations]
    BS --> B2[run_hybrid_execution_aware_backend\nRegret + rolling repair\n1790s · zero violations]
    BS --> B3[run_adaptive_execution_aware_metaheuristic_backend\nMulti-candidate regret\n6472s · zero violations · best quality]
    BS --> B4[run_osrm_backend\nRoad-routed greedy\n4949s · violations]
    BS --> B5[run_pyvrp_backend\nPyVRP metaheuristic\n545s · ignores TW]
    BS --> B6[run_ortools_backend\nCVRPTW GLS\n868s · zero violations]
    BS --> B7[run_ortools_execution_aware_backend\nSplit-solve GLS\n770s · zero violations · WINNER]
    BS --> B8[run_esri_backend\nArcGIS Network Analyst\n973s · drops 8 orders avg]

    B1 & B2 & B3 & B4 & B5 & B6 & B7 & B8
    --> CBC[_build_common_bundle\nconcat 18 scenario results]
    --> OUT[/"Output Bundle\nscenario_summary\nroute_output_all\nstop_output_all\norder_output_all\nscenario_actions\nscenario_timings\nrequirement_checklist\nrun_meta"/]

    style B7 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
```

---

## 8. OR-Tools Execution-Aware — Split-Solve Deep Dive

The key innovation: locked orders never enter the OR-Tools model. This avoids infeasibility from 130+ zero-slack time constraints.

```mermaid
flowchart TD
    A([scenario_orders\nscenario_routes\nlocked_prefixes]) --> B

    B[Step 1 · Separate\nlocked_order_ids = union of all\nOrderIds in locked_prefixes\nopen_orders_df = orders NOT in locked set]

    B --> C[Step 2 · Anchor each vehicle\nFor each route r:\nif locked prefix non-empty:\n  anchor = last_locked_stop position + depart_min\nelse:\n  anchor = depot_lat/lon + EarliestStartTime]

    C --> D[Step 3 · Build OR-Tools model\nNodes = anchor_nodes + open_order_nodes ONLY\nCapacity = MaxOrderCount - n_locked\nShift window = remaining after locked work\nPATH_CHEAPEST_ARC + GUIDED_LOCAL_SEARCH\nFull ortools_max_runtime_seconds budget]

    D --> E{Solution\nfound?}

    E -->|yes| F[Step 4 · Merge output\nlocked stops → copy verbatim from baseline\nopen stops → from OR-Tools solution\nRecompute timing from anchor position/time\nSequences unified: locked prefix + open suffix]

    E -->|no / partial| G[Step 5 · Greedy fallback\nFor every order not in assigned_route_map:\n  Find nearest route with remaining capacity\n  Append stop with computed arrival/depart\nGuarantees AssignedOrders == total_orders ALWAYS]

    F --> G
    G --> H([Return merged result\n150/150 assigned\n0 late minutes\n0 overtime])

    style H fill:#EAF3DE,stroke:#3B6D11,color:#27500A
    style D fill:#E6F1FB,stroke:#185FA5,color:#0C447C
```

### Why naive pinning fails vs split-solve

```mermaid
graph LR
    subgraph "naive approach — FAILS"
        N1[Submit all 150 orders\n130 with zero-slack TW\n+ 10 open orders]
        --> N2[PATH_CHEAPEST_ARC\nmust satisfy 130 exact\ntime constraints simultaneously]
        --> N3[Infeasible first solution\n→ 0 orders assigned]
    end

    subgraph "split-solve — WORKS"
        S1[Submit only 10\nopen orders to OR-Tools\nSmall problem, full budget]
        --> S2[PATH_CHEAPEST_ARC\ntrivially finds first solution\nGLS searches deeply]
        --> S3[150/150 assigned\n0 violations\n1-3km better than plain OR-Tools]
    end
```

---

## 9. Locked-Prefix Mechanism

`_prepare_locked_prefixes()` determines which stops on each route are stable and can be frozen before re-optimisation.

```mermaid
flowchart TD
    IN([baseline_result\nscenario_orders\nscenario_routes\nsubset_orders]) --> A

    A[_changed_order_ids\ncompare baseline vs scenario\n→ changed · added · removed sets]
    --> B[_changed_route_names\nroutes that changed\nor were removed]
    --> C[Build impacted_route_names\n= changed_routes ∪ removed_routes\n∪ routes containing changed orders]

    C --> D{For each route\nin baseline stops}

    D -->|route in impacted set| E[Empty prefix\nFull re-solve on this route]
    D -->|no changes at all| F[Full prefix\nfully_locked_routes set\nCopy verbatim · no solver needed]
    D -->|partial impact| G[Prefix up to\nfirst impacted sequence number\nLock stops before impact point]

    E & F & G --> H{Special case:\nRT_1 / RT_6 / RT_7?}

    H -->|yes| I[_nearest_route_names\nFind top-3 routes nearest\nto new/changed orders\nUnlock their last 2 stops]
    H -->|no| J

    I --> J[Output dict:\nlocked_prefixes: Dict route→DataFrame\nfully_locked_routes: set\nlocked_order_ids: set\nchanged_order_ids: set\nimpacted_route_names: set]
```

---

## 10. Agentic AI Layer — vrp_agent.py

`VRPOrchestrator` is the core class. It wraps Google Gemini 2.0 Flash with function-calling and exposes all VRP operations as tools the LLM can invoke autonomously.

```mermaid
classDiagram
    class VRPOrchestrator {
        +inputs: Dict[str, DataFrame]
        +config: BackendConfig
        +results: Dict[str, Any]
        +progress_cb: Callable
        -_chat_session: ChatSession
        -_tool_calls_log: List[dict]
        -_genai: GenerativeModel
        -_model: GenerativeModel

        +chat(user_message) str
        +handle_event(scenario_key, reason) str
        +autonomous_improve(backend_name) str
        +reset_conversation() void
        +get_tool_calls_log() list

        -_run_agent_loop(user_message) str
        -_build_system_prompt() str
        -_build_gemini_tools() list
        -_dispatch_tool(name, input) Any

        -_tool_get_scenario_list() dict
        -_tool_explain_scenario(scenario_key) dict
        -_tool_analyze_results(backend_name, scenario_key) dict
        -_tool_detect_violations(backend_name, scenario_key, type) dict
        -_tool_compare_backends(scenario_key, priority) dict
        -_tool_suggest_config(goal, current_backend) dict
        -_tool_run_backend(backend_name, config_overrides) dict
        -_tool_trigger_reoptimization(backend_name, reason, scenario_key) dict
    }

    class SCENARIO_META {
        +18 scenario entries
        +keys: id, label, area, mutation
    }

    class CONFIG_SUGGESTIONS {
        +reduce_distance
        +eliminate_violations
        +faster_runtime
        +more_assignments
        +reduce_routes
        +reasoning per goal
    }

    class TOOLS {
        +8 tool definitions
        +Anthropic JSON Schema format
        +converted to Gemini FunctionDeclaration
    }

    VRPOrchestrator --> SCENARIO_META : reads
    VRPOrchestrator --> CONFIG_SUGGESTIONS : reads for suggest_config
    VRPOrchestrator --> TOOLS : registers with Gemini
```

---

## 11. Gemini Agent Loop

The `_run_agent_loop()` method runs until Gemini returns pure text (no more function calls) or hits 10 iterations.

```mermaid
sequenceDiagram
    participant U as User / app.py
    participant O as VRPOrchestrator
    participant G as Gemini 2.0 Flash
    participant T as Tool (Python fn)

    U->>O: chat("Which backend for SLA?")
    O->>O: start_chat() if no session

    loop Up to 10 iterations
        O->>G: send_message(user_message or FunctionResponse)
        G-->>O: response with FunctionCall parts

        alt FunctionCall present
            O->>O: _dispatch_tool(name, args)
            O->>T: execute tool function
            T-->>O: JSON result dict
            O->>O: append to _tool_calls_log
            O->>G: FunctionResponse(name, result)
        else Pure text response
            O-->>U: return final_text
        end
    end

    note over O,G: Tools called in this example:<br/>1. compare_backends(scenario="BASE", priority="no_violations")<br/>2. analyze_results(backend="OR-Tools EA")<br/>3. Returns: "OR-Tools EA wins — 150/150, 0 late, 232km avg"
```

---

## 12. Eight Agent Tools

Each tool maps 1:1 to a Python method. Gemini decides which to call based on the user's intent.

```mermaid
graph LR
    subgraph "Discovery tools"
        T1[get_scenario_list\nno params\nreturns 18 scenario IDs]
        T2[explain_scenario\nscenario_key\nreturns label · area · mutation]
    end

    subgraph "Analysis tools"
        T3[analyze_results\nbackend · scenario\nreturns dist · late · OT · routes · runtime]
        T4[detect_violations\nbackend · scenario · type\nreturns late routes · late orders · amounts]
        T5[compare_backends\nscenario · priority\nreturns ranked table with winner]
    end

    subgraph "Action tools"
        T6[suggest_config\ngoal · current_backend\nreturns BackendConfig overrides + reasoning]
        T7[run_backend\nbackend_name · config_overrides\ntriggers live solve · returns summary metrics]
        T8[trigger_reoptimization\nbackend · reason · scenario\nre-runs with improved config · before/after diff]
    end

    style T7 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
    style T8 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
```

### Tool decision logic

```mermaid
flowchart TD
    Q([User message]) --> A{Intent type}

    A -->|which backend / best / recommend| C1[compare_backends\npriority=balanced or from context]
    A -->|violations / late / overtime| C2[detect_violations\nthen trigger_reoptimization if bad]
    A -->|run / try / test X| C3[run_backend\nbackend_name from message]
    A -->|config / settings / improve| C4[suggest_config\ngoal inferred from context]
    A -->|what is / explain / scenario| C5[explain_scenario\nget_scenario_list if ID unknown]
    A -->|analyze / summarize / results| C6[analyze_results\nbackend=all if not specified]
    A -->|fix / reoptimize / better| C7[detect_violations → trigger_reoptimization\nautonomous chain]
```

---

## 13. Four Agentic Behaviors

```mermaid
graph TB
    subgraph "Behavior 1 · Natural language"
        NL1[User: 'Which backend for SLA?']
        --> NL2[Agent calls compare_backends\nscenario=BASE priority=no_violations]
        --> NL3[Agent calls analyze_results\nfor top-ranked backend]
        --> NL4[Returns: ranked table\nplain English explanation]
    end

    subgraph "Behavior 2 · Autonomous re-optimization"
        AR1[User: 'Fix violations in Greedy']
        --> AR2[Agent calls detect_violations\nbackend=Greedy]
        --> AR3[Agent calls suggest_config\ngoal=eliminate_violations]
        --> AR4[Agent calls trigger_reoptimization\nwith suggested overrides]
        --> AR5[Returns: before/after comparison\nimproved=True/False]
    end

    subgraph "Behavior 3 · Multi-step reasoning"
        MS1[User: 'Run OR-Tools EA and Adaptive\nwhich is better?']
        --> MS2[Agent calls run_backend OR-Tools EA]
        --> MS3[Agent calls run_backend Adaptive]
        --> MS4[Agent calls compare_backends]
        --> MS5[Returns: ranked comparison\nwith reasoning]
    end

    subgraph "Behavior 4 · Real-time reactive"
        RT1[Button: Technician sick RT_6]
        --> RT2[handle_event called\nscenario_key=RT_6]
        --> RT3[Agent calls explain_scenario RT_6]
        --> RT4[Agent calls run_backend OR-Tools EA]
        --> RT5[Agent calls analyze_results]
        --> RT6[Returns: impact analysis\nre-routing recommendation]
    end
```

---

## 14. Output Bundle Structure

Every backend returns an identical dict structure. All 8 DataFrames are available to the Streamlit UI and agent tools.

```mermaid
graph LR
    B[_build_common_bundle] --> SS[scenario_summary\n18 rows × 11 cols\nAssignedOrders · UnassignedOrders\nRoutesUsed · TotalDistanceKm\nLateMinutes · OvertimeMinutes\nTotalTravelMinutes · Backend\nScenarioLabel · LockedOrders\nUnlockedOrders]

    B --> RO[route_output_all\nN_routes × 14 cols\nRouteName · StartDepotName\nAssignedOrders · StartTime · EndTime\nTotalDistanceKm · TotalTravelMinutes\nTotalServiceMinutes · LateMinutes\nOvertimeMinutes · TechnicianRating]

    B --> SO[stop_output_all\nN_stops × 16 cols\nScenario · RouteName · Sequence\nOrderId · OrderName\nLatitude · Longitude\nArrivalTime · ServiceStart · DepartTime\nLateMinutes · TravelMinutes\nServiceMinutes · Priority\nGoalProfile · SpecialtyNames]

    B --> OO[order_output_all\noriginal order cols +\nScenario · Area\nAssignedRouteName\nAssigned 0/1 · Reason]

    B --> SA[scenario_actions\nBackend · Scenario\nAction human-readable string]

    B --> ST[scenario_timings\nBackend · Scenario\nScenarioLabel · RuntimeSeconds]

    B --> RC[requirement_checklist\nall 18 scenarios\nRequirement · Status · Backend]

    B --> RM[run_meta\nbackend name · subset counts\nconfig dict · repair_mode\nartifact paths]
```

---

## 15. Streamlit UI — Tab Architecture

```mermaid
graph TB
    APP[app.py\nst.tabs 6 tabs] --> T0

    subgraph T0[Tab 0 · Overview]
        O1[Backend run count metric]
        O2[Scenarios per source metric]
        O3[Uploaded order/route counts]
        O4[scenario_summary table all backends]
        O5[scenario_timings table]
        O6[notebook_artifacts_root path]
    end

    subgraph T1[Tab 1 · KPI Comparison]
        K1[Scenario selector dropdown]
        K2[6 Plotly bar charts:\nAssignedOrders · RoutesUsed\nTotalDistanceKm · TotalTravelMinutes\nLateMinutes · RuntimeSeconds]
        K3[One bar per backend per chart]
    end

    subgraph T2[Tab 2 · Map Explorer]
        M1[Backend + Scenario + Route selectors]
        M2[Folium interactive map]
        M3[Circular stop markers per route\n10-colour palette]
        M4[Polylines connecting stops in sequence]
        M5[Popup: OrderId · sequence · late min]
        M6[Depot home icons · CartoDB basemap]
    end

    subgraph T3[Tab 3 · Scenario Tables]
        S1[Backend + Scenario selectors]
        S2[4 DataFrames: Summary · Actions\nRoutes · Stops]
    end

    subgraph T4[Tab 4 · Export]
        E1[build_compare_excel\nmulti-sheet XLSX download]
        E2[One sheet group per backend:\n_summary · _routes · _stops · _timings]
        E3[run_meta JSON display]
    end

    subgraph T5[Tab 5 · AI Agent]
        A1[8 quick action buttons]
        A2[4 reactive event buttons]
        A3[st.chat_input conversation UI]
        A4[Tool calls log expandable]
        A5[Example prompts]
        A6[VRPOrchestrator in session_state]
    end

    APP --> T1 & T2 & T3 & T4 & T5
```

---

## 16. Policy Weight System

Assignment score drives greedy and hybrid backends. Lower score = better assignment.

```mermaid
graph TB
    subgraph "Score formula"
        F["score =
        travel   × dist_km
        + rating   × (5.5 - technician_rating) × 10
        + sla      × eta_pressure
        + overtime × (overtime_risk / 60)
        + skill    × skill_mismatch × 90-120
        + depot_mismatch × 4
        + load_ratio × 12-18
        - priority × priority_reward"]
    end

    subgraph "Default weights"
        W1[travel = 1.0\ndistance cost multiplier]
        W2[rating = 0.4\ntechnician quality penalty]
        W3[sla = 0.6\ntime-window pressure cost]
        W4[overtime = 0.5\nshift overflow penalty]
        W5[skill = 0.9\nspecialty mismatch penalty]
        W6[priority = 0.4\npriority reward subtracted]
    end

    subgraph "GB scenario overrides"
        GB1[GB_1: travel=2.2 rating=0.1 sla=0.35]
        GB2[GB_2: rating=2.2 travel=0.45]
        GB3[GB_3: skill=2.6 travel=0.5]
        GB4[GB_4: sla=2.8 overtime=0.9 priority=0.75]
        GB5[GB_5: overtime=3.0 sla=1.1]
        GB6[GB_6: loads from goal_profiles.csv]
    end

    subgraph "Order processing order"
        U[urgency sort:\nSLAFlag DESC → Priority DESC → TimeWindowEnd1 ASC]
    end
```

---

## 17. BackendConfig Parameters

`BackendConfig` is a Python dataclass. All fields are exposed in the Streamlit sidebar.

```mermaid
mindmap
  root((BackendConfig))
    Core
      speed_kmph = 35.0
      use_two_opt = True
      strict_skill_bias = True
      random_seed = 42
      max_orders = 350
      max_routes = 24
      depot_focus = None
      sample_by_priority = True
      fast_mode = True
    Hybrid / Adaptive
      hybrid_candidate_routes = 10
      hybrid_frontier_size = 28
      hybrid_local_search_passes = 4
      hybrid_max_hard_late_minutes = 30.0
      hybrid_shift_buffer_minutes = 15.0
      hybrid_no_improve_rounds = 4
      hybrid_compact_passes = 3
      hybrid_compact_route_limit = 10
      hybrid_global_relocate_passes = 3
      hybrid_global_swap_passes = 2
      hybrid_route_activation_penalty = 42.0
      hybrid_travel_focus_weight = 1.55
      hybrid_distance_focus_weight = 0.55
      hybrid_require_zero_late_overtime = True
    OSRM
      osrm_base_url = router.project-osrm.org
      osrm_profile = driving
      osrm_timeout = 20
      osrm_auto_reduce = True
      osrm_demo_max_orders = 30
      osrm_demo_max_routes = 6
    PyVRP
      pyvrp_max_runtime_seconds = 5
      pyvrp_allow_drop_orders = False
    OR-Tools
      ortools_max_runtime_seconds = 5
      ortools_allow_drop_orders = True
    Esri
      esri_portal_url = ""
      esri_username = ""
      esri_password = ""
      esri_travel_mode = Driving Time
```

---

## 18. Benchmark Results

Tested on 150 orders / 20 routes / 18 scenarios from the 40,000-order dataset.

```mermaid
xychart-beta
    title "Average distance km by backend (lower = better among zero-violation backends)"
    x-axis ["OR-Tools EA", "OR-Tools", "Esri", "Adaptive", "Hybrid", "Greedy"]
    y-axis "km" 0 --> 450
    bar [235, 237, 227, 357, 425, 389]
```

```mermaid
xychart-beta
    title "Total runtime seconds — all 18 scenarios (lower = faster)"
    x-axis ["Greedy", "PyVRP", "OR-Tools EA", "OR-Tools", "Esri", "Hybrid", "OSRM", "Adaptive"]
    y-axis "seconds" 0 --> 7000
    bar [22, 545, 770, 868, 973, 1790, 4949, 6472]
```

### Head-to-head: OR-Tools EA vs plain OR-Tools

```mermaid
graph LR
    subgraph "OR-Tools plain"
        P1[BASE: 233.2 km]
        P2[EAS avg: 233.4 km]
        P3[RT avg: 234.6 km]
        P4[GB avg: 243.2 km]
        P5[Runtime: 868 s]
        P6[Late min: 0]
        P7[OT min: 0]
        P8[Assigned: 150/150]
    end

    subgraph "OR-Tools EA — WINNER"
        E1[BASE: 231.8 km  ▼ 1.4km]
        E2[EAS avg: 232.8 km  ▼ 0.6km]
        E3[RT avg: 232.1 km  ▼ 2.5km]
        E4[GB avg: 239.8 km  ▼ 3.4km]
        E5[Runtime: 770 s  ▼ 11%]
        E6[Late min: 0]
        E7[OT min: 0]
        E8[Assigned: 150/150]
    end

    style E1 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
    style E2 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
    style E3 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
    style E4 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
    style E5 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
```

---

## 19. Deployment and Setup

```mermaid
flowchart LR
    subgraph "One-time setup"
        S1[git clone repo]
        --> S2[python -m venv vrp\nsource vrp/bin/activate]
        --> S3[pip install -r requirements.txt\npip install google-generativeai]
        --> S4[Get free Gemini key\naistudio.google.com]
        --> S5[export GOOGLE_API_KEY=AIza...\necho to ~/.bashrc for persistence]
    end

    subgraph "Run"
        R1[streamlit run app.py\n--server.port 8504]
        --> R2[open localhost:8504\nWSL: use Network URL]
        --> R3[Upload 5 CSV files\nor auto-load synthetic_data/]
        --> R4[Select backends\nclick Run comparison]
        --> R5[Open AI Agent tab\ntype or click quick actions]
    end

    subgraph "Artifact output"
        A1[notebook_artifacts/\n{backend_name}/\nvrp_scenario_results_full.xlsx\nrun_meta.json\nmaps_html/\nmaps_png/]
    end

    S5 --> R1
    R4 --> A1

    subgraph "Free tier limits"
        F1[Gemini 2.0 Flash\n1500 req/day\n15 RPM\nno credit card]
    end
```

### Requirements

```mermaid
graph LR
    subgraph "Core"
        streamlit
        pandas
        numpy
        plotly
        folium
        streamlit-folium
        openpyxl
    end

    subgraph "Solvers"
        ortools
        pyvrp
    end

    subgraph "Agentic AI"
        google-generativeai
    end

    subgraph "Optional"
        arcgis["arcgis (Esri backend)"]
        requests["requests (OSRM backend)"]
    end
```

---

## Key Design Decisions

| Decision | Alternative considered | Why this choice |
|---|---|---|
| Gemini 2.0 Flash for agent | Claude Sonnet, GPT-4o | Free tier (1,500/day), no card needed, strong function-calling |
| Split-solve for OR-Tools EA | Pin locked stops inside model | 130+ zero-slack constraints make PATH_CHEAPEST_ARC infeasible |
| Greedy fallback after OR-Tools | Reject if any unassigned | Guarantees 150/150 always, fallback rarely triggers |
| Locked prefix mechanism | Full re-solve every scenario | Preserves in-progress routes, reduces search space, faster runtime |
| Haversine distance | OSRM for all backends | OSRM public demo is rate-limited; haversine is consistent baseline |
| `ortools_allow_drop_orders=True` | Hard-assign all orders | Disjunction prizes improve solution quality; greedy fallback catches drops |
| 18 fixed scenarios | User-defined mutations | Reproducible benchmarks enable fair cross-backend comparison |

---

*Generated for [github.com/dranubhaparashar/Execution-Aware-VRP-Solver-and-Benchmark-Studio](https://github.com/dranubhaparashar/Execution-Aware-VRP-Solver-and-Benchmark-Studio)*
