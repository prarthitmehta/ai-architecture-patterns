# LLM Types for AI Agents

A model-selection lens for agentic AI systems.

## Diagram

```mermaid
flowchart LR
    A[AI Agent] --> R[Reasoning Models]
    A --> C[Conversational Models]
    A --> M[Multimodal Models]
    A --> E[Embedding Models]
    A --> T[Tool-Use Models]
    A --> S[Small / Domain Models]
    A --> G[Guardrail Models]
    A --> V[Vision / Document Models]
```

## Design Principle

Agentic platforms rarely need one model. They need a model portfolio mapped to reasoning, retrieval, tool execution, guardrails, and interaction design.
