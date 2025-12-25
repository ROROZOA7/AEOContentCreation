# AEOContentCreation System Architecture

This document provides a comprehensive overview of the AEOContentCreation system architecture, from high-level design to detailed component interactions.

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [System Layers](#system-layers)
3. [Agent Hierarchy](#agent-hierarchy)
4. [Component Architecture](#component-architecture)
5. [Data Flow](#data-flow)
6. [Tool System](#tool-system)
7. [Model Integration](#model-integration)
8. [Memory Management](#memory-management)
9. [Configuration System](#configuration-system)

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         AEOContentCreation Framework                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Application Layer                            │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │    │
│  │  │   main.py    │  │  examples/   │  │  configs/    │        │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                    │                                      │
│                                    ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      Agent Layer                                 │    │
│  │  ┌──────────────────────────────────────────────────────────┐  │    │
│  │  │         Planning Agent (Top-Level Coordinator)          │  │    │
│  │  └──────────────────────────────────────────────────────────┘  │    │
│  │                          │                                      │    │
│  │        ┌─────────────────┼─────────────────┐                  │    │
│  │        ▼                 ▼                 ▼                  │    │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐               │    │
│  │  │  Deep    │    │  Deep    │    │ Browser │               │    │
│  │  │Researcher│    │ Analyzer │    │   Use   │               │    │
│  │  └──────────┘    └──────────┘    └──────────┘               │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                    │                                      │
│                                    ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      Tool Layer                                  │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │    │
│  │  │ Research │  │ Analysis │  │ Browser  │  │  Code    │     │    │
│  │  │  Tools  │  │  Tools   │  │  Tools   │  │Executor  │     │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │    │
│  │  │   MCP    │  │  File    │  │  Media   │  │  Search  │     │    │
│  │  │  Tools  │  │ Readers  │  │Generator │  │  Tools   │     │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                    │                                      │
│                                    ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Model Layer                                    │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │    │
│  │  │  OpenAI  │  │ Anthropic│  │  Google  │  │  Local   │     │    │
│  │  │   API    │  │   API    │  │   API    │  │  vLLM    │     │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                           │
└─────────────────────────────────────────────────────────────────────────┘
```

### Mermaid Diagram: High-Level Architecture

```mermaid
graph TB
    subgraph "Application Layer"
        MAIN[main.py]
        EXAMPLES[examples/]
        CONFIGS[configs/]
    end
    
    subgraph "Agent Layer"
        PLANNING[Planning Agent<br/>Top-Level Coordinator]
        RESEARCHER[Deep Researcher Agent]
        ANALYZER[Deep Analyzer Agent]
        BROWSER[Browser Use Agent]
    end
    
    subgraph "Tool Layer"
        RESEARCH_TOOLS[Research Tools]
        ANALYSIS_TOOLS[Analysis Tools]
        BROWSER_TOOLS[Browser Tools]
        CODE_TOOLS[Code Executor]
        FILE_TOOLS[File Readers]
        MEDIA_TOOLS[Media Generators]
        MCP_TOOLS[MCP Tools]
    end
    
    subgraph "Model Layer"
        OPENAI[OpenAI API]
        ANTHROPIC[Anthropic API]
        GOOGLE[Google API]
        LOCAL[Local vLLM]
    end
    
    MAIN --> PLANNING
    EXAMPLES --> PLANNING
    CONFIGS --> PLANNING
    
    PLANNING --> RESEARCHER
    PLANNING --> ANALYZER
    PLANNING --> BROWSER
    
    RESEARCHER --> RESEARCH_TOOLS
    ANALYZER --> ANALYSIS_TOOLS
    BROWSER --> BROWSER_TOOLS
    
    RESEARCHER --> CODE_TOOLS
    ANALYZER --> CODE_TOOLS
    BROWSER --> CODE_TOOLS
    
    PLANNING --> FILE_TOOLS
    PLANNING --> MEDIA_TOOLS
    PLANNING --> MCP_TOOLS
    
    RESEARCHER --> OPENAI
    RESEARCHER --> ANTHROPIC
    ANALYZER --> ANTHROPIC
    BROWSER --> OPENAI
    PLANNING --> ANTHROPIC
    PLANNING --> GOOGLE
    PLANNING --> LOCAL
    
    style PLANNING fill:#4a90e2,stroke:#2c5aa0,stroke-width:3px,color:#fff
    style RESEARCHER fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style ANALYZER fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style BROWSER fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
```

---

## System Layers

### Layer 1: Application Entry Point
- **Location**: `main.py`
- **Responsibility**: Initializes configuration, logger, models, and creates the agent
- **Key Functions**:
  - Parse command-line arguments
  - Load configuration files
  - Initialize model manager
  - Create agent hierarchy
  - Execute tasks

### Layer 2: Agent Orchestration
- **Location**: `src/agent/`
- **Responsibility**: Manages agent creation, hierarchy, and coordination
- **Key Components**:
  - `create_agent()`: Factory function for agent creation
  - `build_agent()`: Constructs individual agents with tools and models
  - Agent registry system

### Layer 3: Agent Base Classes
- **Location**: `src/base/`
- **Responsibility**: Provides core agent functionality
- **Key Classes**:
  - `AsyncMultiStepAgent`: Base async agent with ReAct framework
  - `GeneralAgent`: General-purpose agent implementation
  - `ToolCallingAgent`: Tool calling capabilities

### Layer 4: Specialized Agents
- **Location**: `src/agent/*_agent/`
- **Responsibility**: Domain-specific agent implementations
- **Agents**:
  - Planning Agent
  - Deep Researcher Agent
  - Deep Analyzer Agent
  - Browser Use Agent
  - General Agent

### Layer 5: Tool System
- **Location**: `src/tools/`
- **Responsibility**: Provides capabilities to agents
- **Tool Types**:
  - Research tools
  - Browser automation
  - Code execution
  - File processing
  - Media generation
  - MCP tools

### Layer 6: Model Abstraction
- **Location**: `src/models/`
- **Responsibility**: Unified interface for LLM providers
- **Supported Providers**:
  - OpenAI (GPT-4.1, etc.)
  - Anthropic (Claude 3.7 Sonnet Thinking)
  - Google (Gemini 2.5 Pro)
  - Local models via vLLM (Qwen 2.5 series)

---

## Agent Hierarchy

### Hierarchical Mode (Default)

```
                    ┌─────────────────────┐
                    │  Planning Agent      │
                    │  (Top-Level)        │
                    │                      │
                    │  - Task Decomposition│
                    │  - Workflow Planning │
                    │  - Agent Coordination│
                    └──────────┬───────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
                ▼              ▼              ▼
        ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
        │ Deep         │ │ Deep         │ │ Browser      │
        │ Researcher   │ │ Analyzer     │ │ Use Agent    │
        │ Agent        │ │ Agent        │ │              │
        │              │ │              │ │              │
        │ Tools:       │ │ Tools:       │ │ Tools:       │
        │ - deep_      │ │ - deep_      │ │ - auto_      │
        │   researcher │ │   analyzer   │ │   browser_   │
        │ - python_    │ │ - python_    │ │   use_tool   │
        │   interpreter│ │   interpreter│ │ - python_    │
        └──────────────┘ └──────────────┘ └──────────────┘
```

### Mermaid Diagram: Agent Hierarchy

```mermaid
graph TD
    subgraph "Hierarchical Mode"
        PA[Planning Agent<br/>Top-Level]
        PA -->|delegates| DRA[Deep Researcher Agent]
        PA -->|delegates| DAA[Deep Analyzer Agent]
        PA -->|delegates| BUA[Browser Use Agent]
        
        DRA -->|uses| RT[Research Tools]
        DRA -->|uses| PY1[Python Interpreter]
        
        DAA -->|uses| AT[Analysis Tools]
        DAA -->|uses| PY2[Python Interpreter]
        
        BUA -->|uses| BT[Browser Tools]
        BUA -->|uses| PY3[Python Interpreter]
    end
    
    subgraph "Single Agent Mode"
        GA[General Agent<br/>Direct Execution]
        GA -->|uses| ALL_TOOLS[All Available Tools]
    end
    
    style PA fill:#4a90e2,stroke:#2c5aa0,stroke-width:3px,color:#fff
    style DRA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style DAA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style BUA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style GA fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
```

### Single Agent Mode

```
┌─────────────────────────────────────┐
│      General Agent                  │
│                                     │
│  - Direct tool execution            │
│  - No sub-agent delegation          │
│  - Simplified workflow              │
└─────────────────────────────────────┘
```

### Understanding the Two Modes

#### Hierarchical Mode (`use_hierarchical_agent=True`)

**Architecture:**
- **Top-Level**: Planning Agent acts as coordinator
- **Sub-Agents**: Specialized agents (Deep Researcher, Deep Analyzer, Browser Use) are created as "managed agents"
- **Delegation**: Planning Agent delegates tasks to appropriate sub-agents
- **Coordination**: Planning Agent synthesizes results from multiple agents

**How it works:**
1. User task → Planning Agent receives task
2. Planning Agent analyzes task and creates plan
3. Planning Agent delegates to specialized agents (e.g., "deep_researcher_agent")
4. Sub-agent executes task and returns results
5. Planning Agent combines results and provides final answer

**Configuration Example:**
```python
use_hierarchical_agent = True

planning_agent_config = dict(
    type="planning_agent",
    tools=["planning_tool"],
    managed_agents=["deep_researcher_agent", "deep_analyzer_agent", "browser_use_agent"]
)
```

**Use Cases:**
- Complex tasks requiring multiple steps
- Tasks needing different specialized capabilities
- Coordination between different agent types
- Multi-faceted research or analysis

**Advantages:**
- Better task decomposition
- Specialized agents for specific domains
- Clear separation of concerns
- Better for complex workflows

---

#### Single Agent Mode (`use_hierarchical_agent=False`)

**Architecture:**
- **Single Agent**: One agent (usually General Agent) handles everything
- **Direct Tools**: Agent has direct access to all tools
- **No Delegation**: No sub-agent coordination needed
- **Flat Structure**: Simpler, more direct execution

**How it works:**
1. User task → General Agent receives task
2. General Agent directly uses tools to solve task
3. General Agent provides answer

**Configuration Example:**
```python
use_hierarchical_agent = False

general_agent_config = dict(
    type="general_agent",
    tools=["python_interpreter_tool", "image_generator_tool", "video_generator_tool"],
    # No managed_agents - direct tool access only
)
```

**Use Cases:**
- Simple, straightforward tasks
- Single-step operations
- Direct tool execution scenarios
- Testing and development
- Tasks that don't need coordination

**Advantages:**
- Simpler architecture
- Faster execution (no delegation overhead)
- Easier to debug
- Lower resource usage

---

### Key Differences Summary

| Aspect | Hierarchical Mode | Single Agent Mode |
|--------|------------------|-------------------|
| **Architecture** | Multi-level with coordinator | Flat, single agent |
| **Agent Types** | Planning Agent + Sub-agents | General Agent only |
| **Task Flow** | Delegate → Execute → Synthesize | Direct execution |
| **Complexity** | Higher (coordination needed) | Lower (direct) |
| **Best For** | Complex, multi-step tasks | Simple, direct tasks |
| **Configuration** | `use_hierarchical_agent=True` | `use_hierarchical_agent=False` |
| **Managed Agents** | Yes (sub-agents) | No |
| **Tool Access** | Through sub-agents | Direct access |

### When to Use Which Mode?

**Use Hierarchical Mode when:**
- Task requires multiple specialized capabilities
- Need to coordinate between different agent types
- Complex multi-step workflows
- Research tasks needing deep analysis
- Tasks requiring verification and synthesis

**Use Single Agent Mode when:**
- Simple, single-step tasks
- Direct tool execution is sufficient
- Testing or development
- Performance is critical (less overhead)
- Task doesn't need agent coordination

### Agent Communication Flow

#### Sequential Execution (Most Common)

```
User Task
    │
    ▼
┌─────────────────────┐
│  Planning Agent     │
│  Step 1: Receives Task│
└──────────┬──────────┘
           │
           │ 1. Decomposes task
           │ 2. Creates plan
           │ 3. Decides which agent to call
           │
           ▼
┌─────────────────────┐
│  Planning Agent     │
│  Step 2: Calls deep_researcher_agent│
└──────────┬──────────┘
           │
           │ execute_tool_call("deep_researcher_agent", {"task": "..."})
           │
           ▼
┌─────────────────────┐
│ Deep Researcher     │
│ Agent.__call__()    │
│  - Wraps task       │
│  - Runs full agent  │
│  - Returns formatted│
│    string report    │
└──────────┬──────────┘
           │
           │ Returns: "Report from deep_researcher_agent: [results]"
           │
           ▼
┌─────────────────────┐
│  Planning Agent     │
│  Step 3: Receives   │
│  observation        │
└──────────┬──────────┘
           │
           │ Continues with next step or synthesizes final answer
```

#### Parallel Execution (Possible but Rare)

Parallel execution **can** happen if the LLM decides to call multiple tools/agents in the **same step**:

```
Planning Agent Step N:
    │
    ├─→ Tool Call 1: deep_researcher_agent
    ├─→ Tool Call 2: deep_analyzer_agent  
    └─→ Tool Call 3: browser_use_agent
    │
    │ All executed via asyncio.gather() in parallel
    │
    ▼
All results collected → Planning Agent continues
```

**Note**: Parallel execution depends on the LLM's decision to call multiple agents simultaneously. Typically, agents are called **sequentially** across different steps.

### How Sub-Agents Execute and Return Responses

#### Execution Flow

1. **Planning Agent calls managed agent**:
   ```python
   # In execute_tool_call()
   tool = available_tools["deep_researcher_agent"]  # Managed agent instance
   result = await tool(**arguments)  # Calls agent.__call__()
   ```

2. **Managed Agent's `__call__()` method** (lines 782-806):
   ```python
   async def __call__(self, task: str, **kwargs):
       # 1. Wrap task with managed agent prompt template
       full_task = populate_template(
           self.prompt_templates["managed_agent"]["task"],
           variables=dict(name=self.name, task=task),
       )
       
       # 2. Run the full agent execution (ReAct loop)
       result = await self.run(full_task, **kwargs)
       
       # 3. Extract output (RunResult.output or result itself)
       if isinstance(result, RunResult):
           report = result.output
       else:
           report = result
       
       # 4. Format with report template
       answer = populate_template(
           self.prompt_templates["managed_agent"]["report"],
           variables=dict(name=self.name, final_answer=report)
       )
       
       # 5. Optionally add summary of work
       if self.provide_run_summary:
           answer += "\n\n<summary_of_work>...</summary_of_work>"
       
       # 6. Return formatted string
       return answer
   ```

3. **Return Value**:
   - **Type**: `str` (formatted string, not RunResult object)
   - **Format**: Includes agent name, final answer, and optional summary
   - **Example**: 
     ```
     "Report from deep_researcher_agent: [research findings]
     
     For more detail, find below a summary of this agent's work:
     <summary_of_work>
     [step-by-step execution details]
     </summary_of_work>"
     ```

4. **Planning Agent receives**:
   - The formatted string becomes an **observation**
   - Planning Agent can use this observation in next steps
   - Planning Agent synthesizes multiple observations into final answer

#### Key Points

- **Sequential by default**: Agents are typically called one at a time across different steps
- **Parallel possible**: If LLM calls multiple agents in same step, they execute in parallel via `asyncio.gather()`
- **Return format**: Managed agents return formatted strings, not raw RunResult objects
- **Full execution**: Each managed agent runs its complete ReAct loop before returning
- **Summary included**: If `provide_run_summary=True`, detailed execution summary is appended
└──────────┬──────────┘
           │
           │ Calls appropriate agent
           │
    ┌──────┴──────┐
    │             │
    ▼             ▼
┌─────────┐  ┌─────────┐
│ Agent 1 │  │ Agent 2 │
│ Executes│  │ Executes│
│ Tools   │  │ Tools   │
└────┬────┘  └────┬────┘
     │            │
     │ Returns    │ Returns
     │ Results    │ Results
     │            │
     └─────┬──────┘
           │
           ▼
┌─────────────────────┐
│  Planning Agent     │
│  (Synthesizes)      │
└──────────┬──────────┘
           │
           ▼
    Final Answer
```

### Mermaid Diagram: Agent Communication Flow

```mermaid
sequenceDiagram
    participant User
    participant PlanningAgent as Planning Agent
    participant PlanningTool as Planning Tool
    participant ResearcherAgent as Deep Researcher Agent
    participant AnalyzerAgent as Deep Analyzer Agent
    participant Tools as Specialized Tools
    
    User->>PlanningAgent: Submit Task
    PlanningAgent->>PlanningAgent: Analyze & Decompose Task
    PlanningAgent->>PlanningTool: Create Execution Plan
    
    PlanningTool->>ResearcherAgent: Delegate Research Sub-task
    ResearcherAgent->>Tools: Execute Research Tools
    Tools-->>ResearcherAgent: Research Results
    ResearcherAgent-->>PlanningAgent: Research Summary
    
    PlanningTool->>AnalyzerAgent: Delegate Analysis Sub-task
    AnalyzerAgent->>Tools: Execute Analysis Tools
    Tools-->>AnalyzerAgent: Analysis Results
    AnalyzerAgent-->>PlanningAgent: Analysis Summary
    
    PlanningAgent->>PlanningAgent: Synthesize Results
    PlanningAgent-->>User: Final Answer
```

---

## Component Architecture

### Agent Component Structure

```
┌─────────────────────────────────────────────────────────────┐
│                      Agent Instance                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Agent Configuration                   │     │
│  │  - name: str                                      │     │
│  │  - description: str                               │     │
│  │  - model_id: str                                  │     │
│  │  - max_steps: int                                 │     │
│  │  - template_path: str                             │     │
│  │  - tools: List[str]                               │     │
│  │  - managed_agents: List[str]                      │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Agent Memory                          │     │
│  │  - system_prompt: str                             │     │
│  │  - user_prompt: str                               │     │
│  │  - conversation_history: List[Message]            │     │
│  │  - state: Dict[str, Any]                          │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Model Interface                       │     │
│  │  - generate()                                     │     │
│  │  - generate_stream()                              │     │
│  │  - get_tool_call()                                │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Tool Registry                        │     │
│  │  - tools: Dict[str, Tool]                        │     │
│  │  - managed_agents: Dict[str, Agent]              │     │
│  │  - mcp_tools: Dict[str, MCPTool]                 │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Tool Component Structure

```
┌─────────────────────────────────────────────────────────────┐
│                      Tool Instance                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Tool Metadata                         │     │
│  │  - name: str                                      │     │
│  │  - description: str                               │     │
│  │  - parameters: Dict[str, Any]                     │     │
│  │  - output_type: str                                │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Tool Implementation                    │     │
│  │  - __call__(*args, **kwargs) -> Any               │     │
│  │  - async execution support                         │     │
│  │  - error handling                                  │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Mermaid Diagram: Agent Component Structure

```mermaid
classDiagram
    class AgentInstance {
        +AgentConfig config
        +AgentMemory memory
        +ModelInterface model
        +ToolRegistry tools
        +run(task) RunResult
        +_step() ActionStep
    }
    
    class AgentConfig {
        +str name
        +str description
        +str model_id
        +int max_steps
        +str template_path
        +List[str] tools
        +List[str] managed_agents
    }
    
    class AgentMemory {
        +str system_prompt
        +str user_prompt
        +List[Message] conversation_history
        +Dict[str, Any] state
        +write_memory_to_messages() List[Message]
    }
    
    class ModelInterface {
        +generate(messages) ChatMessage
        +generate_stream(messages) AsyncGenerator
        +get_tool_call(message) ToolCall
    }
    
    class ToolRegistry {
        +Dict[str, Tool] tools
        +Dict[str, Agent] managed_agents
        +Dict[str, MCPTool] mcp_tools
    }
    
    AgentInstance --> AgentConfig
    AgentInstance --> AgentMemory
    AgentInstance --> ModelInterface
    AgentInstance --> ToolRegistry
    
    note for AgentInstance "Core agent instance\ncombining all components"
    note for AgentMemory "Maintains conversation\nhistory and state"
```

---

## Data Flow

### Task Execution Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    Task Execution Pipeline                       │
└─────────────────────────────────────────────────────────────────┘

1. User Input
   │
   │ "Use deep_researcher_agent to search latest papers on 'AI Agent'"
   │
   ▼
┌─────────────────────┐
│   main.py           │
│   - Parse config    │
│   - Create agent    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Planning Agent     │
│  .run(task)         │
└──────────┬──────────┘
           │
           │ Step 1: Planning
           ▼
┌─────────────────────┐
│  LLM Generation     │
│  - Analyze task     │
│  - Create plan      │
│  - Select agents    │
└──────────┬──────────┘
           │
           │ Tool Call: deep_researcher_agent
           ▼
┌─────────────────────┐
│  Deep Researcher    │
│  Agent              │
│  .run(subtask)      │
└──────────┬──────────┘
           │
           │ Step 1: Research Planning
           ▼
┌─────────────────────┐
│  LLM Generation     │
│  - Plan research    │
│  - Select tools     │
└──────────┬──────────┘
           │
           │ Tool Call: deep_researcher_tool
           ▼
┌─────────────────────┐
│  Deep Researcher    │
│  Tool               │
│  - Web search       │
│  - Information      │
│    synthesis        │
└──────────┬──────────┘
           │
           │ Returns: Research results
           ▼
┌─────────────────────┐
│  Deep Researcher    │
│  Agent              │
│  - Processes results│
│  - Generates summary│
└──────────┬──────────┘
           │
           │ Returns: Summary
           ▼
┌─────────────────────┐
│  Planning Agent     │
│  - Receives summary │
│  - Synthesizes      │
│  - Final answer     │
└──────────┬──────────┘
           │
           ▼
    Final Result
```

### Mermaid Diagram: Task Execution Flow

```mermaid
flowchart TD
    START([User Input<br/>IN: task: str]) --> MAIN[main.py<br/>Parse Config & Create Agent]
    MAIN --> INIT1[Initialize Config<br/>IN: config_path: str<br/>OUT: config: Config]
    INIT1 --> INIT2[Initialize Logger<br/>IN: log_path: str<br/>OUT: logger: AgentLogger]
    INIT2 --> INIT3[Initialize Models<br/>IN: model_configs<br/>OUT: model_manager<br/>registered_models: Dict]
    INIT3 --> INIT4[Create Agent<br/>IN: config, tools, model<br/>OUT: PlanningAgent instance]
    INIT4 --> PA[Planning Agent<br/>.run task<br/>IN: task: str<br/>OUT: RunResult]
    
    PA --> PLAN_CHECK{Planning<br/>Interval?}
    PLAN_CHECK -->|Step 1 or<br/>Interval| PLAN_STEP[Planning Step]
    PLAN_CHECK -->|Continue| ACTION_STEP
    
    PLAN_STEP --> PLAN_LLM1[LLM: Facts Survey<br/>IN: task, context<br/>messages: List of ChatMessage<br/>OUT: ChatMessage<br/>1.1 Facts given in task<br/>1.2 Facts to look up<br/>1.3 Facts to derive]
    PLAN_LLM1 --> PLAN_LLM2[LLM: Create Plan<br/>IN: facts_survey<br/>OUT: ChatMessage<br/>Step-by-step high-level plan<br/>Based on available tools & agents]
    PLAN_LLM2 --> PLAN_SAVE[Save Planning Step<br/>IN: plan_text: str<br/>OUT: PlanningStep<br/>step_number, plan, timing]
    PLAN_SAVE --> ACTION_STEP[Action Step<br/>IN: context from memory<br/>OUT: ActionStep]
    
    ACTION_STEP --> ACTION_LLM[LLM: Generate Action<br/>IN: task, history, tools<br/>messages: List of ChatMessage<br/>OUT: ChatMessage<br/>tool_calls: List of ToolCall<br/>Analyze task & context<br/>Select tool/agent to call]
    ACTION_LLM --> TOOL_DECISION{Tool<br/>Selection}
    
    TOOL_DECISION -->|planning_tool| PLAN_TOOL[Planning Tool<br/>IN: action, plan_id,<br/>title, steps: List of str<br/>OUT: ToolResult<br/>output: plan_dict]
    TOOL_DECISION -->|deep_researcher_agent| DRA[Deep Researcher Agent<br/>.run subtask<br/>IN: task: str<br/>OUT: RunResult]
    TOOL_DECISION -->|browser_use_agent| BUA[Browser Use Agent<br/>IN: task: str<br/>OUT: RunResult]
    TOOL_DECISION -->|deep_analyzer_agent| DAA[Deep Analyzer Agent<br/>IN: task: str<br/>OUT: RunResult]
    TOOL_DECISION -->|final_answer| FINAL_TOOL[Final Answer Tool<br/>IN: answer: str<br/>OUT: ToolResult<br/>is_final_answer: true]
    
    PLAN_TOOL --> OBS1[Observation<br/>IN: ToolResult<br/>output: Any, error: str<br/>OUT: observation: str]
    BUA --> OBS1
    DAA --> OBS1
    
    DRA --> DRA_PLAN_CHECK{Planning<br/>Interval?}
    DRA_PLAN_CHECK -->|Step 1 or<br/>Interval| DRA_PLAN[Deep Researcher<br/>Planning Step]
    DRA_PLAN_CHECK -->|Continue| DRA_ACTION
    
    DRA_PLAN --> DRA_PLAN_LLM[LLM: Plan Research<br/>IN: task, context<br/>messages: List of ChatMessage<br/>OUT: ChatMessage<br/>plan: str<br/>Analyze research task<br/>Create research strategy]
    DRA_PLAN_LLM --> DRA_PLAN_SAVE[Save Planning Step<br/>IN: plan_text: str<br/>OUT: PlanningStep]
    DRA_PLAN_SAVE --> DRA_ACTION[Deep Researcher<br/>Action Step<br/>IN: context<br/>OUT: ActionStep]
    
    DRA_ACTION --> DRA_LLM[LLM: Generate Action<br/>IN: task, history<br/>OUT: ChatMessage<br/>tool_calls: deep_researcher_tool<br/>Select research tool]
    DRA_LLM --> DRT[Deep Researcher Tool<br/>.forward query<br/>IN: query: str<br/>OUT: ToolResult<br/>output: summary: str]
    
    DRT --> OPT_QUERY[Optimize Query<br/>IN: query: str<br/>messages: user prompt<br/>tools: OptimizedQueryTool<br/>OUT: optimized_query: str<br/>filter_year: Optional int]
    OPT_QUERY --> RESEARCH_GRAPH[Research Graph<br/>IN: query, max_depth,<br/>time_limit_seconds<br/>OUT: ResearchContext<br/>query, insights: List,<br/>visited_urls: Set,<br/>current_depth: int]
    
    RESEARCH_GRAPH --> WEB_SEARCH[Web Search<br/>IN: query: str,<br/>filter_year: Optional int<br/>OUT: SearchResponse<br/>results: List of SearchResult<br/>Each: title, url, description,<br/>raw_content: str]
    WEB_SEARCH --> CHECK_RESULTS{Results<br/>Found?}
    CHECK_RESULTS -->|No| DRT_RETURN[Return Empty<br/>OUT: ToolResult<br/>output: empty summary]
    CHECK_RESULTS -->|Yes| EXTRACT_INSIGHTS[Extract Insights<br/>IN: results: List of SearchResult,<br/>query: str<br/>For each result:<br/>messages: EXTRACT_INSIGHTS_PROMPT<br/>tools: ExtractInsightsTool<br/>OUT: List of ResearchInsight<br/>Each: content, source_url,<br/>source_title, relevance_score: float]
    
    EXTRACT_INSIGHTS --> GEN_FOLLOWUPS[Generate Follow-ups<br/>IN: insights: List of ResearchInsight,<br/>current_query, original_query<br/>messages: GENERATE_FOLLOW_UPS_PROMPT<br/>tools: GenerateFollowUpsTool<br/>OUT: List of str<br/>follow_up_queries: max 3]
    GEN_FOLLOWUPS --> CHECK_DEPTH{Depth &<br/>Deadline OK?}
    
    CHECK_DEPTH -->|Yes| RECURSIVE[Recursive Research<br/>IN: follow_up_query: str,<br/>context: ResearchContext<br/>OUT: Updated context<br/>For each follow-up query:<br/>Call _research_graph<br/>recursively]
    RECURSIVE --> WEB_SEARCH
    
    CHECK_DEPTH -->|No| COLLECT_INSIGHTS[Collect All Insights<br/>IN: context.insights<br/>OUT: List of ResearchInsight<br/>Sorted by relevance_score<br/>Limited to max_insights: 20]
    DRT_RETURN --> COLLECT_INSIGHTS
    
    COLLECT_INSIGHTS --> GEN_SUMMARY[Generate Summary<br/>IN: query, insights<br/>OUT: ResearchSummary<br/>output: formatted markdown,<br/>query, insights, visited_urls,<br/>depth_reached]
    GEN_SUMMARY --> DRT_RESULT[Tool Result<br/>IN: ResearchSummary<br/>OUT: ToolResult<br/>output: summary.output: str,<br/>error: None]
    
    DRT_RESULT --> DRA_OBS[Deep Researcher<br/>Observation<br/>IN: ToolResult<br/>OUT: observation: str<br/>Process tool result]
    DRA_OBS --> DRA_CHECK{More<br/>Steps?}
    
    DRA_CHECK -->|Yes| DRA_PLAN_CHECK
    DRA_CHECK -->|No| DRA_SUMMARY[Generate Run Summary<br/>IN: all steps, observations<br/>OUT: run_summary: str<br/>Summarize research findings]
    DRA_SUMMARY --> DRA_RETURN[Return to<br/>Planning Agent<br/>IN: RunResult<br/>messages, final_answer,<br/>run_summary: str]
    
    DRA_RETURN --> OBS1
    FINAL_TOOL --> END([Final Result<br/>OUT: RunResult<br/>final_answer: str,<br/>messages: List,<br/>token_usage, timing])
    
    OBS1 --> PA_CHECK{More<br/>Steps?}
    PA_CHECK -->|Yes| PLAN_CHECK
    PA_CHECK -->|No| PA_SUMMARY[Planning Agent<br/>Synthesize Results<br/>IN: all observations,<br/>agent results<br/>OUT: final_answer: str<br/>Combine all findings]
    PA_SUMMARY --> FINAL_TOOL
    
```

### Deep Research Agent Workflow Diagram

```mermaid
flowchart LR
    %% ===== Legend =====
    LLM([LLM])
    TOOL[[Tool]]
    CONTEXT[Context State]

    %% ===== User & Query =====
    USER((User))
    QUERY[Research Query<br/>Query State]

    USER --> QUERY
    QUERY --> INIT_STAGE

    %% ===== Stage 1: Initialize Research Context =====
    subgraph INIT_STAGE[Stage 1: Initialize Context]
        direction TB
        INIT_CONTEXT[Research Context<br/>Context State<br/>- query: original query<br/>- insights: empty<br/>- visited_urls: empty<br/>- current_depth: 0<br/>- max_depth: 2<br/>- deadline: time_limit]
    end

    INIT_CONTEXT --> OPT_STAGE

    %% ===== Stage 2: Query Optimization =====
    subgraph OPT_STAGE[Stage 2: Query Optimization]
        direction TB
        OPT_LLM[Optimize Query<br/>LLM]
        OPT_TOOL[[OptimizedQueryTool]]
        OPT_LLM --> OPT_TOOL
        OPT_OUT[Optimized Query<br/>Filter Year<br/>Optimized Query State]
        OPT_TOOL --> OPT_OUT
    end

    OPT_OUT --> RESEARCH_STAGE

    %% ===== Stage 3: Research Graph Execution =====
    subgraph RESEARCH_STAGE[Stage 3: Research Graph<br/>Recursive Execution]
        direction TB

        %% ===== Depth Level 1 =====
        subgraph DEPTH1[Depth Level 1]
            direction LR

            %% ===== Web Search =====
            subgraph SEARCH1[Web Search]
                direction TB
                SEARCH_TOOL1[[WebSearcherTool]]
                SEARCH_RESULTS1[Search Results<br/>Results State<br/>- title, url<br/>- description<br/>- raw_content]
                SEARCH_TOOL1 --> SEARCH_RESULTS1
            end

            %% ===== Extract Insights =====
            subgraph INSIGHTS1[Extract Insights]
                direction TB
                INSIGHT_LLM1[Extract Insights<br/>LLM]
                INSIGHT_TOOL1[[ExtractInsightsTool]]
                INSIGHT_RESULTS1[Research Insights<br/>Insights State<br/>- content<br/>- source_url<br/>- relevance_score]
                INSIGHT_LLM1 --> INSIGHT_TOOL1
                INSIGHT_TOOL1 --> INSIGHT_RESULTS1
            end

            %% ===== Generate Follow-ups =====
            subgraph FOLLOWUP1[Generate Follow-ups]
                direction TB
                FOLLOWUP_LLM1[Generate Follow-ups<br/>LLM]
                FOLLOWUP_TOOL1[[GenerateFollowUpsTool]]
                FOLLOWUP_QUERIES1[Follow-up Queries<br/>Queries State<br/>- query 1<br/>- query 2<br/>- query 3]
                FOLLOWUP_LLM1 --> FOLLOWUP_TOOL1
                FOLLOWUP_TOOL1 --> FOLLOWUP_QUERIES1
            end

            SEARCH_RESULTS1 --> INSIGHT_LLM1
            INSIGHT_RESULTS1 --> FOLLOWUP_LLM1
        end

        %% ===== Depth Level 2 =====
        subgraph DEPTH2[Depth Level 2<br/>Recursive Research]
            direction LR

            subgraph SEARCH2[Web Search]
                direction TB
                SEARCH_TOOL2[[WebSearcherTool]]
                SEARCH_RESULTS2[Search Results<br/>Results State]
                SEARCH_TOOL2 --> SEARCH_RESULTS2
            end

            subgraph INSIGHTS2[Extract Insights]
                direction TB
                INSIGHT_LLM2[Extract Insights<br/>LLM]
                INSIGHT_TOOL2[[ExtractInsightsTool]]
                INSIGHT_RESULTS2[Research Insights<br/>Insights State]
                INSIGHT_LLM2 --> INSIGHT_TOOL2
                INSIGHT_TOOL2 --> INSIGHT_RESULTS2
            end

            SEARCH_RESULTS2 --> INSIGHT_LLM2
        end
    end

    %% ===== Connections: Stage 2 -> Stage 3 =====
    OPT_OUT -.-> SEARCH_TOOL1

    %% ===== Connections: Depth 1 -> Depth 2 =====
    FOLLOWUP_QUERIES1 -.-> SEARCH_TOOL2

    %% ===== Stage 4: Create Research Summary =====
    subgraph SUMMARY_STAGE[Stage 4: Create Research Summary]
        direction TB
        CREATE_SUMMARY[Create ResearchSummary<br/>From context.insights<br/>Sort by relevance_score DESC<br/>Limit to max_insights: 20<br/>Auto-format via populate_output validator]
        FORMATTED_OUTPUT[Formatted Markdown<br/>Summary State<br/>- Key Findings: relevance >= 0.8<br/>- Additional Info: 0.5-0.8<br/>- Supplementary: < 0.5<br/>- Sources count & Depth reached]
        CREATE_SUMMARY --> FORMATTED_OUTPUT
    end

    INSIGHT_RESULTS1 --> CREATE_SUMMARY
    INSIGHT_RESULTS2 --> CREATE_SUMMARY

    %% ===== Stage 5: Generate Final Summary =====
    subgraph FINAL_SUMMARY_STAGE[Stage 5: Final Summary Enhancement]
        direction TB
        SUMMARY_LLM[Generate Summary<br/>LLM<br/>Model: gpt-4o-search-preview<br/>Input: original query + formatted markdown]
        FINAL_SUMMARY[Enhanced Summary<br/>Final Summary State<br/>reference.output + LLM content<br/>Concatenated output]
        SUMMARY_LLM --> FINAL_SUMMARY
    end

    FORMATTED_OUTPUT --> SUMMARY_LLM

    %% ===== Final Output =====
    RESULT[Tool Result<br/>Final Result State<br/>output: summary string]
    FINAL_SUMMARY --> RESULT

    %% ===== Feedback Loop =====
    RESULT -.-> USER

    %% ===== Styling =====
    style LLM fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style TOOL fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style CONTEXT fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style USER fill:#c8e6c9,stroke:#1b5e20,stroke-width:3px
    style RESULT fill:#ffcdd2,stroke:#b71c1c,stroke-width:3px
    style OPT_STAGE fill:#e3f2fd,stroke:#0277bd,stroke-width:2px
    style RESEARCH_STAGE fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    style COLLECT_STAGE fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style SUMMARY_STAGE fill:#fce4ec,stroke:#880e4f,stroke-width:2px
```

### ReAct Loop (Reasoning-Acting Loop)

```
┌─────────────────────────────────────────────────────────────┐
│                    ReAct Execution Loop                       │
└─────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │  Start Task     │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  Think: LLM     │◄────┐
    │  generates      │     │
    │  reasoning      │     │
    └────────┬────────┘     │
             │              │
             ▼              │
    ┌─────────────────┐     │
    │  Act: Tool Call │     │
    │  or Agent Call  │     │
    └────────┬────────┘     │
             │              │
             ▼              │
    ┌─────────────────┐     │
    │  Observe:       │     │
    │  Tool/Agent     │     │
    │  Result         │     │
    └────────┬────────┘     │
             │              │
             │  Not Final?  │
             │  Yes ────────┘
             │  No
             ▼
    ┌─────────────────┐
    │  Final Answer   │
    └─────────────────┘
```

### Mermaid Diagram: ReAct Loop

```mermaid
flowchart TD
    START([Start Task]) --> THINK[Think: LLM generates reasoning]
    THINK --> ACT[Act: Tool Call or Agent Call]
    ACT --> OBSERVE[Observe: Tool/Agent Result]
    OBSERVE --> CHECK{Is Final Answer?}
    CHECK -->|No| THINK
    CHECK -->|Yes| FINAL([Final Answer])
    
    style START fill:#90EE90
    style FINAL fill:#FFB6C1
    style THINK fill:#FFE4B5
    style ACT fill:#E6E6FA
    style OBSERVE fill:#B0E0E6
```

---

## Tool System

### Tool Categories

```
┌─────────────────────────────────────────────────────────────┐
│                      Tool Categories                          │
└─────────────────────────────────────────────────────────────┘

1. Research Tools
   ├── deep_researcher_tool
   ├── web_searcher
   ├── archive_searcher
   └── oai_deep_research

2. Analysis Tools
   ├── deep_analyzer_tool
   └── planning_tool

3. Browser Tools
   ├── auto_browser_use_tool
   ├── custom_browser
   └── web_fetcher

4. Code Execution
   └── python_interpreter_tool (sandboxed)

5. File Processing
   ├── file_reader
   └── markdown converters

6. Media Generation
   ├── image_generator (Imagen)
   └── video_generator (Veo3)

7. MCP Tools
   ├── Local MCP tools
   └── Remote MCP tools

8. Search Engines
   ├── google_search
   ├── bing_search
   ├── ddg_search
   ├── baidu_search
   └── firecrawl_search
```

### Tool Registration System

```
┌─────────────────────────────────────────────────────────────┐
│                  Tool Registry Flow                          │
└─────────────────────────────────────────────────────────────┘

Tool Definition
    │
    │ @TOOL.register_module(name="tool_name")
    │ class MyTool(AsyncTool):
    │     ...
    │
    ▼
┌─────────────────────┐
│  Registry System    │
│  (src/registry.py)  │
│                     │
│  TOOL = Registry()  │
└──────────┬──────────┘
           │
           │ Registration
           ▼
┌─────────────────────┐
│  Tool Available     │
│  in Registry        │
└──────────┬──────────┘
           │
           │ Agent requests tool
           ▼
┌─────────────────────┐
│  build_agent()      │
│  - Loads tools      │
│  - Instantiates     │
└──────────┬──────────┘
           │
           │ Tool attached to agent
           ▼
┌─────────────────────┐
│  Agent.tools        │
│  Dict[str, Tool]    │
└─────────────────────┘
```

---

## Model Integration

### Model Abstraction Layer

```
┌─────────────────────────────────────────────────────────────┐
│                    Model Integration                          │
└─────────────────────────────────────────────────────────────┘

                    ┌──────────────┐
                    │   Agent      │
                    │  (Uses Model)│
                    └──────┬───────┘
                           │
                           │ Unified Interface
                           ▼
                ┌──────────────────────┐
                │   Model Interface   │
                │   (src/models/)     │
                │                     │
                │  - generate()      │
                │  - generate_stream()│
                │  - get_tool_call() │
                └──────┬──────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ OpenAI LLM  │ │ Anthropic   │ │ Google LLM  │
│             │ │ LLM         │ │             │
│ - GPT-4.1   │ │ - Claude    │ │ - Gemini    │
│ - GPT-4o    │ │   3.7 Sonnet │ │   2.5 Pro   │
└─────────────┘ └─────────────┘ └─────────────┘
        │              │              │
        └──────────────┼──────────────┘
                       │
                       ▼
                ┌──────────────┐
                │  Local LLM  │
                │  (via vLLM)  │
                │              │
                │  - Qwen 2.5  │
                │    7B/14B/   │
                │    32B       │
                └──────────────┘
```

### Mermaid Diagram: Model Integration

```mermaid
graph TB
    AGENT[Agent<br/>Uses Model]
    
    AGENT -->|Unified Interface| MODEL_IFACE[Model Interface<br/>src/models/<br/><br/>- generate<br/>- generate_stream<br/>- get_tool_call]
    
    MODEL_IFACE --> OPENAI[OpenAI LLM<br/>GPT-4.1<br/>GPT-4o]
    MODEL_IFACE --> ANTHROPIC[Anthropic LLM<br/>Claude 3.7 Sonnet<br/>Claude 3.5 Sonnet]
    MODEL_IFACE --> GOOGLE[Google LLM<br/>Gemini 2.5 Pro<br/>Gemini 1.5 Pro]
    MODEL_IFACE --> LOCAL[Local LLM<br/>via vLLM<br/><br/>Qwen 2.5<br/>7B/14B/32B]
    
    style AGENT fill:#4a90e2,stroke:#2c5aa0,stroke-width:2px,color:#fff
    style MODEL_IFACE fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style OPENAI fill:#50c878,stroke:#3a9d5f,stroke-width:2px
    style ANTHROPIC fill:#50c878,stroke:#3a9d5f,stroke-width:2px
    style GOOGLE fill:#50c878,stroke:#3a9d5f,stroke-width:2px
    style LOCAL fill:#50c878,stroke:#3a9d5f,stroke-width:2px
```

### Model Manager

```
┌─────────────────────────────────────────────────────────────┐
│                    Model Manager                             │
└─────────────────────────────────────────────────────────────┘

ModelManager (Singleton)
    │
    ├── init_models()
    │   │
    │   ├── Load from config
    │   ├── Initialize providers
    │   └── Register models
    │
    └── registed_models: Dict[str, Model]
        │
        ├── "gpt-4.1" → OpenAILLM
        ├── "claude-3.7-sonnet-thinking" → AnthropicLLM
        ├── "gemini-2.5-pro" → GoogleLLM
        └── "qwen2.5-7b-instruct" → LocalLLM (vLLM)
```

### Mermaid Diagram: Model Manager

```mermaid
flowchart TD
    MM[ModelManager<br/>Singleton]
    MM --> INIT[init_models]
    INIT --> LOAD[Load from config]
    INIT --> PROVIDERS[Initialize providers]
    INIT --> REGISTER[Register models]
    
    MM --> REGISTRY[registed_models<br/>Dict[str, Model]]
    
    REGISTRY --> GPT[gpt-4.1<br/>→ OpenAILLM]
    REGISTRY --> CLAUDE[claude-3.7-sonnet-thinking<br/>→ AnthropicLLM]
    REGISTRY --> GEMINI[gemini-2.5-pro<br/>→ GoogleLLM]
    REGISTRY --> QWEN[qwen2.5-7b-instruct<br/>→ LocalLLM vLLM]
    
    style MM fill:#4a90e2,stroke:#2c5aa0,stroke-width:3px,color:#fff
    style REGISTRY fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
```

---

## Memory Management

### Agent Memory Structure

```
┌─────────────────────────────────────────────────────────────┐
│                    Agent Memory                               │
└─────────────────────────────────────────────────────────────┘

AgentMemory
    │
    ├── system_prompt: str
    │   └── Agent instructions and capabilities
    │
    ├── user_prompt: str
    │   └── User context and preferences
    │
    ├── conversation_history: List[Message]
    │   ├── SystemPromptStep
    │   ├── UserPromptStep
    │   ├── TaskStep
    │   ├── PlanningStep
    │   ├── ActionStep
    │   │   ├── model_input_messages
    │   │   ├── model_output_message
    │   │   ├── tool_calls
    │   │   └── observations
    │   └── FinalAnswerStep
    │
    └── state: Dict[str, Any]
        └── Key-value storage for intermediate results
            - Can store: str, AgentImage, AgentAudio, etc.
```

### Mermaid Diagram: Agent Memory Structure

```mermaid
classDiagram
    class AgentMemory {
        +str system_prompt
        +str user_prompt
        +List[Message] conversation_history
        +Dict[str, Any] state
        +write_memory_to_messages() List[Message]
    }
    
    class Message {
        <<abstract>>
    }
    
    class SystemPromptStep {
        +str content
    }
    
    class UserPromptStep {
        +str content
    }
    
    class TaskStep {
        +str task
    }
    
    class PlanningStep {
        +str plan
    }
    
    class ActionStep {
        +List[Message] model_input_messages
        +ChatMessage model_output_message
        +List[ToolCall] tool_calls
        +str observations
    }
    
    class FinalAnswerStep {
        +str answer
    }
    
    AgentMemory --> Message
    Message <|-- SystemPromptStep
    Message <|-- UserPromptStep
    Message <|-- TaskStep
    Message <|-- PlanningStep
    Message <|-- ActionStep
    Message <|-- FinalAnswerStep
    
    note for AgentMemory "Maintains conversation\nhistory and agent state"
    note for ActionStep "Created in each\nReAct loop iteration"
```

### Memory Flow During Execution

```
┌─────────────────────────────────────────────────────────────┐
│              Memory Updates During Execution                 │
└─────────────────────────────────────────────────────────────┘

1. Initialization
   │
   ├── SystemPromptStep added
   ├── UserPromptStep added
   └── TaskStep added
   
2. Each ReAct Loop Iteration
   │
   ├── ActionStep created
   │   ├── model_input_messages: Previous conversation
   │   ├── model_output_message: LLM response
   │   ├── tool_calls: List of tool invocations
   │   └── observations: Tool execution results
   │
   └── State updated with tool outputs
   
3. Final Answer
   │
   └── FinalAnswerStep added with result
```

### Mermaid Diagram: Memory Flow During Execution

```mermaid
flowchart TD
    START([Agent Initialization]) --> INIT[Add Initial Steps]
    INIT --> SYS[SystemPromptStep]
    INIT --> USER[UserPromptStep]
    INIT --> TASK[TaskStep]
    
    TASK --> LOOP[ReAct Loop Iteration]
    
    LOOP --> ACTION[Create ActionStep]
    ACTION --> INPUT[model_input_messages<br/>Previous conversation]
    ACTION --> OUTPUT[model_output_message<br/>LLM response]
    ACTION --> TOOLS[tool_calls<br/>Tool invocations]
    ACTION --> OBS[observations<br/>Tool results]
    
    OBS --> STATE[Update State<br/>Store intermediate results]
    
    STATE --> CHECK{Is Final?}
    CHECK -->|No| LOOP
    CHECK -->|Yes| FINAL[Add FinalAnswerStep]
    
    FINAL --> END([Execution Complete])
    
    style START fill:#90EE90
    style END fill:#FFB6C1
    style ACTION fill:#FFE4B5
    style STATE fill:#E6E6FA
```

---

## Configuration System

### Configuration Hierarchy

```
┌─────────────────────────────────────────────────────────────┐
│                  Configuration Structure                      │
└─────────────────────────────────────────────────────────────┘

configs/
├── base.py                    # Base configuration
│   ├── Model settings
│   ├── Tool settings
│   └── Common parameters
│
├── config_main.py             # Main hierarchical agent
│   ├── use_hierarchical_agent = True
│   ├── planning_agent_config
│   ├── deep_researcher_agent_config
│   ├── deep_analyzer_agent_config
│   └── browser_use_agent_config
│
├── config_general.py          # Single agent mode
│   └── use_hierarchical_agent = False
│
├── config_gaia.py             # GAIA benchmark
│   └── Evaluation settings
│
└── config_oai_deep_research.py # OpenAI research
    └── Research-specific config
```

### Configuration Flow

```
┌─────────────────────────────────────────────────────────────┐
│              Configuration Loading Process                    │
└─────────────────────────────────────────────────────────────┘

Command Line Args
    │
    │ --config configs/config_main.py
    │ --cfg-options key=value
    │
    ▼
┌─────────────────────┐
│  Config Parser      │
│  (mmengine)         │
└──────────┬──────────┘
           │
           │ Loads and merges
           ▼
┌─────────────────────┐
│  Config Object      │
│  (config.py)        │
│                     │
│  - agent_config     │
│  - model_configs    │
│  - tool_configs     │
│  - mcp_config       │
└──────────┬──────────┘
           │
           │ Used by
           ▼
┌─────────────────────┐
│  create_agent()     │
│  - Reads config     │
│  - Builds agents    │
└─────────────────────┘
```

### Mermaid Diagram: Configuration Flow

```mermaid
flowchart LR
    CMD[Command Line Args<br/>--config<br/>--cfg-options] --> PARSER[Config Parser<br/>mmengine]
    PARSER --> MERGE[Loads and Merges]
    MERGE --> CONFIG[Config Object<br/>config.py<br/><br/>- agent_config<br/>- model_configs<br/>- tool_configs<br/>- mcp_config]
    CONFIG --> CREATE[create_agent<br/>Reads config<br/>Builds agents]
    
    style CMD fill:#90EE90
    style CONFIG fill:#4a90e2,stroke:#2c5aa0,stroke-width:2px,color:#fff
    style CREATE fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
```

---

## File System Structure

```
AEOContentCreation/
│
├── main.py                    # Entry point
├── pyproject.toml             # Dependencies
├── requirements.txt           # Alternative dependencies
│
├── configs/                   # Configuration files
│   ├── base.py
│   ├── config_main.py
│   ├── config_general.py
│   ├── config_gaia.py
│   └── config_oai_deep_research.py
│
├── src/                       # Source code
│   │
│   ├── agent/                 # Agent implementations
│   │   ├── __init__.py
│   │   ├── agent.py          # Agent factory functions
│   │   ├── reformulator.py
│   │   │
│   │   ├── planning_agent/
│   │   │   ├── planning_agent.py
│   │   │   └── prompts/
│   │   │       └── planning_agent.yaml
│   │   │
│   │   ├── deep_researcher_agent/
│   │   ├── deep_analyzer_agent/
│   │   ├── browser_use_agent/
│   │   └── general_agent/
│   │
│   ├── base/                  # Base agent classes
│   │   ├── async_multistep_agent.py
│   │   ├── multistep_agent.py
│   │   ├── tool_calling_agent.py
│   │   └── code_agent.py
│   │
│   ├── tools/                 # Tool implementations
│   │   ├── tools.py           # Tool base classes
│   │   ├── default_tools.py
│   │   ├── deep_researcher.py
│   │   ├── deep_analyzer.py
│   │   ├── auto_browser.py
│   │   ├── python_interpreter.py
│   │   ├── file_reader.py
│   │   ├── image_generator.py
│   │   ├── video_generator.py
│   │   ├── search/            # Search engine tools
│   │   ├── browser/           # Browser control
│   │   └── executor/          # Code executors
│   │
│   ├── models/                # Model abstractions
│   │   ├── models.py          # Model manager
│   │   ├── base.py            # Base model interface
│   │   ├── openaillm.py
│   │   ├── anthropicllm.py
│   │   ├── googlellm.py
│   │   ├── hfllm.py           # HuggingFace models
│   │   └── litellm.py         # LiteLLM integration
│   │
│   ├── mcp/                   # MCP integration
│   │   ├── adapter.py
│   │   ├── client.py
│   │   ├── server.py
│   │   └── local/
│   │
│   ├── memory/                # Memory management
│   │   └── memory.py
│   │
│   ├── config/                # Configuration system
│   │   └── cfg.py
│   │
│   ├── logger/                 # Logging system
│   │   ├── logger.py
│   │   └── monitor.py
│   │
│   ├── registry.py            # Registry system
│   └── utils/                 # Utility functions
│
├── examples/                   # Usage examples
│   ├── run_general.py
│   ├── run_gaia.py
│   ├── run_hle.py
│   └── run_oai_deep_research.py
│
└── docs/                      # Documentation
    ├── system_architecture.md  # This file
    ├── python_interpreter_sandbox.md
    └── assets/
```

---

## Key Design Patterns

### 1. Registry Pattern
- **Purpose**: Dynamic registration of agents and tools
- **Implementation**: `src/registry.py`
- **Usage**: `@AGENT.register_module()` or `@TOOL.register_module()`

### 2. Factory Pattern
- **Purpose**: Agent creation based on configuration
- **Implementation**: `create_agent()`, `build_agent()`
- **Benefits**: Decouples agent creation from usage

### 3. Strategy Pattern
- **Purpose**: Interchangeable model providers
- **Implementation**: Model interface with multiple implementations
- **Benefits**: Easy to add new LLM providers

### 4. Template Method Pattern
- **Purpose**: ReAct loop implementation
- **Implementation**: `AsyncMultiStepAgent._step()` defines skeleton
- **Benefits**: Consistent execution flow across agents

### 5. Singleton Pattern
- **Purpose**: Single instance of model manager and registry
- **Implementation**: `ModelManager`, `Registry`
- **Benefits**: Shared state management

---

## Extension Points

### Adding a New Agent

1. **Create Agent Class**
   ```python
   # src/agent/my_agent/my_agent.py
   from src.agent.general_agent import GeneralAgent
   from src.registry import AGENT
   
   @AGENT.register_module(name="my_agent")
   class MyAgent(GeneralAgent):
       # Custom implementation
   ```

2. **Create Prompt Template**
   ```yaml
   # src/agent/my_agent/prompts/my_agent.yaml
   system_prompt: "..."
   user_prompt: "..."
   ```

3. **Add Configuration**
   ```python
   # configs/config_main.py
   my_agent_config = dict(
       type="my_agent",
       name="my_agent",
       model_id="claude-3.7-sonnet-thinking",
       tools=["tool1", "tool2"],
   )
   ```

### Adding a New Tool

1. **Create Tool Class**
   ```python
   # src/tools/my_tool.py
   from src.tools import AsyncTool
   from src.registry import TOOL
   
   @TOOL.register_module(name="my_tool")
   class MyTool(AsyncTool):
       name = "my_tool"
       description = "Tool description"
       
       async def __call__(self, arg1: str) -> str:
           # Implementation
           return result
   ```

2. **Add to Agent Config**
   ```python
   agent_config = dict(
       tools=["my_tool", ...]
   )
   ```

### Adding a New Model Provider

1. **Create Model Class**
   ```python
   # src/models/myproviderllm.py
   from src.models.base import Model
   
   class MyProviderLLM(Model):
       def __init__(self, api_key: str):
           # Initialize
       
       async def __call__(self, messages, **kwargs):
           # Implementation
   ```

2. **Register in Model Manager**
   ```python
   # src/models/models.py
   model_manager.register("my-model", MyProviderLLM(...))
   ```
---
# ------- deep research agent -------
flowchart LR
    %% Actors
    User((User))
    Topic[Topic]

    %% Core LLM
    LLM1[[LLM]]

    %% Report Plan
    subgraph RP[Report Plan]
        direction TB
        P1[Paragraph 1]
        P2[Paragraph 2]
        PDots[...]
        PN[Paragraph n]
        C[Conclusion]
    end

    %% Research blocks
    R1[[Research]]
    R2[[Research]]
    Rn[[Research]]

    %% Summary
    S[[Summary]]

    %% Flow
    User -->|1| Topic
    Topic --> LLM1
    LLM1 -->|2| RP

    P1 -->|3| R1
    P2 -->|3| R2
    PN -->|3| Rn

    R1 --> S
    R2 --> S
    Rn --> S

    S -->|4| User
    User -.->|5 Feedback / Iteration| Topic


# ---- 
flowchart LR
    %% Paragraph plan
    subgraph PK[Paragraph k plan]
        direction TB
        T[Topic]
        G[Search Goals]
    end

    %% LLM nodes
    LLM1[[LLM]]
    Reflect[[Reflect-LLM]]

    %% Search process
    SQ[Search Query]

    %% Tools
    WebTool[[Web Search Tool]]
    InternalTool[[Internal Search Tool]]

    %% Data sources
    Web[(Web Search)]
    KDB[(Knowledge DB)]

    %% Results
    SR[Search Results]

    %% Iteration control
    Repeat[Repeat n times]

    %% Flow steps
    PK -->|1| LLM1
    LLM1 -->|2| SQ

    %% Web search path
    SQ -->|3a| WebTool
    WebTool --> Web
    Web --> WebTool
    WebTool --> SR

    %% Internal search path
    SQ -->|3b| InternalTool
    InternalTool --> KDB
    KDB --> InternalTool
    InternalTool --> SR

    %% Reflection loop
    SR -.-> Reflect
    Reflect -.-> SQ

    %% Repeat loop
    Reflect --> Repeat
    Repeat -.-> LLM1

---

## Detailed Agent Architecture Diagrams

### Deep Researcher Agent - Detailed Workflow

```mermaid
flowchart TD
    START([Task Received<br/>from Planning Agent]) --> INIT[Initialize Deep Researcher Agent]
    INIT --> MEMORY[Load Agent Memory<br/>System & User Prompts]
    
    MEMORY --> REACT[ReAct Loop Start<br/>max_steps: 3]
    
    REACT --> THINK1[Think: LLM Analyzes Task<br/>Understand Research Requirements]
    THINK1 --> PLAN[Plan Research Strategy<br/>Identify Key Topics]
    
    PLAN --> DECIDE1{Need Web Search?}
    DECIDE1 -->|Yes| TOOL1[Call deep_researcher_tool]
    DECIDE1 -->|No| FINAL1[Call final_answer_tool]
    
    TOOL1 --> DRT[Deep Researcher Tool Execution]
    
    subgraph DRT[Deep Researcher Tool Internal Flow]
        direction TB
        OPT_QUERY[Optimize Search Query<br/>Using LLM]
        OPT_QUERY --> SEARCH1[Execute Web Search<br/>via WebSearcherTool]
        SEARCH1 --> RESULTS1[Get Search Results<br/>with URLs & Snippets]
        RESULTS1 --> FETCH[Fetch Web Content<br/>from Top Results]
        FETCH --> EXTRACT[Extract Insights<br/>Using LLM Analysis]
        EXTRACT --> RATE[Rate Relevance<br/>0.0-1.0]
        RATE --> FOLLOWUP{Need Follow-up?}
        FOLLOWUP -->|Yes| GEN_QUERY[Generate Follow-up Queries]
        GEN_QUERY --> SEARCH2[Additional Searches]
        SEARCH2 --> EXTRACT
        FOLLOWUP -->|No| SYNTH[Synthesize Findings]
    end
    
    SYNTH --> OBS1[Observation: Research Summary<br/>with Sources & Insights]
    OBS1 --> THINK2[Think: Evaluate Results<br/>Check Completeness]
    
    THINK2 --> DECIDE2{Need Python Analysis?}
    DECIDE2 -->|Yes| PYTHON[Call python_interpreter_tool<br/>Data Processing/Calculation]
    PYTHON --> OBS2[Observation: Analysis Results]
    OBS2 --> THINK2
    
    DECIDE2 -->|No| DECIDE3{Task Complete?}
    DECIDE3 -->|No| REACT
    DECIDE3 -->|Yes| FINAL2[Call final_answer_tool<br/>Structured Answer:<br/>1. Short outcome<br/>2. Detailed outcome<br/>3. Additional context]
    
    FINAL1 --> RETURN[Return to Planning Agent]
    FINAL2 --> RETURN
    
    style START fill:#90EE90
    style RETURN fill:#FFB6C1
    style REACT fill:#FFE4B5
    style DRT fill:#E6E6FA
    style THINK1 fill:#B0E0E6
    style THINK2 fill:#B0E0E6
```

### Deep Researcher Agent - Tool Interaction Flow

```mermaid
sequenceDiagram
    participant PA as Planning Agent
    participant DRA as Deep Researcher Agent
    participant LLM as LLM (Claude 3.7 Sonnet)
    participant DRT as deep_researcher_tool
    participant WS as WebSearcherTool
    participant PY as python_interpreter_tool
    
    PA->>DRA: Delegate Research Task
    DRA->>LLM: Analyze Task & Plan Research
    LLM-->>DRA: Research Strategy
    
    DRA->>DRT: Call deep_researcher_tool(task)
    DRT->>LLM: Optimize Search Query
    LLM-->>DRT: Optimized Query
    
    DRT->>WS: Execute Web Search
    WS-->>DRT: Search Results (URLs, Snippets)
    
    DRT->>DRT: Fetch Web Content
    DRT->>LLM: Extract Insights & Rate Relevance
    LLM-->>DRT: Key Insights with Scores
    
    alt Need Follow-up Research
        DRT->>LLM: Generate Follow-up Queries
        LLM-->>DRT: Additional Queries
        DRT->>WS: Execute Follow-up Searches
        WS-->>DRT: Additional Results
    end
    
    DRT->>LLM: Synthesize All Findings
    LLM-->>DRT: Comprehensive Summary
    DRT-->>DRA: Research Summary with Sources
    
    opt Need Data Analysis
        DRA->>PY: Call python_interpreter_tool
        PY-->>DRA: Analysis Results
    end
    
    DRA->>LLM: Generate Final Answer
    LLM-->>DRA: Structured Answer
    DRA->>PA: Return Research Results
```

---

### Deep Analyzer Agent - Detailed Workflow

```mermaid
flowchart TD
    START([Task Received<br/>from Planning Agent]) --> INIT[Initialize Deep Analyzer Agent]
    INIT --> MEMORY[Load Agent Memory<br/>System & User Prompts]
    
    MEMORY --> REACT[ReAct Loop Start<br/>max_steps: 3]
    
    REACT --> THINK1[Think: LLM Analyzes Task<br/>Understand Analysis Requirements]
    THINK1 --> CHECK{Has Source?<br/>File/URI}
    
    CHECK -->|Yes| LOAD[Load Source<br/>File or URI]
    CHECK -->|No| TASK_ONLY[Task Only Mode]
    
    LOAD --> DETECT[Detect File Type<br/>Text/Image/Audio/Video/Archive]
    DETECT --> CONVERT[Convert to Markdown<br/>Using MarkitdownConverter]
    CONVERT --> CONTENT[Extract Content<br/>Text/Structured Data]
    
    TASK_ONLY --> TOOL1[Call deep_analyzer_tool]
    CONTENT --> TOOL1
    
    subgraph DAT[Deep Analyzer Tool Internal Flow]
        direction TB
        PARSE[Parse Task & Source]
        PARSE --> MULTI[Multi-Model Analysis<br/>Parallel LLM Calls]
        MULTI --> STEP1[Step 1: Initial Analysis]
        STEP1 --> STEP2[Step 2: Detailed Reasoning]
        STEP2 --> STEP3[Step 3: Verification]
        STEP3 --> COMPARE[Compare Results<br/>Identify Discrepancies]
        COMPARE --> SYNTH[Synthesize Final Answer]
    end
    
    TOOL1 --> DAT
    DAT --> OBS1[Observation: Analysis Results<br/>with Step-by-Step Reasoning]
    
    OBS1 --> THINK2[Think: Evaluate Results<br/>Check if Complete]
    
    THINK2 --> DECIDE{Need Calculation?<br/>or Data Processing?}
    DECIDE -->|Yes| PYTHON[Call python_interpreter_tool<br/>- Convert data to table<br/>- Run calculations<br/>- Statistical analysis]
    PYTHON --> OBS2[Observation: Calculation Results]
    OBS2 --> THINK2
    
    DECIDE -->|No| DECIDE2{Task Complete?}
    DECIDE2 -->|No| REACT
    DECIDE2 -->|Yes| FINAL[Call final_answer_tool<br/>Structured Answer:<br/>1. Short outcome<br/>2. Detailed outcome<br/>3. Additional context]
    
    FINAL --> RETURN[Return to Planning Agent]
    
    style START fill:#90EE90
    style RETURN fill:#FFB6C1
    style REACT fill:#FFE4B5
    style DAT fill:#E6E6FA
    style THINK1 fill:#B0E0E6
    style THINK2 fill:#B0E0E6
    style MULTI fill:#FFD700
```

### Deep Analyzer Agent - Analysis Process Detail

```mermaid
flowchart LR
    subgraph INPUT[Input Processing]
        TASK[Task Description]
        SOURCE[Source File/URI]
        TASK --> PARSE[Parse Input]
        SOURCE --> PARSE
    end
    
    subgraph ANALYSIS[Multi-Model Analysis]
        PARSE --> M1[Model 1<br/>Analysis]
        PARSE --> M2[Model 2<br/>Analysis]
        PARSE --> M3[Model 3<br/>Analysis]
        
        M1 --> R1[Result 1]
        M2 --> R2[Result 2]
        M3 --> R3[Result 3]
    end
    
    subgraph SYNTHESIS[Synthesis & Verification]
        R1 --> COMPARE[Compare Results<br/>Identify Discrepancies]
        R2 --> COMPARE
        R3 --> COMPARE
        
        COMPARE --> EXTRACT[Extract Accurate<br/>Components]
        EXTRACT --> ELIMINATE[Eliminate Incorrect<br/>Components]
        ELIMINATE --> FINAL_SYNTH[Synthesize Coherent<br/>Summary]
    end
    
    INPUT --> ANALYSIS
    ANALYSIS --> SYNTHESIS
    SYNTHESIS --> OUTPUT[Final Answer]
    
    style INPUT fill:#E6E6FA
    style ANALYSIS fill:#FFD700
    style SYNTHESIS fill:#90EE90
    style OUTPUT fill:#FFB6C1
```

---

### Browser Use Agent - Detailed Workflow

```mermaid
flowchart TD
    START([Task Received<br/>from Planning Agent]) --> INIT[Initialize Browser Use Agent]
    INIT --> MEMORY[Load Agent Memory<br/>System & User Prompts]
    
    MEMORY --> REACT[ReAct Loop Start<br/>max_steps: 5]
    
    REACT --> THINK1[Think: LLM Analyzes Task<br/>Understand Web Interaction Needs]
    THINK1 --> PLAN[Plan Browser Actions<br/>- Search strategy<br/>- Navigation steps<br/>- Information extraction]
    
    PLAN --> DECIDE1{Need Browser?}
    DECIDE1 -->|Yes| TOOL1[Call auto_browser_use_tool]
    DECIDE1 -->|No| FINAL1[Call final_answer_tool]
    
    TOOL1 --> AUT[Auto Browser Use Tool Execution]
    
    subgraph AUT[Browser Automation Flow]
        direction TB
        INIT_BROWSER[Initialize Browser<br/>via browser-use Agent]
        INIT_BROWSER --> TASK_PARSE[Parse Task<br/>Extract Intent]
        TASK_PARSE --> LLM_PLAN[LLM Plans Actions<br/>- Search queries<br/>- Click targets<br/>- Form inputs]
        
        LLM_PLAN --> ACTION{Action Type}
        
        ACTION -->|Search| SEARCH[Execute Search<br/>Google/Bing/etc]
        ACTION -->|Navigate| NAV[Navigate to URL]
        ACTION -->|Click| CLICK[Click Element]
        ACTION -->|Type| TYPE[Type Text]
        ACTION -->|Extract| EXTRACT[Extract Content]
        
        SEARCH --> OBS_BROWSER[Observe Page State]
        NAV --> OBS_BROWSER
        CLICK --> OBS_BROWSER
        TYPE --> OBS_BROWSER
        EXTRACT --> OBS_BROWSER
        
        OBS_BROWSER --> REFLECT{Task Complete?}
        REFLECT -->|No| LLM_PLAN
        REFLECT -->|Yes| RESULT[Return Extracted Info]
    end
    
    RESULT --> OBS1[Observation: Web Content<br/>Screenshots & Text]
    OBS1 --> THINK2[Think: Evaluate Results<br/>Check Task Completion]
    
    THINK2 --> DECIDE2{Need More Info?}
    DECIDE2 -->|Yes| REACT
    
    DECIDE2 -->|No| DECIDE3{Need Python Analysis?}
    DECIDE3 -->|Yes| PYTHON[Call python_interpreter_tool<br/>- Process extracted data<br/>- Run calculations<br/>- Format results]
    PYTHON --> OBS2[Observation: Analysis Results]
    OBS2 --> THINK2
    
    DECIDE3 -->|No| DECIDE4{Task Complete?}
    DECIDE4 -->|No| REACT
    DECIDE4 -->|Yes| FINAL2[Call final_answer_tool<br/>Structured Answer:<br/>1. Short outcome<br/>2. Detailed outcome<br/>3. Additional context]
    
    FINAL1 --> RETURN[Return to Planning Agent]
    FINAL2 --> RETURN
    
    style START fill:#90EE90
    style RETURN fill:#FFB6C1
    style REACT fill:#FFE4B5
    style AUT fill:#E6E6FA
    style THINK1 fill:#B0E0E6
    style THINK2 fill:#B0E0E6
    style LLM_PLAN fill:#FFD700
```

### Browser Use Agent - Browser Interaction Sequence

```mermaid
sequenceDiagram
    participant PA as Planning Agent
    participant BUA as Browser Use Agent
    participant LLM as LLM (GPT-4.1)
    participant AUT as auto_browser_use_tool
    participant BROWSER as Browser Controller
    participant WEB as Web Pages
    participant PY as python_interpreter_tool
    
    PA->>BUA: Delegate Browser Task
    BUA->>LLM: Analyze Task & Plan Actions
    LLM-->>BUA: Browser Action Plan
    
    BUA->>AUT: Call auto_browser_use_tool(task)
    AUT->>LLM: Parse Task & Generate Actions
    LLM-->>AUT: Action Sequence
    
    loop Browser Actions
        AUT->>BROWSER: Execute Action<br/>(Search/Navigate/Click/Type)
        BROWSER->>WEB: Interact with Web Page
        WEB-->>BROWSER: Page State & Content
        BROWSER-->>AUT: Screenshot & DOM
        
        AUT->>LLM: Analyze Page State
        LLM-->>AUT: Next Action or Extract Info
        
        alt Task Not Complete
            AUT->>BROWSER: Continue Actions
        else Task Complete
            AUT->>LLM: Synthesize Extracted Info
            LLM-->>AUT: Final Content Summary
        end
    end
    
    AUT-->>BUA: Extracted Web Content
    
    opt Need Data Processing
        BUA->>PY: Call python_interpreter_tool
        PY-->>BUA: Processed Results
    end
    
    BUA->>LLM: Generate Final Answer
    LLM-->>BUA: Structured Answer
    BUA->>PA: Return Browser Results
```

---

### Agent Comparison: Tools and Capabilities

```mermaid
graph TB
    subgraph DRA[Deep Researcher Agent]
        DRA_TOOLS[Tools:<br/>- deep_researcher_tool<br/>- python_interpreter_tool]
        DRA_FOCUS[Focus:<br/>Web Research<br/>Information Gathering<br/>Source Attribution]
        DRA_MODEL[Model:<br/>Claude 3.7 Sonnet Thinking]
        DRA_STEPS[Max Steps: 3]
    end
    
    subgraph DAA[Deep Analyzer Agent]
        DAA_TOOLS[Tools:<br/>- deep_analyzer_tool<br/>- python_interpreter_tool]
        DAA_FOCUS[Focus:<br/>Systematic Analysis<br/>Step-by-Step Reasoning<br/>Multi-Model Verification]
        DAA_MODEL[Model:<br/>Claude 3.7 Sonnet Thinking]
        DAA_STEPS[Max Steps: 3]
    end
    
    subgraph BUA[Browser Use Agent]
        BUA_TOOLS[Tools:<br/>- auto_browser_use_tool<br/>- python_interpreter_tool]
        BUA_FOCUS[Focus:<br/>Browser Automation<br/>Web Interaction<br/>Dynamic Content Extraction]
        BUA_MODEL[Model:<br/>GPT-4.1]
        BUA_STEPS[Max Steps: 5]
    end
    
    DRA_TOOLS --> DRA_FOCUS
    DRA_FOCUS --> DRA_MODEL
    DRA_MODEL --> DRA_STEPS
    
    DAA_TOOLS --> DAA_FOCUS
    DAA_FOCUS --> DAA_MODEL
    DAA_MODEL --> DAA_STEPS
    
    BUA_TOOLS --> BUA_FOCUS
    BUA_FOCUS --> BUA_MODEL
    BUA_MODEL --> BUA_STEPS
    
    style DRA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style DAA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style BUA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
```

---

## Summary

The AEOContentCreation framework follows a hierarchical, modular architecture:

1. **Layered Design**: Clear separation between application, agent, tool, and model layers
2. **Hierarchical Agents**: Planning agent coordinates specialized agents
3. **Extensible System**: Registry-based registration for easy extension
4. **Unified Interfaces**: Consistent interfaces for models and tools
5. **Async Execution**: Full async support for efficient concurrent operations
6. **Configuration-Driven**: Flexible configuration system for different use cases

This architecture enables:
- **Scalability**: Easy to add new agents, tools, and models
- **Maintainability**: Clear separation of concerns
- **Flexibility**: Supports both hierarchical and single-agent modes
- **Performance**: Async execution and parallel tool calls
- **Extensibility**: Well-defined extension points

