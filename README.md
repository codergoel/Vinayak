# Deep Research Agent

Native Python deep research agent (no LangChain/LangGraph/CrewAI).

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

## Run tests

```bash
python -m unittest discover -s tests -v
```

## Memory store (Task 1.1)

Default database path: `data/research_agent.db`

```python
from deep_research_agent.memory import MemoryStore

store = MemoryStore("data/research_agent.db")
session = store.create_session()
turn = store.create_turn(session["session_id"], user_query="What is RAG?")
store.add_context(turn["turn_id"], url="https://example.com", title="Example")
```

## Typed state schema (Task 1.2)

```python
from deep_research_agent.memory import MemoryStore
from deep_research_agent.state import AgentPhase, AgentState, load_agent_state

store = MemoryStore("data/research_agent.db")
state = load_agent_state(store, session["session_id"])  # typed AgentState
state.advance_to(AgentPhase.PLANNING)
```

## Context window distillation (Task 1.3)

```python
from deep_research_agent.context import ContextBuilder, ContextBuilderConfig

builder = ContextBuilder(
    config=ContextBuilderConfig(max_tokens=8000, reserved_tokens_for_web=4000),
    summarizer=my_llm_summarize_fn,  # optional; extractive fallback by default
)
built = builder.build_from_state(state)
prompt = built.to_prompt_string()
```

## Turn history tracker (Task 1.4)

```python
from deep_research_agent.memory import MemoryStore, TurnHistoryTracker

store = MemoryStore("data/research_agent.db")
session = store.create_session()
tracker = TurnHistoryTracker(store, session["session_id"])

turn_id = tracker.begin("Compare GDP of India and China")
tracker.record_plan({"summary": "Compare growth"}, search_queries=["India GDP", "China GDP"])
tracker.record_url_extraction(
    url="https://example.com/india",
    text_block="India GDP grew by 7%.",
    title="India GDP",
)
tracker.record_snippets([{"url": "https://example.com/india", "snippet": "7%"}])
tracker.finalize_answer("India grew faster per cited sources.")

history = tracker.reconstruct()  # full TurnRecord from SQLite
audit = tracker.to_audit_dict()  # nested audit trail with transaction IDs
```
