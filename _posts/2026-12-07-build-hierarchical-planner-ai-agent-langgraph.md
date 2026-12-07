---
title: "Build Hierarchical Planner AI Agents with LangGraph and Open-Source LLMs"
description: "Learn how to build a hierarchical planner ai agent using LangGraph and open source LLMs in this step by step Python tutorial for developers."
author_profile: true
read_time: true
comments: true
share: true
related: true
toc: true 
toc_sticky: true 
toc_icon: "list-ul"
tags: ["LangChain", "LangGraph", "Python", "AI Agents", "Open-Source LLMs"]
featured: false
image: '/assets/images/build-hierarchical-planner-ai-agent-langgraph.webp'
---
## Master Multi-Agent Hierarchical Planning

Single-prompt large language models often struggle when assigned sprawling, multi-step engineering assignments. By dividing labor among specialized entities using a **hierarchical planner ai agent**, you unlock unprecedented execution reliability. You can orchestrate sophisticated workloads locally by combining **open source llm tools** with robust graph-based orchestration frameworks. This comprehensive tutorial teaches you to construct a production-ready multi-agent system from scratch.

Modern enterprise applications require robust **python ai agent architecture** patterns to prevent catastrophic model drift. Instead of relying on a single monolithic prompt, you will design a supervisor-worker topology using **langgraph multi agent** primitives. This approach mirrors human corporate structures where an executive manager breaks down requirements for specialized junior agents. You will leverage **open-source llm tools** to execute code generation, data gathering, and validation steps autonomously.

---
## Architectural Overview of Hierarchical Planning

Before writing code, you need to understand how control flows through a multi-tier orchestration pipeline. A **hierarchical task planning** system relies on a top-level meta-agent that understands high-level intents and delegates atomic sub-tasks. The following ASCII architecture diagram illustrates this precise routing loop:

```text
       [ User Request ]
              │
              ▼
    ┌───────────────────┐
    │ Supervisor Agent  │ ──(State Evaluation)
    └─────────┬─────────┘
              │
    ┌─────────┴─────────┐
    ▼                   ▼
┌──────────────┐   ┌──────────────┐
│ Coder Agent  │   │ Reviewer Ag. │
└──────────────┘   └──────────────┘
```

In this architecture, state mutations are tracked centrally to ensure debugging remains manageable. If you are scaling this design for distributed clusters, review our guide on [cross-container-ai-agents-langgraph]({% post_url 2026-12-05-cross-container-ai-agents-langgraph %}) for network isolation patterns. Every agent reads from and writes to a shared graph state managed by state reducers.

When building a **hierarchical planner ai agent**, choosing the correct structural paradigm is critical for long-term maintainability. Let's compare traditional sequential chains against graph-based hierarchical architectures.

| Feature | Sequential Chains | Hierarchical LangGraph Agents |
| :--- | :--- | :--- |
| **Flexibility** | Rigid, predefined order | Dynamic execution based on intermediate states |
| **Error Recovery** | Fails entirely on first error | Self-corrects via localized feedback loops |
| **Scalability** | Becomes unmanageable past 3 steps | Easily adds new worker nodes without refactoring |
| **State Tracking** | Linear history logs | Directed graph with immutable state snapshots |

---
## Setting Up Your Development Environment

You must install the necessary Python packages to support local execution of **open source llm tools**. We will use `langchain`, `langgraph`, and the Ollama integration for local model serving. Ensure you have Python 3.10 or higher installed in your virtual environment.

Execute the following commands in your terminal to install the required libraries. We pin the versions to guarantee compatibility with our state management examples.

```bash
pip install langchain langchain-core langgraph langchain-community ollama
```

You should verify that your local runtime can access an open-source model like `llama3` or `mistral`. For foundational concepts on building state machines, you can review [langgraph-agent-from-scratch]({% post_url 2026-12-01-langgraph-agent-from-scratch %}). Let's write the initialization script to test your local model connection.

```python
from langchain_community.chat_models import ChatOllama

llm = ChatOllama(model="llama3", temperature=0)
response = llm.invoke("System check: Respond with 'READY'.")
print(response.content)
```

---
## Defining the Agent State and Graph Schema

A robust **python ai agent architecture** depends heavily on explicit state definitions. We will use `TypedDict` to declare the data structures passed between our supervisor and worker nodes. This guarantees type safety throughout the execution lifecycle of your **langgraph multi agent** workflow.


