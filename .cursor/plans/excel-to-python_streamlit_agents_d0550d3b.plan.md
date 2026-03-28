---
name: Excel-to-Python Streamlit Agents
overview: "Greenfield build: semantic Excel logic extraction (deterministic IR + dependency graph) plus a Gemini multi-agent orchestration layer (formula interpretation, codegen polish, notebook assembly, optional validation) inside Streamlit, outputting a traceable .ipynb."
todos:
  - id: scaffold-project
    content: "Init project with uv: `pyproject.toml` (PEP 621), lockfile via `uv lock`, `.python-version`, optional monorepo layout, README dev commands (`uv sync`, `uv run streamlit ...`), secrets pattern for `GEMINI_API_KEY`"
    status: pending
  - id: ingest-ir
    content: "Sheet parser (deterministic): openpyxl → Workbook IR (cells, formulas, values, names, used ranges) + JSON/Pydantic schemas in `core/`"
    status: pending
  - id: ref-graph
    content: "Dependency graph (deterministic): parse refs from formulas, networkx DAG/SCC/cycles, topo batches for LLM"
    status: pending
  - id: orchestrator-langgraph
    content: LangGraph orchestrator with shared state, retries, per-node telemetry; wire deterministic pre-steps then LLM nodes
    status: pending
  - id: formula-codegen-llm
    content: "Gemini nodes: formula interpreter + code generator/reviewer (structured I/O, few-shot), batched by graph layers"
    status: pending
  - id: nbformat-export
    content: "Notebook builder: assemble markdown + code via nbformat; Streamlit download + code preview; optional pyperclip-style copy"
    status: pending
  - id: validation-engine
    content: "Validation agent (Phase 3+): optional computed-value snapshot vs safe execution compare; float tolerance; no blind exec in MVP"
    status: pending
  - id: fixtures-tests
    content: Fixtures xlsx + tests for ingest/graph; CI runs `uv sync --frozen` + `uv run pytest` without live Gemini by default
    status: pending
isProject: false
---

# Excel → Python (.ipynb): multi-agent Streamlit app (Gemini + LangGraph)

## What you are building (four engines)

You are not “dumping cells to Python”. You are building:

1. **Semantic parser for Excel logic** — structured workbook IR (formulas, constants, names), not ambiguous prose.
2. **Dependency graph builder** — execution order, cycles, batching for LLM context limits.
3. **Code generator** — readable Python (pandas or functional style — product decision below).
4. **Validation engine** — comparisons and guardrails so users can trust outputs (phased).

Pipeline:

```text
Excel → Structured logic (IR) → Dependency graph → Python code → Notebook (.ipynb) [→ validation]
```

## Goals and non-goals

- **Goal**: Upload `.xlsx`; download a Jupyter notebook that reproduces **cell formulas**, **defined names**, and **cross-sheet references** as Python, with clear structure and optional **Excel ↔ Python traceability** (recommended default: on).
- **Non-goals (current scope)**: VBA/macros, Power Query, guaranteed 100% Excel function coverage on day one, silent handling of circular spreadsheets without explicit warnings/stubs.

## Core system architecture

Use a **multi-agent pipeline** with an **orchestrator** (LangGraph recommended). The orchestrator **splits work by sheet and by graph batch**, maintains **shared state** (IR, graph, generated snippets, validation results), and routes failures to retry or human-visible errors.

```mermaid
flowchart TB
  subgraph ui [Streamlit UI]
    Upload[Upload xlsx]
    Status[Agent progress]
    Preview[Preview code]
    Download[Download ipynb]
  end
  subgraph orch [Orchestrator LangGraph]
    O[Orchestrator node]
  end
  subgraph pipeline [Pipeline nodes]
    P[Sheet parser]
    G[Dependency graph builder]
    F[Formula interpreter LLM]
    C[Code generator LLM]
    N[Notebook builder]
    V[Validation agent]
  end
  Upload --> O
  O --> P
  O --> G
  O --> F
  O --> C
  O --> N
  O --> V
  N --> Download
  N --> Preview
  O --> Status
```



**Critical design rule (from both plans):** use **LLM only** where semantics are hard; use **deterministic code** for I/O and graph topology.


