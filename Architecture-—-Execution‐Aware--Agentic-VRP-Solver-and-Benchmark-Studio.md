> Full system architecture with Mermaid diagrams covering every layer: data ingestion, agent system, solver backends, agentic AI orchestration, scenario engine, output pipeline, and deployment.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Top-Level Data Flow](#2-top-level-data-flow)
3. [File Structure and Responsibilities](#3-file-structure-and-responsibilities)
4. [Input Data Model](#4-input-data-model)
5. [Agent Layer](#5-agent-layer)
6. [Scenario Engine — 18 Scenarios](#6-scenario-engine--18-scenarios)
7. [Solver Backend Architecture](#7-solver-backend-architecture)
8. [OR-Tools Execution-Aware — Split-Solve Deep Dive](#8-or-tools-execution-aware--split-solve-deep-dive)
9. [Locked-Prefix Mechanism](#9-locked-prefix-mechanism)
10. [Agentic AI Layer](#10-agentic-ai-layer)
11. [Gemini Agent Loop](#11-gemini-agent-loop)
12. [Eight Agent Tools](#12-eight-agent-tools)
13. [Four Agentic Behaviors](#13-four-agentic-behaviors)
14. [Output Bundle Structure](#14-output-bundle-structure)
15. [Streamlit UI Tab Architecture](#15-streamlit-ui-tab-architecture)
16. [Policy Weight System](#16-policy-weight-system)
17. [BackendConfig Parameters](#17-backendconfig-parameters)
18. [Benchmark Results](#18-benchmark-results)
19. [Deployment and Setup](#19-deployment-and-setup)

---

## 1. System Overview

Three-layer architecture: UI, Orchestration, and Solver.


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

Every backend run follows the same pipeline.

```mermaid
flowchart LR
    A[5 CSV files\norders · routes\ndepots · accounts\ngoal_profiles]
    --> B[load_inputs_from_uploads\nparse · coerce types\njoin accounts to orders]
    --> C[build_impacted_subset\ndepot filter\npriority sample · cap]
    --> D[ScenarioAgent.apply\nmutate orders and routes\nper scenario_key]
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
    --> G[_build_common_bundle\nconcat 18 scenario results]
    --> H[Output Bundle\n8 DataFrames]
    --> I[Streamlit UI\nExcel export\nroute maps]
```

---

## 3. File Structure and Responsibilities

```mermaid
graph TB
    subgraph APP["app.py  809 lines"]
        AP1[Sidebar config to BackendConfig]
        AP2[run_backend_suite call]
        AP3[6 tabs: Overview KPI Map\nScenario Tables Export AI Agent]
        AP4[Progress callbacks]
        AP5[Artifact save and load]
    end

    subgraph BASE["base_engine.py  933 lines"]
        BE1[load_inputs_from_uploads]
        BE2[build_impacted_subset]
        BE3[haversine_km]
        BE4[goal_weights · PolicyAgent]
        BE5[IntakeAgent · AssignmentAgent]
        BE6[ScenarioAgent · ExplainAgent]
        BE7[render_route_map Folium]
        BE8[DEFAULT_SCENARIOS 18 items]
    end

    subgraph CBS["compare_backends.py  5438 lines"]
        CB1[BackendConfig dataclass]
        CB2[8 run backend functions]
        CB3[prepare_locked_prefixes]
        CB4[build_common_bundle]
        CB5[ortools_ea_solve_scenario]
        CB6[hybrid helpers 15 functions]
        CB7[OSRMClient with cache]
        CB8[build_compare_excel]
    end

    subgraph AGENT["vrp_agent.py  960 lines"]
        VA1[VRPOrchestrator class]
        VA2[Gemini 2.0 Flash client]
        VA3[8 tool definitions]
        VA4[run_agent_loop]
        VA5[build_gemini_tools converter]
        VA6[SCENARIO_META · CONFIG_SUGGESTIONS]
    end

    AP1 --> CB1
    AP2 --> CB2
    AP3 --> VA1
    BE5 --> CB2
    CB2 --> CB4
    VA1 --> CB2
```

---

## 4. Input Data Model

Five CSV files required. accounts.csv joins to orders via AccountId.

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
        string AccountId FK
        string WorkType
    }

    ROUTES {
        string Name PK
        string StartDepotName FK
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
```

---

## 5. Agent Layer

Five agents in base_engine.py, each with a distinct responsibility.

```mermaid
graph TB
    subgraph IA["IntakeAgent"]
        IA1[validate inputs]
        IA2[count orders · routes · depots]
        IA3[raise error on missing columns]
    end

    subgraph PA["PolicyAgent"]
        PA1[weights_for_order]
        PA2[travel · rating · sla]
        PA3[overtime · skill · priority]
        PA4[reads GoalProfile from order]
    end

    subgraph AA["AssignmentAgent"]
        AA1[assign_orders]
        AA2[score each route per order]
        AA3[nearest neighbour sequence]
        AA4[optional 2-opt refinement]
        AA5[sort by SLAFlag then Priority]
    end

    subgraph SA["ScenarioAgent"]
        SA1[apply scenario_key mutation]
        SA2[EAS: shift time windows]
        SA3[RT: inject cancel delay sick]
        SA4[GB: override goal weights]
    end

    subgraph EA["ExplainAgent"]
        EA1[actions_for scenario_key]
        EA2[returns human-readable list]
        EA3[powers Scenario Actions tab]
    end

    AA --> PA
    SA --> AA
```

---

## 6. Scenario Engine — 18 Scenarios

```mermaid
graph TB
    ROOT((18 Scenarios)) --> BASE_G[BASE]
    ROOT --> EAS_G[EAS\nExecution-Aware]
    ROOT --> RT_G[RT\nReal-Time]
    ROOT --> GB_G[GB\nGoal-Based]

    BASE_G --> B1[BASE\nBaseline solve\nNo mutation]

    EAS_G --> E1[EAS_1\nTimeWindow plus 60 min]
    EAS_G --> E2[EAS_2\nServiceTime plus 40 min]
    EAS_G --> E3[EAS_3\nPreferredDepot changed\nPriority raised to 5]
    EAS_G --> E4[EAS_4\nDownstream cascade]

    RT_G --> R1[RT_1\nInject urgent order\nPriority 5 SLAFlag 1]
    RT_G --> R2[RT_2\nDrop top-priority order]
    RT_G --> R3[RT_3\nServiceTime x1.35 on 3 orders]
    RT_G --> R4[RT_4\nShift start plus 90 min\nCapacity minus 6]
    RT_G --> R5[RT_5\nLocation hours shrink]
    RT_G --> R6[RT_6\nDrop top-rated route\nTechnician sick]
    RT_G --> R7[RT_7\nEAS2 plus EAS1 plus RT4]

    GB_G --> G1[GB_1\ntravel 2.2\nMinimize travel]
    GB_G --> G2[GB_2\nrating 2.2\nPrefer rated techs]
    GB_G --> G3[GB_3\nskill 2.6\nPrefer specialised]
    GB_G --> G4[GB_4\nsla 2.8\nMaximize SLA]
    GB_G --> G5[GB_5\novertime 3.0\nReduce overtime]
    GB_G --> G6[GB_6\nCustomer weights\ngoal_profiles.csv]

    style ROOT fill:#E1F5EE,stroke:#0F6E56,color:#085041
    style EAS_G fill:#E6F1FB,stroke:#185FA5,color:#0C447C
    style RT_G fill:#FAEEDA,stroke:#854F0B,color:#633806
    style GB_G fill:#EAF3DE,stroke:#3B6D11,color:#27500A
```

---

## 7. Solver Backend Architecture

All 8 backends share the same entry signature and return the same output bundle.

```mermaid
graph TB
    BS[run_backend_suite\nbackends list\nconfig BackendConfig]

    BS --> B1[run_current_backend\nGreedy plus 2-opt\n22s · violations]
    BS --> B2[run_hybrid_execution_aware_backend\nRegret plus rolling repair\n1790s · zero violations]
    BS --> B3[run_adaptive_execution_aware_backend\nMulti-candidate regret\n6472s · zero violations]
    BS --> B4[run_osrm_backend\nRoad-routed greedy\n4949s · violations]
    BS --> B5[run_pyvrp_backend\nPyVRP metaheuristic\n545s · ignores TW]
    BS --> B6[run_ortools_backend\nCVRPTW GLS\n868s · zero violations]
    BS --> B7[run_ortools_execution_aware_backend\nSplit-solve GLS\n770s · zero violations · WINNER]
    BS --> B8[run_esri_backend\nArcGIS Network Analyst\n973s · drops 8 orders avg]

    B1 & B2 & B3 & B4 & B5 & B6 & B7 & B8
    --> CBC[_build_common_bundle\nconcat 18 scenario results]
    --> OUT[Output Bundle\nscenario_summary\nroute_output_all\nstop_output_all\norder_output_all\nscenario_actions\nscenario_timings\nrun_meta]

    style B7 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
```

---

## 8. OR-Tools Execution-Aware — Split-Solve Deep Dive

The key innovation: locked orders never enter the OR-Tools model.

```mermaid
flowchart TD
    A([scenario_orders\nscenario_routes\nlocked_prefixes]) --> B

    B[Step 1 Separate\nlocked_order_ids = all OrderIds in locked_prefixes\nopen_orders_df = orders NOT in locked set]

    B --> C[Step 2 Anchor each vehicle\nif locked prefix exists:\n  anchor = last locked stop position plus depart_min\nelse:\n  anchor = depot lat lon plus EarliestStartTime]

    C --> D[Step 3 Build OR-Tools model\nNodes = anchor nodes plus open order nodes ONLY\nCapacity = MaxOrderCount minus n_locked\nShift window = remaining after locked work\nPATH_CHEAPEST_ARC plus GUIDED_LOCAL_SEARCH]

    D --> E{Solution\nfound?}

    E -->|yes| F[Step 4 Merge output\nlocked stops copy verbatim from baseline\nopen stops from OR-Tools solution\nrecompute timing from anchor]

    E -->|no or partial| G[Step 5 Greedy fallback\nFor every unassigned order:\n  find nearest route with capacity\n  append with computed timing\nGuarantees 100 percent assignment always]

    F --> G
    G --> H([Result\n150 of 150 assigned\n0 late minutes\n0 overtime])

    style H fill:#EAF3DE,stroke:#3B6D11,color:#27500A
    style D fill:#E6F1FB,stroke:#185FA5,color:#0C447C
```

### Why naive pinning fails

```mermaid
graph LR
    subgraph FAILS["Naive approach — FAILS"]
        N1[Submit all 150 orders\n130 with zero-slack TW\nplus 10 open orders]
        --> N2[PATH_CHEAPEST_ARC\nmust satisfy 130 exact\ntime constraints at once]
        --> N3[Infeasible first solution\n0 orders assigned]
    end

    subgraph WORKS["Split-solve — WORKS"]
        S1[Submit only 10\nopen orders to OR-Tools\nSmall problem full budget]
        --> S2[PATH_CHEAPEST_ARC\ntrivially finds first solution\nGLS searches deeply]
        --> S3[150 of 150 assigned\n0 violations\n1 to 3 km better than plain OR-Tools]
    end
```

---

## 9. Locked-Prefix Mechanism

`_prepare_locked_prefixes()` determines which stops are stable and can be frozen.

```mermaid
flowchart TD
    IN([baseline_result\nscenario_orders\nscenario_routes]) --> A

    A[changed_order_ids\ncompare baseline vs scenario\nchanged · added · removed sets]
    --> B[changed_route_names\nroutes that changed\nor were removed]
    --> C[Build impacted_route_names\nchanged routes\nplus routes with changed orders]

    C --> D{For each route\nin baseline}

    D -->|impacted| E[Empty prefix\nFull re-solve on this route]
    D -->|no changes| F[Full prefix\nfully_locked_routes\nCopy verbatim]
    D -->|partial| G[Prefix up to\nfirst impacted sequence\nLock stops before that point]

    E & F & G --> H{Special case\nRT_1 RT_6 RT_7?}

    H -->|yes| I[nearest_route_names\nFind top 3 routes nearest\nto new or changed orders\nUnlock their last 2 stops]
    H -->|no| J[Output\nlocked_prefixes Dict\nfully_locked_routes set\nlocked_order_ids set\nimpacted_route_names set]

    I --> J
```

---

## 10. Agentic AI Layer

`VRPOrchestrator` wraps Gemini 2.0 Flash with function-calling.

```mermaid
graph TB
    subgraph ORC["VRPOrchestrator — vrp_agent.py"]
        subgraph PUB["Public methods"]
            M1[chat user_message]
            M2[handle_event scenario_key reason]
            M3[autonomous_improve backend_name]
            M4[reset_conversation]
            M5[get_tool_calls_log]
        end

        subgraph PRIV["Private methods"]
            P1[run_agent_loop]
            P2[build_system_prompt]
            P3[build_gemini_tools]
            P4[dispatch_tool]
        end

        subgraph TOOLS["8 Tool implementations"]
            T1[tool_get_scenario_list]
            T2[tool_explain_scenario]
            T3[tool_analyze_results]
            T4[tool_detect_violations]
            T5[tool_compare_backends]
            T6[tool_suggest_config]
            T7[tool_run_backend]
            T8[tool_trigger_reoptimization]
        end
    end

    META[SCENARIO_META\n18 entries\nid label area mutation]
    SUGG[CONFIG_SUGGESTIONS\nreduce_distance\neliminate_violations\nfaster_runtime\nmore_assignments\nreduce_routes]
    TDEF[TOOLS list\n8 JSON Schema definitions\nconverted to Gemini FunctionDeclaration]

    ORC --> META
    ORC --> SUGG
    ORC --> TDEF
```

---

## 11. Gemini Agent Loop

`_run_agent_loop()` runs until Gemini returns pure text or hits 10 iterations.

```mermaid
sequenceDiagram
    participant U as User / app.py
    participant O as VRPOrchestrator
    participant G as Gemini 2.0 Flash
    participant T as Tool Python fn

    U->>O: chat("Which backend for SLA?")
    O->>O: start_chat if no session

    loop Up to 10 iterations
        O->>G: send_message user_message or FunctionResponse
        G-->>O: response with FunctionCall parts

        alt FunctionCall present
            O->>O: dispatch_tool name args
            O->>T: execute tool function
            T-->>O: JSON result dict
            O->>O: append to tool_calls_log
            O->>G: FunctionResponse name result
        else Pure text response
            O-->>U: return final_text
        end
    end

    note over O,G: Example chain\n1. compare_backends scenario BASE priority no_violations\n2. analyze_results backend OR-Tools EA\n3. Returns OR-Tools EA wins 150 of 150 0 late 232km
```

---

## 12. Eight Agent Tools

```mermaid
graph LR
    subgraph DISC["Discovery tools"]
        T1[get_scenario_list\nno params\nreturns 18 scenario IDs]
        T2[explain_scenario\nscenario_key\nreturns label area mutation]
    end

    subgraph ANAL["Analysis tools"]
        T3[analyze_results\nbackend · scenario\nreturns dist late OT routes runtime]
        T4[detect_violations\nbackend · scenario · type\nreturns late routes and orders]
        T5[compare_backends\nscenario · priority\nreturns ranked table with winner]
    end

    subgraph ACT["Action tools"]
        T6[suggest_config\ngoal · current_backend\nreturns BackendConfig overrides]
        T7[run_backend\nbackend · config_overrides\nlive solve returns metrics]
        T8[trigger_reoptimization\nbackend · reason · scenario\nre-runs before and after diff]
    end

    style T7 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
    style T8 fill:#EAF3DE,stroke:#3B6D11,color:#27500A
```

### Tool decision logic

```mermaid
flowchart TD
    Q([User message]) --> A{Intent}

    A -->|which backend best recommend| C1[compare_backends]
    A -->|violations late overtime| C2[detect_violations\nthen trigger_reoptimization]
    A -->|run try test| C3[run_backend]
    A -->|config settings improve| C4[suggest_config]
    A -->|what is explain scenario| C5[explain_scenario]
    A -->|analyze summarize results| C6[analyze_results]
    A -->|fix reoptimize better| C7[detect_violations\nthen trigger_reoptimization]
```

---

## 13. Four Agentic Behaviors

```mermaid
graph TB
    subgraph B1["Behavior 1 Natural language"]
        NL1[User: Which backend for SLA?]
        --> NL2[Agent calls compare_backends\nscenario BASE priority no_violations]
        --> NL3[Agent calls analyze_results\nfor top backend]
        --> NL4[Returns ranked table\nwith plain English explanation]
    end

    subgraph B2["Behavior 2 Autonomous re-optimization"]
        AR1[User: Fix violations in Greedy]
        --> AR2[Agent calls detect_violations\nbackend Greedy]
        --> AR3[Agent calls suggest_config\ngoal eliminate_violations]
        --> AR4[Agent calls trigger_reoptimization]
        --> AR5[Returns before and after comparison]
    end

    subgraph B3["Behavior 3 Multi-step reasoning"]
        MS1[User: Run OR-Tools EA and Adaptive\nwhich is better?]
        --> MS2[Agent calls run_backend OR-Tools EA]
        --> MS3[Agent calls run_backend Adaptive]
        --> MS4[Agent calls compare_backends]
        --> MS5[Returns ranked comparison]
    end

    subgraph B4["Behavior 4 Real-time reactive"]
        RT1[Button: Technician sick RT_6]
        --> RT2[handle_event called\nscenario_key RT_6]
        --> RT3[Agent calls explain_scenario RT_6]
        --> RT4[Agent calls run_backend OR-Tools EA]
        --> RT5[Agent calls analyze_results]
        --> RT6[Returns impact analysis\nand re-routing recommendation]
    end
```

---

## 14. Output Bundle Structure

Every backend returns the same dict structure from `_build_common_bundle()`.

```mermaid
graph LR
    B[_build_common_bundle] --> SS[scenario_summary\n18 rows\nAssignedOrders UnassignedOrders\nRoutesUsed TotalDistanceKm\nLateMinutes OvertimeMinutes\nTotalTravelMinutes Backend]

    B --> RO[route_output_all\nper route per scenario\nRouteName StartDepotName\nAssignedOrders StartTime EndTime\nTotalDistanceKm LateMinutes\nOvertimeMinutes TechnicianRating]

    B --> SO[stop_output_all\nper stop per scenario\nRouteName Sequence OrderId\nArrivalTime DepartTime\nLateMinutes TravelMinutes\nServiceMinutes Priority]

    B --> OO[order_output_all\noriginal cols plus\nAssignedRouteName\nAssigned 0 or 1\nReason string]

    B --> SA[scenario_actions\nBackend Scenario\nAction description]

    B --> ST[scenario_timings\nBackend Scenario\nRuntimeSeconds]

    B --> RM[run_meta\nbackend name\nconfig dict\nrepair_mode\nartifact paths]
```

---

## 15. Streamlit UI Tab Architecture

```mermaid
graph TB
    APP[app.py\nst.tabs 6 tabs]

    APP --> T0[Tab 0 Overview\nbackend run count\nscenarios per source\norder and route counts\nscenario_summary table\nscenario_timings table]

    APP --> T1[Tab 1 KPI Comparison\nscenario selector\n6 Plotly bar charts\nAssignedOrders RoutesUsed\nTotalDistanceKm TotalTravelMinutes\nLateMinutes RuntimeSeconds]

    APP --> T2[Tab 2 Map Explorer\nbackend scenario route selectors\nFolium interactive map\nstop markers per route\npolylines in sequence\nOrderId popup with late min]

    APP --> T3[Tab 3 Scenario Tables\nbackend and scenario selectors\n4 DataFrames\nSummary Actions Routes Stops]

    APP --> T4[Tab 4 Export\nbuild_compare_excel XLSX\none sheet group per backend\nrun_meta JSON display]

    APP --> T5[Tab 5 AI Agent\n8 quick action buttons\n4 reactive event buttons\nst.chat_input conversation\ntool calls log\nVRPOrchestrator in session_state]
```

---

## 16. Policy Weight System

Assignment score drives greedy and hybrid backends. Lower score means better assignment.

```mermaid
graph TB
    subgraph FORMULA["Score formula — lower is better"]
        F1[travel weight x distance km]
        F2[rating weight x 5.5 minus technician_rating x 10]
        F3[sla weight x time window pressure]
        F4[overtime weight x overtime risk div 60]
        F5[skill weight x skill mismatch x 90 to 120]
        F6[depot mismatch x 4]
        F7[load ratio x 12 to 18]
        F8[minus priority weight x priority reward]
    end

    subgraph DEFAULTS["Default weights"]
        W1[travel = 1.0]
        W2[rating = 0.4]
        W3[sla = 0.6]
        W4[overtime = 0.5]
        W5[skill = 0.9]
        W6[priority = 0.4]
    end

    subgraph OVERRIDES["GB scenario overrides"]
        GB1[GB_1: travel 2.2 rating 0.1]
        GB2[GB_2: rating 2.2 travel 0.45]
        GB3[GB_3: skill 2.6 travel 0.5]
        GB4[GB_4: sla 2.8 overtime 0.9]
        GB5[GB_5: overtime 3.0 sla 1.1]
        GB6[GB_6: from goal_profiles.csv]
    end

    subgraph ORDER["Processing order"]
        U[SLAFlag DESC then Priority DESC then TimeWindowEnd1 ASC]
    end
```

---

## 17. BackendConfig Parameters

`BackendConfig` is a Python dataclass. All fields are in the Streamlit sidebar.

```mermaid
graph TB
    CFG((BackendConfig)) --> CORE[Core]
    CFG --> HYB[Hybrid and Adaptive]
    CFG --> OSRM_G[OSRM]
    CFG --> PYVRP_G[PyVRP]
    CFG --> ORT_G[OR-Tools]
    CFG --> ESRI_G[Esri]

    CORE --> C1[speed_kmph = 35.0]
    CORE --> C2[use_two_opt = True]
    CORE --> C3[strict_skill_bias = True]
    CORE --> C4[random_seed = 42]
    CORE --> C5[max_orders = 350]
    CORE --> C6[max_routes = 24]
    CORE --> C7[depot_focus = None]
    CORE --> C8[sample_by_priority = True]

    HYB --> H1[hybrid_candidate_routes = 10]
    HYB --> H2[hybrid_frontier_size = 28]
    HYB --> H3[hybrid_local_search_passes = 4]
    HYB --> H4[hybrid_max_hard_late_minutes = 30.0]
    HYB --> H5[hybrid_route_activation_penalty = 42.0]
    HYB --> H6[hybrid_compact_passes = 3]
    HYB --> H7[hybrid_global_relocate_passes = 3]
    HYB --> H8[hybrid_global_swap_passes = 2]
    HYB --> H9[hybrid_require_zero_late_overtime = True]

    OSRM_G --> O1[osrm_base_url = router.project-osrm.org]
    OSRM_G --> O2[osrm_profile = driving]
    OSRM_G --> O3[osrm_auto_reduce = True]
    OSRM_G --> O4[osrm_demo_max_orders = 30]

    PYVRP_G --> PV1[pyvrp_max_runtime_seconds = 5]
    PYVRP_G --> PV2[pyvrp_allow_drop_orders = False]

    ORT_G --> OR1[ortools_max_runtime_seconds = 5]
    ORT_G --> OR2[ortools_allow_drop_orders = True]

    ESRI_G --> ES1[esri_portal_url]
    ESRI_G --> ES2[esri_travel_mode = Driving Time]

    style CFG fill:#E1F5EE,stroke:#0F6E56,color:#085041
    style CORE fill:#E6F1FB,stroke:#185FA5,color:#0C447C
    style HYB fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    style ORT_G fill:#EAF3DE,stroke:#3B6D11,color:#27500A
```

---

## 18. Benchmark Results

Tested on 150 orders / 20 routes / 18 scenarios from the 40,000-order dataset.

| Backend | Assigned | Dist km avg | Late min | OT min | Runtime s | Violations |
|---|---|---|---|---|---|---|
| **OR-Tools EA** | **150** | **235** | **0** | **0** | **770** | **None — WINNER** |
| OR-Tools | 150 | 237 | 0 | 0 | 868 | None |
| Esri | 142 | 227 | 2 | 0 | 973 | Rare · drops 8 orders |
| Adaptive | 150 | 357 | 0 | 0 | 6472 | None · very slow |
| Hybrid | 150 | 425 | 0 | 0 | 1790 | None |
| Greedy | 150 | 389 | 12837 | 2566 | 22 | High |
| PyVRP | 150 | 114 | 7471 | 3923 | 545 | High · ignores TW |
| OSRM | 150 | 517 | 13657 | 2904 | 4949 | High |

### OR-Tools EA vs OR-Tools — head to head

```mermaid
graph LR
    subgraph PLAIN["OR-Tools plain"]
        P1[BASE: 233.2 km]
        P2[EAS avg: 233.4 km]
        P3[RT avg: 234.6 km]
        P4[GB avg: 243.2 km]
        P5[Runtime: 868 s]
        P6[Late min: 0]
        P7[Assigned: 150 of 150]
    end

    subgraph EA["OR-Tools EA — WINNER"]
        E1[BASE: 231.8 km minus 1.4 km]
        E2[EAS avg: 232.8 km minus 0.6 km]
        E3[RT avg: 232.1 km minus 2.5 km]
        E4[GB avg: 239.8 km minus 3.4 km]
        E5[Runtime: 770 s minus 11 pct]
        E6[Late min: 0]
        E7[Assigned: 150 of 150]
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
    subgraph SETUP["One-time setup"]
        S1[git clone repo]
        --> S2[python -m venv vrp\nsource vrp/bin/activate]
        --> S3[pip install -r requirements.txt\npip install google-generativeai]
        --> S4[Get free Gemini key\naistudio.google.com]
        --> S5[export GOOGLE_API_KEY equals AIza\nadd to .bashrc for persistence]
    end

    subgraph RUN["Run"]
        R1[streamlit run app.py\n--server.port 8504]
        --> R2[open localhost:8504\nWSL: use Network URL shown in terminal]
        --> R3[Upload 5 CSV files\nor auto-load synthetic_data folder]
        --> R4[Select backends\nclick Run comparison]
        --> R5[Open AI Agent tab\ntype or click quick actions]
    end

    subgraph OUT["Artifact output"]
        A1[notebook_artifacts\nbackend_name folder\nvrp_scenario_results_full.xlsx\nrun_meta.json\nmaps_html\nmaps_png]
    end

    S5 --> R1
    R4 --> A1

    subgraph FREE["Free tier"]
        F1[Gemini 2.0 Flash\n1500 req per day\n15 RPM\nno credit card needed]
    end
```

### Requirements

```mermaid
graph LR
    subgraph CORE["Core"]
        streamlit
        pandas
        numpy
        plotly
        folium
        openpyxl
    end

    subgraph SOLVERS["Solvers"]
        ortools
        pyvrp
    end

    subgraph AI["Agentic AI"]
        google_generativeai[google-generativeai]
    end

    subgraph OPT["Optional"]
        arcgis
        requests
    end
```

---

## Key Design Decisions

| Decision | Alternative considered | Why this choice |
|---|---|---|
| Gemini 2.0 Flash for agent | Claude Sonnet, GPT-4o | Free tier 1500 per day, no card needed, strong function-calling |
| Split-solve for OR-Tools EA | Pin locked stops inside model | 130+ zero-slack constraints make PATH_CHEAPEST_ARC infeasible |
| Greedy fallback after OR-Tools | Reject if any unassigned | Guarantees 150 of 150 always, fallback rarely triggers |
| Locked prefix mechanism | Full re-solve every scenario | Preserves in-progress routes, reduces search space, faster runtime |
| Haversine distance | OSRM for all backends | OSRM public demo is rate-limited; haversine is consistent baseline |
| ortools_allow_drop_orders True | Hard-assign all orders | Disjunction prizes improve quality; greedy fallback catches drops |
| 18 fixed scenarios | User-defined mutations | Reproducible benchmarks enable fair cross-backend comparison |

---
## Project Links

Explore the project here:

- **GitHub:** [Execution-Aware-Agentic-VRP-Solver-and-Benchmark-Studio](https://github.com/dranubhaparashar/Execution-Aware-Agentic-VRP-Solver-and-Benchmark-Studio/tree/main)
- **Hugging Face Demo:** [Execution-Aware-Agentic-VRP-Solver-and-Benchmark-Studio](https://huggingface.co/spaces/AnubhaParashar/Execution-Aware-Agentic-VRP-Solver-and-Benchmark-Studio)
- **YouTube Demo:** [Watch here](https://www.youtube.com/watch?v=FqVuVjW20yo)


*Generated for [github.com/dranubhaparashar/Execution-Aware-VRP-Solver-and-Benchmark-Studio](https://github.com/dranubhaparashar/Execution-Aware-VRP-Solver-and-Benchmark-Studio)*
