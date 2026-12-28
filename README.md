# Multi-Agent AI Purchasing Concierge | Google ADK, A2A & Local LLMs

An Agentic AI application demonstrating task delegation, multi-agent collaboration, and cross-framework interoperability using Google's Agent Development Kit (ADK), the Agent-to-Agent (A2A) protocol, and locally hosted Large Language Models (LLMs).

## Overview

The Multi-Agent AI Purchasing Concierge simulates a food-ordering assistant that coordinates specialized AI agents to handle customer requests.

A central Purchasing Concierge Agent communicates with independent Burger Seller and Pizza Seller agents. Each seller handles its own domain, while the concierge coordinates interactions and returns responses through a unified conversational interface.

## System Architecture

The architecture contains a central orchestrator and two specialized seller agents, built with different agent frameworks and local model-serving tools.

```mermaid
flowchart TD
    U(["User"]) --> UI["Gradio Chat Interface"]
    UI --> PA["Purchasing Concierge Agent<br/>Google ADK + LiteLLM"]
    PA --> AC{"A2A Communication Protocol"}
    AC --> BA["Burger Seller Agent<br/>CrewAI"]
    AC --> PZ["Pizza Seller Agent<br/>LangGraph"]
    BA --> VL["vLLM"]
    PZ --> OL["Ollama"]
    PA --> OL2["Ollama"]
    VL --> BM["Burger Menu & Order Processing"]
    OL --> PM["Pizza Menu & Order Processing"]
    BM --> PA
    PM --> PA
    PA --> R["Response to User"]
    R --> UI
```

### Agent responsibilities

**Purchasing Concierge Agent**
- Built with Google ADK.
- Acts as the central orchestrator.
- Interprets user requests and delegates tasks to specialized agents.
- Communicates with remote agents through A2A.
- Connects to locally served models through LiteLLM.

**Burger Seller Agent**
- Built with CrewAI.
- Handles burger-related requests and order workflows.
- Uses the CrewAI Agent → Task → Crew workflow.
- Uses vLLM for local model serving in the tutorial setup.

**Pizza Seller Agent**
- Built with LangGraph.
- Handles pizza-related requests and order workflows.
- Uses graph-based agent orchestration.
- Uses Ollama for local model serving in the tutorial setup.

## Key features

- Multi-agent orchestration and task delegation.
- Cross-framework interoperability between Google ADK, CrewAI, and LangGraph.
- A2A communication between independently implemented agents.
- Agent discovery using Agent Cards.
- Local LLM integration using Ollama and vLLM.
- LiteLLM integration for model connectivity.
- Tool calling for order-related operations.
- Gradio-based conversational interface.

## Technology stack

| Category | Technologies |
|---|---|
| Programming language | Python |
| Agent orchestration | Google ADK |
| Agent frameworks | CrewAI, LangGraph |
| Agent communication | A2A Protocol |
| Local LLM serving | Ollama, vLLM |
| Model integration | LiteLLM |
| Interface | Gradio |
| GPU platform | AMD Instinct GPUs / AMD ROCm environment |

## Workflow

1. The user submits a request through the Gradio interface.
2. The Purchasing Concierge Agent interprets the request.
3. The concierge identifies the relevant specialized seller agent.
4. The request is delegated through A2A communication.
5. The selected agent processes the request using its framework, model, and available tools.
6. The seller agent returns its result to the concierge.
7. The concierge presents the response to the user.

## Concepts explored

| Concept | What it covers |
|---|---|
| Agentic AI | Goal-oriented AI workflows and task execution |
| Multi-agent systems | Collaboration between specialized agents |
| Google ADK | Building and orchestrating AI agents |
| A2A Protocol | Communication between agents built with different frameworks |
| Agent Cards | Agent identity, skills, and capability discovery |
| Tool calling | Connecting model outputs to executable functions |
| Local LLM serving | Running models through Ollama and vLLM |
| Cross-framework integration | Interoperability across agent frameworks |
| LiteLLM | Connecting applications to different model endpoints |

## Learning outcomes

- Explored Google's Agent Development Kit and agent orchestration.
- Examined A2A communication between independently developed agents.
- Worked with agent discovery concepts and Agent Cards.
- Explored local LLM serving with Ollama and vLLM.
- Examined tool-calling workflows and multi-agent application architecture.
- Explored an AMD GPU-oriented environment for local model serving.

## Future enhancements

- Add more specialized purchasing agents.
- Add persistent order storage and customer order history.
- Add authentication and authorization for agent endpoints.
- Improve communication reliability and error handling.
- Add tracing, observability, and systematic agent evaluation.
- Benchmark inference performance on supported AMD GPU hardware.

## References

- [Google ADK documentation](https://google.github.io/adk-docs/)
- [A2A Protocol](https://a2a-protocol.org/)
- [CrewAI documentation](https://docs.crewai.com/)
- [LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [Ollama](https://ollama.com/)
- [vLLM documentation](https://docs.vllm.ai/)
- [LiteLLM documentation](https://docs.litellm.ai/)
- [Gradio documentation](https://www.gradio.app/docs)

---

**Project category:** Agentic AI · Multi-Agent Systems · Local LLMs

**Attribution and scope:** This repository documents a hands-on implementation and exploration based on the tutorial notebook “Tutorial: Powering Google ADK on AMD Platform and Local LLMs.” Retain the original tutorial's attribution and license notices when redistributing its code or adapting its materials. Clearly identify any independent changes, extensions, and test results. Do not describe tutorial-derived code or architecture as wholly original work.
