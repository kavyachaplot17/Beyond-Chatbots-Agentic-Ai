# Beyond Chatbots: Understanding the Architecture and Working Principles of Agentic AI Systems

![Research](https://img.shields.io/badge/Type-Technical%20Review-blue)
![Domain](https://img.shields.io/badge/Domain-Agentic%20AI-purple)
[![Zenodo](https://img.shields.io/badge/Publication-Zenodo-green)](https://zenodo.org/records/24900681)

A literature-based technical review of the evolution from conventional conversational chatbots to goal-directed Agentic AI systems, examining their architecture, execution workflows, collaboration mechanisms, evaluation benchmarks and limitations.

## Publication

- [Read the full research paper on Zenodo](https://zenodo.org/records/24900681)
- **Research type:** Structured narrative and thematic literature review
- **References reviewed:** 24
- **Scope:** LLM-based Agentic AI systems

## Authors

- Kavya Chaplot
- Mohit Sharma
- Girraj Khandelwal

Department of Computer Science and Engineering,  
JECRC University, Jaipur, India.

## Abstract

This review examines how Large Language Models (LLMs) operate within bounded, goal-directed agentic systems. It synthesizes literature on reasoning, planning, memory, tool integration, environmental observation, reflection and human oversight.

The paper compares conventional chatbots, tool-using pipelines, single-agent systems and multi-agent architectures, while discussing interactive evaluation benchmarks, practical applications, reliability constraints and security risks.

## Evolution of AI Systems

![Evolution from chatbots to agentic systems](figures/ai-evolution.png)

## Agentic AI Architecture

![General architecture of an Agentic AI system](figures/agentic-ai-architecture.png)

The reference architecture identifies ten interacting components:

1. LLM reasoning engine
2. Task planning and decomposition
3. Memory management
4. Working context
5. Tool selection and calling
6. External API integration and tool routing
7. Action execution
8. Environment observation
9. Feedback and reflection
10. Policy enforcement and human-in-the-loop oversight

## Execution Workflow

![Nine-step execution cycle](figures/nine-step-execution-cycle.png)

The review describes a bounded execution cycle from goal reception and context retrieval through planning, tool validation, execution, observation, evaluation and replanning, ending in completion or human escalation.

## Research Coverage

### Architecture and Reasoning

- Rule-based chatbots and conversational LLMs
- Retrieval-Augmented Generation (RAG)
- ReAct and Tree of Thoughts
- Reflexion and iterative feedback
- Episodic, semantic and procedural memory

### Tools and Multi-Agent Systems

- Toolformer and Gorilla
- AutoGen, MetaGPT and ChatDev
- Tool routing and validated execution
- Human-in-the-loop oversight

### Evaluation and Reliability

- AgentBench
- SWE-bench
- WebArena
- Agent Security Bench
- Error propagation, context limitations and cost

## Architecture Comparison

![Single-agent and multi-agent architectures](figures/single-vs-multi-agent.png)

The paper compares centralized single-agent orchestration with role-based multi-agent collaboration, including differences in state management, coordination, latency and failure modes.

## Research Methodology

This work is a structured narrative and thematic literature review of 24 selected sources spanning 2020–2026. It does not claim new experimental results or original benchmark runs. Benchmark figures are attributed to the reviewed literature.

## Future Research Directions

- Neuro-symbolic integration and reliable autonomy
- Memory governance and provenance
- Multi-agent standardization
- Safer tool execution
- Calibrated human-agent collaboration
- Unified evaluation of success, cost and robustness

## Repository Structure

```text
Beyond-Chatbots-Agentic-Ai/
├── README.md
├── CITATION.cff
├── figures/
│   ├── ai-evolution.png
│   ├── agentic-ai-architecture.png
│   ├── nine-step-execution-cycle.png
│   └── single-vs-multi-agent.png
└── paper/
    └── publication.md
```

## Citation

If you reference this work, please cite the paper using the citation information on its [Zenodo record](https://zenodo.org/records/24900681).

## Contact

For research discussions, please reach out through the authors' academic affiliations or GitHub profiles.