| Step                   | You called it             | Implementation                                                              |
| ---------------------- | ------------------------- | --------------------------------------------------------------------------- |
| Read xlsx, emit IR     | Sheet Parser Agent        | **Deterministic** (`openpyxl`). Not an LLM.                                 |
| Refs → edges, order    | Dependency Graph Agent    | **Deterministic** (`networkx` + reference parser).                          |
| Excel fn semantics     | Formula Interpreter Agent | **Gemini** + structured output + few-shot prompts.                          |
| Clean refactor / style | Code Generator Agent      | **Gemini** (can merge with interpreter in v1; split when prompts diverge).  |
| Assemble `.ipynb`      | Notebook Builder Agent    | Mostly **deterministic** (`nbformat`); LLM optional for narrative markdown. |
| Compare outputs        | Validation Agent          | **Deterministic** compare + optional **tiny** safe execution sandbox later. |
| Control flow           | Orchestrator Agent        | **LangGraph** state machine.                                                |


**Excel libraries:** prefer `**openpyxl` (read-only)** for Streamlit/cloud — no Excel install. `**xlwings`** ties to a local Excel runtime; only consider for a **desktop-only** mode, not the default.

## Workbook IR (shared memory anchor)

Single structured object (Pydantic → JSON) consumed by all agents:

- Per sheet: used range; `A1`-style addresses → `{value?, formula?, format?}`; merged cells.
- **Defined names** and their resolved range/formula.
- Per formula cell: **parsed dependency list** (absolute/relative/`$`, `Sheet!A1`, names).
- Graph metadata: topo layers, **SCCs** (circular ref islands), external workbook refs (flag unsupported).

**Reference parsing:** small grammar or battle-tested parser — feed **formula + dependency JSON** to Gemini, not “guess the grid from scratch”.

## Agent breakdown (simple but powerful)

### 1) Orchestrator Agent (LangGraph)

- Splits workbook by sheets and **by graph batches** (layers or subgraphs).
- Maintains state: IR, batch queue, generated code blocks, errors, telemetry.
- Policies: max tokens per batch, retry with reduced batch, fail fast on ingest errors.

### 2) Sheet Parser Agent (deterministic)

- Input: `.xlsx` bytes.
- Output: IR JSON (your example shape extended with names and sheet-qualified coords).

### 3) Formula Interpreter Agent (Gemini)

- Input: batch of formulas + local neighborhood in IR + naming policy from orchestrator.
- Output: symbolic Python expressions or assignments (structured — e.g. list of `{cell, python_expr}`).
- Handles nested `IF`, lookups, tricky edge cases; uses **function-calling / JSON schema** where the SDK allows.

### 4) Dependency Graph Agent (deterministic)

- Builds `predecessors` / `successors`, DAG layers, cycle SCCs.
- Feeds **execution order** to codegen and prevents “use before assign” in output.

### 5) Code Generator Agent (Gemini or merge with interpreter)

- Input: interpreted snippets + style policy (**pandas** vs **pure functions** — see open questions).
- Output: consolidated module-like code: imports, helpers, sheet namespaces (`sheet1_df` / `namespace` dict pattern for `Sheet2!A1`).

### 6) Notebook Builder Agent (mostly deterministic)

- Input: ordered code blocks + optional markdown from LLM.
- Output: `nbformat.v4` notebook: setup cell, per-sheet sections, **traceability appendix** (Excel address → Python variable/cell).

### 7) Validation Agent (phased)

- **v1:** structural checks — `ast.parse`, duplicate assignments, undefined names (static).
- **v2:** user supplies **computed snapshot** (second xlsx with values-only export, or CSV) — compare with **tolerant float** compare after guarded execution.
- **v3:** restricted execution sandbox (explicit opt-in) — never auto-run untrusted LLM output without user consent.

## LLM stack (latest tools, your preference)

- **Primary:** **Gemini** via current `google-genai` SDK — use a **strong / reasoning-capable** model for interpreter+generator, **smaller/faster** for optional prose-only steps.
- **Orchestration:** LangGraph.
- **Optional:** if you later add a second provider, keep it behind an interface; default product story remains Gemini.

Where LLM is needed vs not:


| Use LLM                             | Do not use LLM            |
| ----------------------------------- | ------------------------- |
| Formula semantics, nesting, lookups | Reading workbook bytes    |
| Idiomatic cleanup, comments         | Building edges, topo sort |
| Explaining logic in markdown        | Parsing xlsx XML/objects  |


## Streamlit app (minimal, functional)

- `st.file_uploader(..., type=["xlsx"])`.
- Progress: “Parsing sheets…”, “Building dependency graph…”, “Interpreting formula batch k/n…”, “Building notebook…”, “Validating…”.
- Outputs: **download `.ipynb`**, **preview** final Python, optional **graph stats** (formula count, cycles).
- Secrets: `GEMINI_API_KEY` via Streamlit secrets.
- Show **ingest + graph summary before LLM** (save cost, set expectations).

## Repository structure (monorepo-friendly)

Align with your layout; adjust names to match repo `excel2python` if you keep a flat root.

