# LangMem Fitness Coach (Local Ollama)

A conversational fitness coach that runs entirely on a local Windows machine using [Ollama](https://ollama.com/). The agent retains user goals, preferences, and workout history across chat turns by combining [LangMem](https://langchain-ai.github.io/langmem/) structured extraction with [LangGraph](https://docs.langchain.com/oss/python/langgraph/stores) namespaced storage and a local [ChatOllama](https://docs.langchain.com/oss/python/integrations/chat/ollama) model.

## Overview

This repository demonstrates how to build a personalized AI fitness coach with durable long-term memory without cloud APIs. When a user states goals, schedule constraints, or completed workouts, the system:

1. Extracts structured memories via LangMem and Pydantic schemas.
2. Persists them in per-user, per-category LangGraph store namespaces.
3. Retrieves recent memories when generating coaching advice.
4. Maintains the store through hot-path updates during chat and cold-path deduplication and pruning.

The notebook separates storage, extraction, maintenance, and chat orchestration into documented Python classes so each layer can be studied and extended independently.

## Memory Types in Agent Systems

Long-term memory in conversational agents is often categorized by *what* is stored and *how* it is used. Three types appear frequently in cognitive science and agent architecture literature. Understanding them clarifies both the design of this demo and what you might add in production.

### Semantic memory

**Definition.** Stable facts and preferences about the user or domain—information that remains useful across many future interactions and is not tied to a single moment in time.

**Intuition.** Semantic memory answers: *Who is this user, and what do they generally want or prefer?*

**Fitness examples.**

| Stored fact | Why it is semantic |
|-------------|-------------------|
| "Goal: lose 10 kg" | A standing objective, not a one-off event |
| "Can train only 4 days per week" | A durable schedule constraint |
| "Prefers workouts under 45 minutes" | A preference that should shape many future plans |

**In this project.** `FitnessGoal` and `PersonalGoal` implement semantic memory. They capture outcomes, constraints, and preferences that the coach should treat as background context until the user changes them. LangMem can update or delete these entries when new messages contradict earlier facts (for example, switching from weight loss to muscle gain).

### Episodic memory

**Definition.** Records of specific events—what happened, when (or roughly when), and in what context. Episodic entries are time-bound and accumulate over the user's history.

**Intuition.** Episodic memory answers: *What has this user actually done recently?*

**Fitness examples.**

| Stored event | Why it is episodic |
|--------------|-------------------|
| "Completed a 5 km run yesterday" | A discrete activity at a particular time |
| "Chest and triceps workout today" | A session log, not a permanent trait |
| "Skipped leg day last week due to travel" | A situational occurrence with temporal context |

**In this project.** `PreviousWorkout` implements episodic memory. Each extraction produces a workout record with optional `performed_on` and `context` fields. The coach uses recent episodes to avoid redundant programming (for example, not prescribing another heavy chest day immediately after one was logged) and to track consistency over time.

### Procedural memory

**Definition.** Knowledge of *how* to perform tasks—rules, workflows, tool-use patterns, or coaching heuristics that govern behavior rather than describe the user.

**Intuition.** Procedural memory answers: *How should the agent act in this situation?*

**Fitness examples.**

| Procedure | Role |
|-----------|------|
| "If the user reports pain, recommend consulting a professional before continuing" | Safety policy encoded in the system prompt |
| "Progressive overload: increase load or volume only after consistent completion" | Coaching methodology |
| "Structure a 4-day split as upper / lower / upper / lower when time is limited" | Domain playbook |

**In this project.** Procedural memory is not extracted into the LangGraph store. It lives primarily in the fitness coach system prompt and in LangMem extraction instructions (for example, which schema to use for a given statement). A production system might additionally store procedural knowledge as retrievable documents, few-shot examples, or a separate namespace of coaching rules that the agent searches at runtime.

### How the types work together

```mermaid
flowchart TB
    subgraph input [User message]
        M["I want to lose 10 kg. I ran 5 km yesterday. I only have 30 minutes today."]
    end

    subgraph extract [LangMem extraction]
        S[FitnessGoal — semantic]
        E[PreviousWorkout — episodic]
        P[PersonalGoal — semantic]
    end

    subgraph use [Coach response]
        R["Plan a short run or conditioning session that respects the weight-loss goal and accounts for yesterday's run."]
    end

    subgraph proc [Procedural layer — prompt / rules]
        PR[Safety disclaimers, coaching heuristics]
    end

    M --> extract
    S --> use
    E --> use
    P --> use
    proc --> use
```

| Memory type | This demo | Typical storage |
|-------------|-----------|-----------------|
| Semantic | `FitnessGoal`, `PersonalGoal` | LangGraph namespaces `fitness_goals`, `personal_goals` |
| Episodic | `PreviousWorkout` | LangGraph namespace `previous_workouts` |
| Procedural | System prompt, extraction instructions | Prompts, rule stores, or tool configurations (not persisted as user memories here) |

## What the Demo Shows

- One LangMem manager with three Pydantic schemas mapped to semantic and episodic categories
- Namespaced storage by user and memory category
- Hot-path memory updates during live chat
- Cold-path deduplication and pruning outside the response loop
- Timestamp-based retrieval and ranking of stored memories
- Personalized advice grounded in retrieved context
- User isolation via separate memory namespaces per user ID

## Architecture

```mermaid
flowchart LR
    User --> Chatbot
    Chatbot --> Ollama[ChatOllama / Ollama]
    Chatbot --> Store[FitnessMemoryStore]
    Chatbot --> Extractor[LangMemExtractionService]
    Extractor --> Manager[create_memory_manager]
    Manager --> Ollama
    Extractor --> Store
    Maintenance[ColdPathMemoryMaintenanceService] --> Store
    Store --> InMemoryStore[LangGraph InMemoryStore]
```

| Component | Responsibility |
|-----------|----------------|
| `FitnessCoachChatbot` | Assembles prompts from stored memories; triggers hot-path extraction after each reply |
| `LangMemExtractionService` | Invokes LangMem with `existing` memories; applies upserts and `RemoveDoc` deletions to the store |
| `FitnessMemoryStore` | Typed read/write helpers over LangGraph `InMemoryStore` |
| `ColdPathMemoryMaintenanceService` | Deduplicates and prunes memories per category limit |

## Technologies

| Technology | Role |
|------------|------|
| [LangMem](https://langchain-ai.github.io/langmem/) | Structured memory extraction (insert, update, delete) |
| [LangChain](https://docs.langchain.com/) | Message types and chat model abstractions |
| [langchain-ollama](https://docs.langchain.com/oss/python/integrations/chat/ollama) | Local LLM integration via Ollama |
| [Ollama](https://ollama.com/) | On-device model serving |
| [Pydantic](https://docs.pydantic.dev/) | Memory schemas for validated structured extraction |
| [Jupyter](https://jupyter.org/) | Interactive notebook runtime |

## LangMem Integration

LangMem provides a core memory API that operates independently of storage backends, optional agent-facing memory tools, and a store-integrated manager for automatic persistence and search.

This project uses `create_memory_manager`—extraction only—with a custom persistence layer. That choice supports routing multiple schema types into separate namespaces. It requires two patterns from the [LangMem API reference](https://langchain-ai.github.io/langmem/reference/memory/):

1. Pass `existing` memories on every extraction call so `enable_updates` and `enable_deletes` apply across turns.
2. Preserve LangMem-assigned IDs when writing to the store (`upsert_memory`) and honor `RemoveDoc` results when deleting.

For a single-namespace deployment, `create_memory_store_manager(model, store=store, namespace=...)` handles search, extraction, and persistence in one component. See the [background quickstart](https://langchain-ai.github.io/langmem/background_quickstart/).

LangMem structured extraction depends on tool calling (via Trustcall). The selected Ollama model must report the `tools` capability in `ollama list`.

## LangGraph Storage

LangGraph stores provide cross-thread long-term memory, distinct from per-thread checkpointer state.

`InMemoryStore` is dictionary-backed and suitable for development. Data does not survive process restarts. Production deployments should use persistent backends such as `PostgresStore`, `MongoDBStore`, or `RedisStore`.

Memories are keyed under hierarchical namespaces. This demo uses tuples such as `("users", "user_123", "fitness_goals")`.

Retrieval in the notebook is namespace-scoped listing with timestamp ranking, not embedding-based semantic search. Configuring store embeddings would enable similarity-based recall across large memory corpora.

- Stores documentation: https://docs.langchain.com/oss/python/langgraph/stores
- `InMemoryStore` reference: https://reference.langchain.com/python/langgraph/store/memory/InMemoryStore

## Prerequisites

1. Windows with Python 3.10 or later (or Anaconda)
2. [Ollama](https://ollama.com/download) installed and running
3. A tool-calling model available locally:

   ```powershell
   ollama pull qwen2.5:3b
   ollama list
   ```

## Setup

```powershell
cd langmem-fitness-coach
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Set `MODEL_NAME` in the notebook configuration cell to a model listed by `ollama list`.

## Production Considerations

- Replace `InMemoryStore` with a persistent LangGraph store backend.
- Schedule cold-path maintenance after idle periods or on a fixed interval.
- Add embedding-indexed semantic search when memory volume exceeds simple recency-based retrieval.
- Extend procedural memory via a dedicated rules or playbook store if coaching logic must evolve without prompt edits.
- This demo is not a medical device; the coach prompt includes a disclaimer for pain, injury, and health concerns.

## Repository Layout

```
langmem-fitness-coach/
├── README.md
├── requirements.txt
├── notebook.ipynb
└── .gitignore
```

## License

Provided for educational purposes. Review dependency and model licenses (LangChain, LangGraph, Ollama model weights) before production deployment.