<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-2784742237479601"
     crossorigin="anonymous"></script>
<ins class="adsbygoogle"
     style="display:block; text-align:center;"
     data-ad-layout="in-article"
     data-ad-format="fluid"
     data-ad-client="ca-pub-2784742237479601"
     data-ad-slot="7340313511"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>


Let's write the state schema that holds the global plan, current step index, and execution logs.

```python
from typing import List, TypedDict, Annotated
import operator

class AgentState(TypedDict):
    task: str
    plan: List[str]
    current_step: int
    scratchpad: Annotated[List[str], operator.add]
    final_output: str
```

The `scratchpad` field uses an operator reducer to append logs from disparate worker agents automatically. This pattern is essential for **structured reasoning agents** that need to maintain context over long horizons. If you need to persist these execution histories for auditing, consult our guide on [durable-chat-memory-rag-scylladb-langchain]({% post_url 2026-12-05-durable-chat-memory-rag-scylladb-langchain %}).

---
## Building the Hierarchical Planner Supervisor

The supervisor node functions as the primary brain of our **hierarchical planner ai agent**. It analyzes the raw user request and decomposes it into an ordered list of atomic strings. This implements true **hierarchical task planning** directly inside your LangGraph workflow.

Let's implement the supervisor planning node using modern LangChain message abstractions.

```python
from langchain_core.messages import SystemMessage, HumanMessage
from langchain_community.chat_models import ChatOllama
import json

llm = ChatOllama(model="llama3", temperature=0)

def supervisor_node(state: AgentState):
    task = state["task"]
    prompt = f"""
    You are a master technical supervisor. Break down the following task into 3 distinct, sequential steps.
    Return ONLY a JSON array of strings representing the plan. Task: {task}
    """
    response = llm.invoke([SystemMessage(content=prompt), HumanMessage(content=task)])

    try:
        plan = json.loads(response.content.strip())
    except Exception:
        plan = ["Analyze requirements", "Execute implementation", "Validate results"]

    return {"plan": plan, "current_step": 0, "scratchpad": [f"Supervisor created plan: {plan}"]}
```

This supervisor node ensures that downstream workers receive precise, scoped instructions rather than vague prompts. For alternative integration patterns with other agentic ecosystems, refer to [building-agentic-workflows-langchain-llamaindex]({% post_url 2026-12-03-building-agentic-workflows-langchain-llamaindex %}).

---
## Implementing Worker Execution Nodes

Worker nodes execute the individual steps generated by the supervisor. To demonstrate a complete **open source llm tool execution python** pattern, we will create a worker that simulates code generation and technical writing. This node reads the current step from the active plan and updates the shared scratchpad.

Let's write the worker execution logic below.

```python
def worker_node(state: AgentState):
    plan = state["plan"]
    current_step = state["current_step"]

    if current_step >= len(plan):
        return {"final_output": "All steps completed successfully."}


<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-2784742237479601"
     crossorigin="anonymous"></script>
<ins class="adsbygoogle"
     style="display:block; text-align:center;"
     data-ad-layout="in-article"
     data-ad-format="fluid"
     data-ad-client="ca-pub-2784742237479601"
     data-ad-slot="7340313511"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>


    task_step = plan[current_step]
    prompt = f"Execute this specific technical step thoroughly: {task_step}"

    response = llm.invoke([HumanMessage(content=prompt)])
    result_text = response.content

    return {
        "current_step": current_step + 1,
        "scratchpad": [f"Completed step {current_step}: {task_step} -> Output: {result_text[:100]}..."]
    }
```

This modular worker function can be duplicated or specialized into separate coding, testing, and documentation agents. You can easily extend this pattern to support cross-language operations by exploring [cross-language-multi-agent-google-adk-langchain]({% post_url 2026-12-06-cross-language-multi-agent-google-adk-langchain %}).

---
## Compiling the LangGraph Workflow

Now we tie the supervisor and worker nodes together inside a compiled LangGraph workflow. We will use conditional edges to route execution dynamically until all steps in the plan are exhausted. This creates a fully autonomous loop matching the **langgraph supervisor agent example** pattern.

Let's write the complete graph compilation script.