```text
excel2python/
├── apps/
│   └── streamlit_app/          # Streamlit entry, UI only
├── agents/
│   ├── orchestrator/          # LangGraph graph + state
│   ├── formula/               # Prompts, schemas, Gemini clients
│   ├── codegen/
│   └── validation/
├── core/
│   ├── ingest/                # openpyxl → IR (sheet parser)
│   ├── graph/                 # networkx, ref parse
│   ├── models/                # Pydantic IR
│   └── notebook/             # nbformat assembly
├── tests/
│   └── fixtures/
├── notebooks_output/          # optional default download dir for dev
├── pyproject.toml
├── uv.lock                    # committed; reproducible installs
└── .python-version            # pin Python for uv + tooling
```

If you prefer a smaller initial tree, collapse `core/*` into `src/` until the second agent prompts stabilize.

## Dependency management (uv)

- Use **[uv](https://docs.astral.sh/uv/)** as the single workflow: `**pyproject.toml`** defines the project and runtime deps; `**uv.lock`** is committed for reproducible installs.
- Pin a **Python version** with `.python-version` (and optionally `requires-python` in `pyproject.toml`) so local dev and CI match.
- **Day-to-day:** `uv sync` to install from the lockfile; `uv run streamlit run ...` (and `uv run pytest`) so the app and tests use the project environment without manual venv activation.
- **Dev / test extras:** use **dependency groups** (e.g. `dev` with `pytest`, `ruff`) and `uv sync --group dev`; avoid a separate `requirements.txt` unless you need one for a host that cannot run uv.
- **CI:** `uv sync --frozen` then `uv run pytest` (fail if `pyproject.toml` and `uv.lock` drift).

## Key technical challenges (explicit)

1. **Excel complexity:** nested `IF`, `SUMIFS`, `VLOOKUP`/`XLOOKUP`, array behavior — handle incrementally with an **allowlist** and explicit `TODO: unsupported FN`.
2. **Absolute vs relative refs:** normalize in IR so Python uses **stable** names per generation policy.
3. **Cross-sheet references:** namespace in Python (`sheets["Sheet2"]` or attribute-safe slug `sheet2_…`).
4. **Circular references:** detect via SCC; emit warning + iterative placeholder or require user simplification.
5. **Performance:** large books → batch by graph layer; cap cells/request; stream progress in UI.

## Phased MVP (merged roadmap)

**Phase 1 — MVP path**

- Single sheet (optional: export **.py** first for debugging; ship **.ipynb** as primary user deliverable per original goal).
- Operators: `+ - * /`, parentheses, simple cell refs.
- Deterministic parser + graph + one Gemini translation pass + notebook builder.

**Phase 2 — Richer logic**

- `IF`, `SUM` (and small set of aggregations); polish codegen/reviewer loop.
- Full dependency-graph-driven ordering in notebook.

**Phase 3 — Workbook-scale**

- Multi-sheet, defined names, lookup family functions; validation engine v2 (snapshot compare).

**Phase 4 — Product hardening**

- Full orchestration polish, telemetry, export options (e.g. `.py` + `.ipynb`), UI for traceability toggles, optional graph visualization.

## What makes the product strong

- **Readable Python**, not a line-per-cell dump.
- **High practical coverage** with honest TODOs for gaps.
- **Correct dependency ordering** (DAG + SCC awareness).
- **Fast iteration**: deterministic layers are cheap; LLM only on formula batches.

## Open product / architecture questions (answer to lock design)


| Question                                   | Why it matters                                                                                                                                                              |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Domain focus (e.g. actuarial pricing)?** | Unlocks domain-specific tests, naming conventions, and golden models.                                                                                                       |
| **pandas-first vs pure functions?**        | Shapes all codegen prompts and IR naming. Default recommendation: **pandas for tables**, scalar **functions** only for isolated actuarial kernels if you need auditability. |
| **Traceability (Excel → Python mapping)?** | Strongly recommended default: markdown table or comments `# Excel: Sheet1!B10`.                                                                                             |


Assumption if you do not decide upfront: **traceability on**, **pandas for grid-shaped workbooks**, domain-agnostic until you add a vertical kit.

## Risks and mitigations

- **Hallucinated semantics:** IR + structured outputs + reviewer pass + unsupported-function policy.
- **Security:** file size limits, no silent execution of generated code — opt-in validation only.
- **API limits:** batching, retries, backoff; cache IR per upload session.

## Success criteria

- Fixture workbook (10–50 formulas, names, cross-sheet): notebook **imports**, runs with clear structure, and **fails loudly** on unsupported features rather than lying.

