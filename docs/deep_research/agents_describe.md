# Agent Documentation

This document provides a comprehensive overview of all agents in the AEOContentCreation system, their purposes, capabilities, configurations, and usage patterns.

## Table of Contents

1. [Overview](#overview)
2. [Agent Architecture](#agent-architecture)
3. [Planning Agent](#planning-agent)
4. [Deep Researcher Agent](#deep-researcher-agent)
5. [Deep Analyzer Agent](#deep-analyzer-agent)
6. [Browser Use Agent](#browser-use-agent)
7. [General Agent](#general-agent)
8. [Agent Configuration](#agent-configuration)
9. [Agent Communication](#agent-communication)

---

## Overview

The AEOContentCreation system employs a hierarchical multi-agent architecture where specialized agents collaborate to solve complex tasks. Each agent has a specific role and set of capabilities, working together under the coordination of the Planning Agent.

### Agent Types

- **Planning Agent**: Top-level coordinator that decomposes tasks and delegates to specialized agents
- **Deep Researcher Agent**: Conducts extensive web research and information synthesis
- **Deep Analyzer Agent**: Performs systematic analysis of files, data, and structured content
- **Browser Use Agent**: Automates web browser interactions and page navigation
- **General Agent**: Direct execution mode without sub-agent delegation

---

## Agent Architecture

### Base Classes

All agents inherit from `GeneralAgent`, which extends `AsyncMultiStepAgent`. This provides:

- **ReAct Framework**: Reasoning-Acting loop for step-by-step task execution
- **Tool Calling**: Unified interface for tool and managed agent execution
- **Memory Management**: Conversation history and state tracking
- **Streaming Support**: Real-time output streaming capabilities
- **Planning Steps**: Optional planning intervals for task decomposition

### Common Features

All agents share these capabilities:

- **Asynchronous Execution**: Non-blocking operations for concurrent task handling
- **Tool Integration**: Access to tools via unified interface
- **Managed Agents**: Can delegate tasks to other agents
- **State Management**: Maintains state dictionary for intermediate results
- **Error Handling**: Comprehensive error handling and recovery
- **Logging**: Detailed logging for debugging and monitoring

---

## Planning Agent

### Purpose

The Planning Agent is the top-level coordinator responsible for understanding, decomposing, and orchestrating complex tasks. It breaks down tasks into manageable sub-tasks and delegates them to appropriate specialized agents.

### Key Responsibilities

1. **Task Analysis**: Understands the user's task and requirements
2. **Plan Creation**: Creates detailed step-by-step plans incorporating available tools and agents
3. **Task Delegation**: Assigns sub-tasks to specialized agents
4. **Result Synthesis**: Combines results from multiple agents into final answers
5. **Verification**: Ensures task completion and answer correctness

### Configuration

```python
planning_agent_config = dict(
    type="planning_agent",
    name="planning_agent",
    model_id="gpt-5-mini",
    description="A planning agent that can plan the steps to complete the task.",
    max_steps=20,
    template_path="src/agent/planning_agent/prompts/planning_agent.yaml",
    provide_run_summary=True,
    tools=["planning_tool"],
    managed_agents=["deep_analyzer_agent", "browser_use_agent", "deep_researcher_agent"]
)
```

### Available Tools

- **planning_tool**: Creates, updates, and manages execution plans

### Managed Agents

- `deep_analyzer_agent`: For file analysis, calculations, and structured data processing
- `browser_use_agent`: For web page interactions and searches
- `deep_researcher_agent`: For extensive web research

### Usage Patterns

**When to use Planning Agent:**
- Complex tasks requiring multiple steps
- Tasks needing coordination between different agents
- Tasks requiring verification and synthesis
- Multi-faceted research or analysis tasks

**Task Routing Logic:**
- **File/URL Analysis**: Routes to `deep_analyzer_agent`
- **Web Interactions**: First tries `browser_use_agent`, then `deep_researcher_agent` if needed
- **Calculations**: Routes to `deep_analyzer_agent`
- **Games**: Routes to `deep_analyzer_agent`

### Example Task Flow

```
User Task: "Research the latest AI trends and create a summary"
    ↓
Planning Agent:
    1. Creates plan with steps
    2. Delegates to deep_researcher_agent for research
    3. Receives research summary
    4. Synthesizes final answer
    5. Returns comprehensive summary
```

### Prompt Structure

The Planning Agent uses a structured prompt that includes:
- **System Prompt**: Defines agent capabilities and constraints
- **Task Instruction**: Provides routing logic and agent selection guidelines
- **User Prompt**: Encourages step-by-step thinking and planning

---

## Deep Researcher Agent

### Purpose

The Deep Researcher Agent conducts comprehensive web research through multi-level searches, content analysis, and information synthesis. It performs iterative research cycles to explore topics in depth.

### Key Responsibilities

1. **Query Optimization**: Optimizes search queries for better results
2. **Multi-Level Research**: Performs recursive research at multiple depth levels
3. **Insight Extraction**: Extracts and scores relevant insights from search results
4. **Follow-up Generation**: Generates follow-up queries for deeper exploration
5. **Summary Synthesis**: Creates comprehensive research summaries

### Configuration

```python
deep_researcher_agent_config = dict(
    type="deep_researcher_agent",
    name="deep_researcher_agent",
    model_id="gpt-5-mini",
    description="A deep researcher agent that can conduct extensive web searches.",
    max_steps=3,
    template_path="src/agent/deep_researcher_agent/prompts/deep_researcher_agent.yaml",
    provide_run_summary=True,
    tools=["deep_researcher_tool", "python_interpreter_tool"],
)
```

### Available Tools

- **deep_researcher_tool**: Advanced research tool with recursive search capabilities
- **python_interpreter_tool**: For data processing and calculations

### Research Workflow

1. **Query Optimization**: LLM optimizes the search query
2. **Research Graph Execution**:
   - Web search with optimized query
   - Extract insights from each result (LLM analyzes content)
   - Generate follow-up queries based on insights
   - Recursively research follow-up queries (up to max_depth)
3. **Insight Collection**: Collects all insights sorted by relevance
4. **Summary Generation**: Creates formatted markdown summary

### Research Depth

- **Default max_depth**: 2 levels
- **Follow-up queries**: Up to 3 per level
- **Max insights**: 20 (sorted by relevance score)

### Insight Scoring

Insights are scored by relevance (0.0-1.0) and grouped into:
- **Key Findings**: relevance >= 0.8
- **Additional Information**: 0.5 <= relevance < 0.8
- **Supplementary Information**: relevance < 0.5

### Usage Patterns

**When to use Deep Researcher Agent:**
- Extensive web research needed
- Multi-faceted topic exploration
- Information synthesis from multiple sources
- Research reports or knowledge summaries

**When NOT to use:**
- Simple single-query searches (use Browser Use Agent)
- File or data analysis (use Deep Analyzer Agent)
- Interactive web page operations (use Browser Use Agent)

### Example Task Flow

```
Task: "Research the latest developments in quantum computing"
    ↓
Deep Researcher Agent:
    1. Optimizes query: "quantum computing latest developments 2024"
    2. Searches web → extracts insights
    3. Generates follow-ups: "quantum error correction", "quantum algorithms"
    4. Recursively researches follow-ups
    5. Collects and sorts all insights
    6. Generates comprehensive summary
```

---

## Deep Analyzer Agent

### Purpose

The Deep Analyzer Agent performs systematic, step-by-step analysis of files, URLs, structured data, and performs calculations. It excels at detailed examination and extraction of insights from structured content.

### Key Responsibilities

1. **File Analysis**: Analyzes attached files and extracts information
2. **URL Content Analysis**: Fetches and analyzes web page content
3. **Data Processing**: Performs calculations and data transformations
4. **Structured Analysis**: Analyzes structured data formats
5. **Game Playing**: Can play games requiring strategic thinking

### Configuration

```python
deep_analyzer_agent_config = dict(
    type="deep_analyzer_agent",
    name="deep_analyzer_agent",
    model_id="gpt-5-mini",
    description="A deep analyzer agent that can perform systematic, step-by-step analysis.",
    max_steps=3,
    template_path="src/agent/deep_analyzer_agent/prompts/deep_analyzer_agent.yaml",
    provide_run_summary=True,
    tools=["deep_analyzer_tool", "python_interpreter_tool"],
)
```

### Available Tools

- **deep_analyzer_tool**: Systematic analysis tool for files and content
- **python_interpreter_tool**: For calculations and data processing

### Analysis Capabilities

1. **File Processing**:
   - Text files (markdown, plain text)
   - Structured data (JSON, CSV, XML)
   - Code files
   - Documents

2. **URL Analysis**:
   - Fetches web page content
   - Extracts key information
   - Analyzes structure and content

3. **Calculations**:
   - Mathematical computations
   - Data transformations
   - Statistical analysis

4. **Game Playing**:
   - Strategic game analysis
   - Move planning
   - Solution finding

### Usage Patterns

**When to use Deep Analyzer Agent:**
- Analyzing attached files
- Processing structured data
- Performing calculations
- Analyzing URL content
- Playing games or solving puzzles
- Step-by-step problem solving

**File Path Requirements:**
- Must use absolute paths when referencing files
- Paths must be explicitly shared with team members

### Example Task Flow

```
Task: "Analyze the attached CSV file and calculate average sales"
    ↓
Deep Analyzer Agent:
    1. Reads CSV file from absolute path
    2. Parses data structure
    3. Performs calculations using python_interpreter_tool
    4. Extracts insights and patterns
    5. Returns analysis results
```

---

## Browser Use Agent

### Purpose

The Browser Use Agent automates web browser operations, enabling web search, information extraction, and interactive page navigation. It's designed for tasks requiring direct web page interaction.

### Key Responsibilities

1. **Web Search**: Performs web searches and navigates results
2. **Page Navigation**: Interacts with web pages (clicks, forms, etc.)
3. **Information Extraction**: Extracts information from web pages
4. **Interactive Operations**: Handles dynamic web content and interactions

### Configuration

```python
browser_use_agent_config = dict(
    type="browser_use_agent",
    name="browser_use_agent",
    model_id="gpt-5-mini",
    description="A browser use agent that can search relevant web pages and interact with them.",
    max_steps=5,
    template_path="src/agent/browser_use_agent/prompts/browser_use_agent.yaml",
    provide_run_summary=True,
    tools=["auto_browser_use_tool", "python_interpreter_tool"],
)
```

### Available Tools

- **auto_browser_use_tool**: Browser automation tool for web interactions
- **python_interpreter_tool**: For data processing

### Browser Capabilities

1. **Search Operations**:
   - Web search queries
   - Result navigation
   - Link following

2. **Page Interactions**:
   - Click buttons and links
   - Fill forms
   - Scroll pages
   - Extract text and images

3. **Dynamic Content**:
   - Handles JavaScript-rendered content
   - Waits for page loads
   - Interacts with dynamic elements

### Usage Patterns

**When to use Browser Use Agent:**
- Simple web searches
- Interactive web page operations
- Form filling and submission
- Extracting information from specific pages
- First attempt at web-based tasks (before deep research)

**When NOT to use:**
- Extensive multi-level research (use Deep Researcher Agent)
- File or data analysis (use Deep Analyzer Agent)

### Routing Logic

The Planning Agent uses Browser Use Agent as the **first attempt** for web-related tasks:
1. Try Browser Use Agent for quick searches/interactions
2. If answer not found, escalate to Deep Researcher Agent

### Example Task Flow

```
Task: "Search for the current weather in New York"
    ↓
Browser Use Agent:
    1. Performs web search: "current weather New York"
    2. Navigates to weather website
    3. Extracts current weather information
    4. Returns weather data
```

---

## General Agent

### Purpose

The General Agent provides a direct execution mode without hierarchical delegation. It executes tasks directly using available tools, suitable for simpler tasks that don't require multi-agent coordination.

### Key Responsibilities

1. **Direct Execution**: Executes tasks without sub-agent delegation
2. **Tool Access**: Has access to all available tools
3. **Simplified Workflow**: Streamlined execution for straightforward tasks

### Configuration

```python
general_agent_config = dict(
    type="general_agent",
    name="general_agent",
    model_id="gpt-5-mini",
    description="A general-purpose agent for direct task execution.",
    max_steps=20,
    template_path="src/agent/general_agent/prompts/general_agent.yaml",
    provide_run_summary=False,
    tools=["all_available_tools"],
)
```

### Usage Patterns

**When to use General Agent:**
- Simple, single-step tasks
- Tasks that don't require agent coordination
- Direct tool execution scenarios
- Testing and development

**When NOT to use:**
- Complex multi-step tasks (use Planning Agent)
- Tasks requiring specialized agents

### Mode Selection

The system can operate in two modes:

1. **Hierarchical Mode** (`use_hierarchical_agent=True`):
   - Uses Planning Agent with sub-agents
   - Default for complex tasks

2. **Single Agent Mode** (`use_hierarchical_agent=False`):
   - Uses General Agent directly
   - Simplified for straightforward tasks

---

## Agent Configuration

### Common Configuration Parameters

All agents share these configuration options:

```python
agent_config = dict(
    type="agent_type",              # Agent type identifier
    name="agent_name",              # Unique agent name
    model_id="gpt-5-mini",          # LLM model to use
    description="Agent description", # Human-readable description
    max_steps=20,                   # Maximum execution steps
    template_path="path/to/prompt.yaml", # Prompt template path
    provide_run_summary=True,       # Generate run summary
    tools=["tool1", "tool2"],       # Available tools
    managed_agents=["agent1"],      # Sub-agents (if applicable)
    planning_interval=None,        # Planning step interval
    stream_outputs=False,           # Enable streaming
    max_tool_threads=None,         # Max parallel tool calls
)
```

### Model Selection

Agents can use different models:
- **gpt-5-mini**: Default for most agents
- **gpt-4.1**: For complex reasoning
- **gpt-4o-search-preview**: For search-enhanced tasks
- **claude-3.7-sonnet-thinking**: For deep analysis
- **gemini-2.5-pro**: Alternative provider
- **Local models**: Via vLLM (Qwen 2.5 series)

### Tool Assignment

Tools are assigned based on agent needs:
- **Research agents**: Research and web tools
- **Analysis agents**: Analysis and file tools
- **Browser agents**: Browser automation tools
- **Planning agent**: Planning and coordination tools

---

## Agent Communication

### Delegation Pattern

```
Planning Agent
    │
    ├──→ Deep Researcher Agent (research tasks)
    ├──→ Deep Analyzer Agent (analysis tasks)
    └──→ Browser Use Agent (web tasks)
```

### Communication Flow

1. **Task Receipt**: Planning Agent receives user task
2. **Plan Creation**: Creates execution plan
3. **Delegation**: Calls appropriate managed agent
4. **Execution**: Managed agent executes task
5. **Result Return**: Managed agent returns results
6. **Synthesis**: Planning Agent combines results
7. **Final Answer**: Returns synthesized answer

### Managed Agent Invocation

When calling a managed agent, the Planning Agent:
- Provides the **original task** (not modified)
- Specifies absolute file paths if needed
- Waits for agent completion
- Receives run summary (if `provide_run_summary=True`)

### Run Summary

When `provide_run_summary=True`, agents generate summaries including:
- Steps executed
- Tools used
- Key findings
- Final results

---

## Best Practices

### Agent Selection

1. **Start with Planning Agent** for complex tasks
2. **Use specialized agents** for domain-specific tasks
3. **Consider task complexity** when choosing mode
4. **Leverage agent strengths** for optimal results

### Task Design

1. **Be specific** in task descriptions
2. **Provide context** when needed
3. **Specify file paths** as absolute paths
4. **Break down complex tasks** into clear steps

### Error Handling

1. **Agents handle errors** gracefully
2. **Error messages** guide retry attempts
3. **Fallback strategies** are built-in
4. **Logging** helps debug issues

### Performance

1. **Max steps** limit prevents infinite loops
2. **Parallel tool calls** improve efficiency
3. **Streaming** provides real-time feedback
4. **Caching** reduces redundant operations

---

## Examples

### Example 1: Research Task

```python
task = "Research the latest AI trends in 2024 and summarize key findings"

# Planning Agent:
# 1. Creates plan
# 2. Delegates to deep_researcher_agent
# 3. Receives research summary
# 4. Synthesizes final answer
```

### Example 2: File Analysis

```python
task = "Analyze the attached sales_data.csv file and identify trends"

# Planning Agent:
# 1. Creates plan
# 2. Delegates to deep_analyzer_agent
# 3. Receives analysis results
# 4. Formats final answer
```

### Example 3: Web Search

```python
task = "Find the current price of Bitcoin"

# Planning Agent:
# 1. Creates plan
# 2. Delegates to browser_use_agent
# 3. Receives search results
# 4. Returns answer
```

---

## Conclusion

The AEOContentCreation system provides a flexible, hierarchical multi-agent architecture for solving complex tasks. Each agent has specific strengths and capabilities, working together under the coordination of the Planning Agent to deliver comprehensive solutions.

For more details on specific agents, refer to:
- [System Architecture](./system_architecture.md) for overall architecture
- Individual agent prompt files for detailed behavior
- Configuration files for setup examples