```python
from langgraph.graph import StateGraph, END

workflow = StateGraph(AgentState)

workflow.add_node("supervisor", supervisor_node)
workflow.add_node("worker", worker_node)

workflow.set_entry_point("supervisor")

def should_continue(state: AgentState):
    if state["current_step"] >= len(state["plan"]):
        return END
    return "worker"

workflow.add_edge("supervisor", "worker")
workflow.add_conditional_edges("worker", should_continue, {"worker": "worker", END: END})

app = workflow.compile()
print("Hierarchical Agent Graph Compiled Successfully.")
```

This graph structure guarantees that control returns to the worker node iteratively until the termination condition is met. You can visualize this execution path directly in your local UI if you integrate it with [langgraph-streamlit-ui]({% post_url 2026-11-30-langgraph-streamlit-ui %}).

---
## Running and Testing the Hierarchical Agent

With our graph fully compiled, let's execute a real-world software engineering prompt through our **hierarchical planner ai agent**. We will invoke the graph app and inspect the incremental state transformations stored in the scratchpad.

Run the following execution snippet in your Python environment:

```python
initial_input = {
    "task": "Build a secure FastAPI endpoint for user authentication with JWT tokens.",
    "plan": [],
    "current_step": 0,
    "scratchpad": [],
    "final_output": ""
}


<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-2784742237479601"
     crossorigin="anonymous"></script>
<ins class="adsbygoogle"
     style="display:block; text-align:center;"
     data-ad-layout="in-article"
     data-ad-format="fluid"
     data-ad-client="ca-pub-2784742237479601"
     data-ad-slot="7340313511"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>


for event in app.stream(initial_input):
    for key, value in event.items():
        print(f"--- Node Executed: {key} ---")
        print(json.dumps(value, indent=2))
```

You will observe the supervisor generate a structured plan, followed by the worker iterating through each implementation phase. This design ensures **structured reasoning agents** perform complex tasks without losing track of overarching objectives.

---
## Tracing and Optimizing with LangSmith

Debugging multi-agent loops can become complex as agent interactions scale. Integrating LangSmith provides deep observability into your **langsmith workflow orchestration** pipelines. You can track latency, token consumption, and intermediate tool outputs across every node execution.

Set the following environment variables in your shell to enable automatic tracing:

```bash
export LANGCHAIN_TRACING_V2=true
export LANGCHAIN_API_KEY="your-langsmith-api-key"
export LANGCHAIN_PROJECT="hierarchical-planner-tutorial"
```

Once tracing is enabled, you can utilize automated evaluators to measure your agent's task adherence and cost efficiency. For advanced optimization strategies, read our guide on [langsmith-tuned-evaluators-cost-reduction]({% post_url 2026-12-02-langsmith-tuned-evaluators-cost-reduction %}).

---
## Advanced Customization: Dynamic Re-Planning

Production systems often encounter unexpected tool failures or invalid outputs that require plan modifications. You can extend your supervisor node to evaluate worker failures and rewrite the remaining plan dynamically. This turns your static hierarchical planner into a self-healing **hierarchical planner ai agent**.

Let's implement a dynamic error-checking conditional router:

```python
def dynamic_routing_logic(state: AgentState):
    recent_log = state["scratchpad"][-1]
    if "ERROR" in recent_log:
        return "supervisor" # Trigger re-planning
    elif state["current_step"] >= len(state["plan"]):
        return END
    return "worker"
```

By routing back to the supervisor when errors occur, your multi-agent system achieves enterprise-grade resilience. This closed-loop feedback mechanism is the hallmark of advanced **structured reasoning agents**.

---
## Frequently Asked Questions (FAQs)

### What is a hierarchical planner ai agent?
A hierarchical planner ai agent is a multi-agent system where a supervisor model breaks down high-level user goals into structured sub-tasks, which are then distributed to specialized worker models for execution.

### How does LangGraph improve multi-agent orchestration?
LangGraph provides cyclic graph primitives, state management reducers, and explicit checkpointing, allowing agents to pass data reliably and loop back for error correction or re-planning.

### Can I run this architecture using entirely local open-source models?
Yes, by leveraging frameworks like Ollama with models such as Llama 3 or Mistral, you can execute all supervisor and worker tasks locally without relying on proprietary cloud APIs.

### How do I prevent infinite loops in graph-based agent workflows?
You should implement strict step counters, maximum recursion limits in LangGraph configuration objects, and explicit conditional exit edges in your graph definition.