# Kochchi Desk: a multi-agent helpdesk, hand-wired in LangGraph

Kochchi Desk is the helpdesk of a made-up Sri Lankan train booking app. It is a teaching project that shows what makes a multi-agent system work: not the model, but the **harness** around it (the loop, context, memory, tools, guardrails and observability).

The notebook is based on the [multi-agent-harness-workshop](https://github.com/machinelearningzuu/multi-agent-harness-workshop) by machinelearningzuu, presented at DevFest Sri Lanka 2026. This repo extends it with a fourth agent, `lost_property_agent`.

> All trains, fares, bookings and lost items are invented for the workshop. They are not a real timetable.

## What it demonstrates

| Part | What it adds |
|------|--------------|
| 1 | One agent, one tool, and the loop between them |
| 2 | A supervisor that hands off to specialist agents |
| 3 | Memory in SQLite (episodic, semantic, procedural) and a human approval before any refund |

### Agents

| Agent | Role | Tools |
|-------|------|-------|
| `supervisor` | Routes requests, answers simple desk-fact questions itself | handoff tools only |
| `bookings_agent` | Booking status, seats, cancellations, refunds | `lookup_booking`, `cancel_booking` |
| `timetable_agent` | Train times, routes, classes, fares | `search_trains` |
| `lost_property_agent` | Items left behind on trains or at stations | `search_lost_property` |

`human_approval` is not an agent. It is a graph node that pauses with `interrupt()` before any cancellation runs.

### Harness pieces

| Piece | Where it lives |
|-------|----------------|
| Loop | `build_single_agent`, `should_continue`; the supervisor runs the same idea over a team with `Command(goto=...)` |
| Context | Each agent's system prompt, plus `bind_tools` with only that agent's tools |
| Memory | `state["messages"]` (working); a SQLite file with `SqliteSaver` by `thread_id` (episodic) and `SqliteStore` with vector search for facts (semantic) and procedures (procedural) |
| Tools | `@tool` functions, run by `execute_tool_calls` |
| Guardrails | `human_approval` with `interrupt()` and `Command(resume=...)` |
| Observability | `watch()` prints every node; optional Langfuse traces |

## Architecture

```
START -> supervisor -> bookings_agent <-> bookings_tools
                   |        |
                   |        +-> human_approval -> bookings_tools (on approve)
                   |
                   +-> timetable_agent <-> timetable_tools
                   |
                   +-> lost_property_agent <-> lost_property_tools
```

## Requirements

- Python 3.11 or newer
- A [Gemini API key](https://aistudio.google.com/apikey)
- Optional: a [Langfuse](https://langfuse.com) account for traces and prompt management

Pinned packages:

```
langgraph==1.2.25
langchain-google-genai==4.5.4
langchain-core==1.8.5
langgraph-checkpoint==4.3.2
langgraph-checkpoint-sqlite==3.2.0
python-dotenv==1.2.4
httpx==0.29.0
langfuse==5.3.0
```

Installing these on Colab prints pip dependency warnings about `langchain` and `google-adk`. They can be ignored.

## Quick start (Google Colab)

1. Open `notebooks/kochchi_desk_workshop.ipynb` in Colab.
2. Click the key icon in the left sidebar and add these secrets, with **Notebook access** switched on:

   | Secret | Required |
   |--------|----------|
   | `GOOGLE_API_KEY` | yes |
   | `LANGFUSE_PUBLIC_KEY` | no |
   | `LANGFUSE_SECRET_KEY` | no |
   | `LANGFUSE_BASE_URL` | no (must match your Langfuse region) |

3. Run the cells from top to bottom with Shift+Enter.

## Quick start (local)

```bash
git clone <your-repo-url>
cd <your-repo-name>
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install langgraph==1.2.25 langchain-google-genai==4.5.4 langchain-core==1.8.5 \
  langgraph-checkpoint==4.3.2 langgraph-checkpoint-sqlite==3.2.0 python-dotenv==1.2.4 \
  httpx==0.29.0 langfuse==5.3.0
```

Create a `.env` file in the project root (it is git-ignored):

```
GOOGLE_API_KEY=your-key-here
# Optional Langfuse traces
LANGFUSE_PUBLIC_KEY=
LANGFUSE_SECRET_KEY=
LANGFUSE_BASE_URL=
```

Then open the notebook in Jupyter or VS Code and run it top to bottom. Never paste keys into notebook cells.

## How it works

**Mock backend.** The tools call a small hosted API with six trains and five bookings. Each notebook sends its own session ID, so your cancellations never affect anyone else. If the API is slow or down, the tools fall back to a local copy of the same data. Set `KOCHCHI_API=""` to stay offline.

**Model fallbacks.** Requests go to `gemini-3.8-flash` and fall through `gemini-3.7-flash`, `gemini-3.6-flash` and `gemini-3.5-flash-lite` if a model is busy or rate limited. Each model gets a 30-second timeout and no retries. Free-tier rate limits can still make some cells slow. If you hit one, wait about 30 seconds and re-run the cell.

**Memory.** Everything lives in one SQLite file, `data/kochchi_memory.db`. It starts from a seeded copy (`kochchi_memory_seed.db`), which the notebook fetches from the upstream workshop repo when it is not present locally. Facts and procedures are embedded with `gemini-embedding-001` and searched by meaning with sqlite-vec. Two read-only views, `long_term_memory` and `episodic_memory`, make the file easy to browse in any SQLite viewer.

**Human approval.** `cancel_booking` never runs directly. The bookings agent routes it to `human_approval`, which calls `interrupt()`. Only an explicit `Command(resume="approve")` lets it through, and anything else counts as a rejection.

**Langfuse prompts.** With Langfuse keys set, each agent prompt is loaded from Langfuse prompt management (label `production`). If a prompt does not exist in your project, the notebook falls back to the text written in the cell and logs a harmless 404 warning. To manage prompts there, create `kochchi-agent`, `kochchi-supervisor`, `kochchi-bookings`, `kochchi-timetable` and `kochchi-lost-property` with the `production` label.

## Example run

```
supervisor          | route -> bookings_agent | calls transfer_to_bookings_agent(...)
bookings_agent      | calls cancel_booking(booking_id='KD1002', ...)
__interrupt__       | PAUSED, waiting for a human: {"question": "Approve this cancellation and refund?", ...}
# KD1002 is still "confirmed" here
human_approval      | (resume with "approve")
bookings_tools      | cancel_booking -> {"status": "cancelled", "refund_lkr": 1500, ...}
bookings_agent      | says "Your booking has been cancelled and a full refund of LKR 1,500 ..."
```

## Extending it

The `lost_property_agent` was added to the original three-agent desk. Adding any new specialist takes six edits:

1. A system prompt and one or more `@tool` functions
2. A `transfer_to_<name>` handoff tool
3. Entries in `HANDOFF_TOOLS`, `HANDOFFS` and `TOOL_OWNERS`
4. The agent node and its tool-runner node
5. The new name in the supervisor's `Command[Literal[...]]` return type
6. The nodes and the tools-to-agent edge in `build_support_desk`

Other ideas:

- Give `timetable_agent` and the supervisor the same memory recall so desk facts are used everywhere
- Add a data agent with a read-only BigQuery tool and a limit on bytes scanned
- Route any new state-changing tool through `human_approval`, the way `cancel_booking` is

## Known quirks

- **Routing is not deterministic.** A question such as "Can I take my bicycle on the train?" may be answered by the supervisor from memory or handed to `timetable_agent`. Only agents that call `recall(...)` can use long-term memory, so give every specialist that needs it the same recall step.
- **Cell order matters.** The lost property cells must run before `build_support_desk()`. After changing any agent or the graph, re-run the cell that builds `memory_desk` in Part 3, otherwise the memory demos use the old graph.
- **Clear outputs before sharing.** Notebook outputs contain Langfuse trace URLs.

## Project structure

```
.
├── notebooks/
│   └── kochchi_desk_workshop.ipynb
├── data/
│   └── kochchi_memory.db          # created at runtime, git-ignored
├── .env                           # your keys, git-ignored
├── .gitignore
└── README.md
```

Adjust this to match your repository.

## Credits

Built on the Kochchi Desk workshop notebook by [machinelearningzuu](https://github.com/machinelearningzuu/multi-agent-harness-workshop), shown at DevFest Sri Lanka 2026 (GDG Sri Lanka).

## License

Add a license of your choice. If you publish derived work, check the license of the upstream workshop repository first.
