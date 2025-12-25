# Content Creation System Architecture

This document provides a comprehensive overview of the Content Creation System architecture, from high-level design to detailed component interactions.

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [System Layers](#system-layers)
3. [Agent Hierarchy](#agent-hierarchy)
4. [Knowledge Base Architecture](#knowledge-base-architecture)
5. [Component Architecture](#component-architecture)
6. [Data Flow](#data-flow)
7. [Workflow Diagrams](#workflow-diagrams)
8. [Tool System](#tool-system)
9. [Model Integration](#model-integration)
10. [Memory Management](#memory-management)
11. [Configuration System](#configuration-system)
12. [File System Structure](#file-system-structure)

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Content Creation System Framework                     │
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
│  │              Knowledge Base Layer (NEW)                          │    │
│  │  ┌──────────────────────────────────────────────────────────┐  │    │
│  │  │  Vector Database (ChromaDB/Qdrant)                      │  │    │
│  │  │  - Semantic search for content, topics, FAQs            │  │    │
│  │  │  - Embeddings for similarity matching                  │  │    │
│  │  └──────────────────────────────────────────────────────────┘  │    │
│  │  ┌──────────────────────────────────────────────────────────┐  │    │
│  │  │  SQL Database (PostgreSQL/SQLite)                       │  │    │
│  │  │  - Structured data: topics, competitors, metrics        │  │    │
│  │  │  - Relationships and metadata                            │  │    │
│  │  └──────────────────────────────────────────────────────────┘  │    │
│  │  ┌──────────────────────────────────────────────────────────┐  │    │
│  │  │  Knowledge Manager API                                    │  │    │
│  │  │  - Unified interface for all knowledge operations        │  │    │
│  │  │  - Caching layer                                          │  │    │
│  │  └──────────────────────────────────────────────────────────┘  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                    │                                      │
│                                    ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      Agent Layer                                 │    │
│  │  ┌──────────────────────────────────────────────────────────┐  │    │
│  │  │         Planning Agent (Top-Level Coordinator)          │  │    │
│  │  │         Routes content creation tasks                    │  │    │
│  │  └──────────────────────────────────────────────────────────┘  │    │
│  │                          │                                      │    │
│  │                          ▼                                      │    │
│  │  ┌──────────────────────────────────────────────────────────┐  │    │
│  │  │      Content Planning Agent (Specialized Managed Agent) │  │    │
│  │  │      - Makes content strategy decisions                  │  │    │
│  │  │      - Coordinates content creation workflow              │  │    │
│  │  └──────────────────────────────────────────────────────────┘  │    │
│  │                          │                                      │    │
│  │        ┌─────────────────┼─────────────────┐                  │    │
│  │        ▼                 ▼                 ▼                  │    │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐               │    │
│  │  │ Content  │    │ Content  │    │ Content  │               │    │
│  │  │ Writer   │    │ Schema   │    │Validator │               │    │
│  │  │ Agent    │    │ Agent    │    │ Agent    │               │    │
│  │  └──────────┘    └──────────┘    └──────────┘               │    │
│  │        │                 │                 │                  │    │
│  │        └─────────────────┼─────────────────┘                  │    │
│  │                          │                                      │    │
│  │        ┌─────────────────┼─────────────────┐                  │    │
│  │        ▼                 ▼                 ▼                  │    │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐               │    │
│  │  │ Company  │    │Competitor│    │ Market   │               │    │
│  │  │ Context  │    │Analyzer  │    │Analyzer  │               │    │
│  │  │ Analyzer │    │          │    │          │               │    │
│  │  └──────────┘    └──────────┘    └──────────┘               │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                    │                                      │
│                                    ▼                                      │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                      Tool Layer                                  │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │    │
│  │  │ Crawling │  │ Analysis │  │ Content  │  │ Research │     │    │
│  │  │  Tools   │  │  Tools   │  │  Tools   │  │  Tools   │     │    │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │    │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │    │
│  │  │Knowledge │  │Guideline │  │  Schema  │  │  Browser │     │    │
│  │  │Base Tool │  │  Tools   │  │  Tools   │  │  Tools   │     │    │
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
    
    subgraph "Knowledge Base Layer"
        VECTOR_DB[Vector Database<br/>ChromaDB/Qdrant<br/>Semantic Search]
        SQL_DB[SQL Database<br/>PostgreSQL/SQLite<br/>Structured Data]
        KM[Knowledge Manager API<br/>Unified Interface]
        
        VECTOR_DB --> KM
        SQL_DB --> KM
    end
    
    subgraph "Agent Layer"
        PLANNING[Planning Agent<br/>Top-Level Coordinator]
        CONTENT_PLANNING[Content Planning Agent<br/>Content Strategy]
        CONTENT_WRITER[Content Writer Agent]
        CONTENT_SCHEMA[Content Schema Agent]
        CONTENT_VALIDATOR[Content Validator Agent]
        
        INPUT_COMPANY[Company Context Analyzer]
        INPUT_COMPETITOR[Competitor Analyzer]
        INPUT_MARKET[Market Analyzer]
    end
    
    subgraph "Tool Layer"
        CRAWLING_TOOLS[Crawling Tools]
        ANALYSIS_TOOLS[Analysis Tools]
        CONTENT_TOOLS[Content Tools]
        RESEARCH_TOOLS[Research Tools]
        KB_TOOL[Knowledge Base Tool]
        GUIDELINE_TOOLS[Guideline Tools]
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
    
    PLANNING --> CONTENT_PLANNING
    CONTENT_PLANNING --> CONTENT_WRITER
    CONTENT_PLANNING --> CONTENT_SCHEMA
    CONTENT_PLANNING --> CONTENT_VALIDATOR
    
    CONTENT_PLANNING --> INPUT_COMPANY
    CONTENT_PLANNING --> INPUT_COMPETITOR
    CONTENT_PLANNING --> INPUT_MARKET
    
    CONTENT_PLANNING --> KB_TOOL
    CONTENT_WRITER --> KB_TOOL
    CONTENT_WRITER --> RESEARCH_TOOLS
    
    INPUT_COMPANY --> CRAWLING_TOOLS
    INPUT_COMPETITOR --> CRAWLING_TOOLS
    INPUT_MARKET --> CRAWLING_TOOLS
    
    CONTENT_PLANNING --> GUIDELINE_TOOLS
    CONTENT_WRITER --> GUIDELINE_TOOLS
    
    KB_TOOL --> KM
    KM --> VECTOR_DB
    KM --> SQL_DB
    
    CONTENT_PLANNING --> OPENAI
    CONTENT_WRITER --> ANTHROPIC
    CONTENT_SCHEMA --> OPENAI
    CONTENT_VALIDATOR --> ANTHROPIC
    
    style PLANNING fill:#4a90e2,stroke:#2c5aa0,stroke-width:3px,color:#fff
    style CONTENT_PLANNING fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style CONTENT_WRITER fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style CONTENT_SCHEMA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style KM fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
```

---

## Content Generation Approach: Step-by-Step

### Overview

The Content Creation System uses a **step-by-step generation approach** rather than generating full content at once. This approach follows the pattern: **Outline → Research per Paragraph → Generate per Paragraph → Synthesize**.

### Why Step-by-Step?

**Quality Benefits:**
- **Better Depth**: Each paragraph receives targeted research, ensuring accuracy and depth
- **Quality Control**: Can verify each section meets complexity and guideline requirements
- **Targeted Research**: Knowledge base queries are paragraph-specific, more relevant and accurate
- **Modular Improvement**: Can improve individual paragraphs without regenerating entire content

**Scalability Benefits:**
- **Long-Form Content**: Works better for blogs, white papers, and comprehensive guides
- **Parallelization**: Can research multiple paragraphs in parallel
- **State Management**: Clear state tracking per paragraph (research → generation → synthesis)

**Guideline Compliance:**
- **Per-Section Verification**: Easier to ensure each section meets complexity requirements
- **Tone Consistency**: Can verify tone application per paragraph
- **Structure Validation**: Can validate structure and flow incrementally

### Workflow Stages

1. **Planning Stage**: Create high-level plan + detailed outline with paragraphs
2. **Research Stage**: For each paragraph, conduct targeted research (KB + Web)
3. **Generation Stage**: For each paragraph, generate content using research results
4. **Synthesis Stage**: Combine all paragraphs with transitions and coherence
5. **Schema Stage**: Generate JSON-LD schema for complete content
6. **Validation Stage**: Validate quality and AEO compliance
7. **Storage Stage**: Store in knowledge base

### State Management

The system maintains state at multiple levels:
- **Task Level**: Overall content creation task state
- **Paragraph Level**: Research results and generated content per paragraph
- **Synthesis Level**: Combined content with transitions
- **Final Level**: Complete content with schema and validation

---

## System Layers

### Layer 1: Application Entry Point
- **Location**: `main.py`
- **Responsibility**: Initializes configuration, logger, models, knowledge base, and creates agents
- **Key Functions**:
  - Parse command-line arguments
  - Load configuration files
  - Initialize model manager
  - Initialize knowledge base (vector DB + SQL DB)
  - Create agent hierarchy
  - Execute content creation tasks

### Layer 2: Knowledge Base Layer (NEW)
- **Location**: `src/knowledge_base/`
- **Responsibility**: Persistent storage and retrieval of company context, topics, competitors, and market data
- **Key Components**:
  - `VectorDatabase`: Semantic search using embeddings
  - `SQLDatabase`: Structured data storage and queries
  - `KnowledgeManager`: Unified API for knowledge operations
  - `Embeddings`: Embedding generation utilities

### Layer 3: Agent Orchestration
- **Location**: `src/agent/`
- **Responsibility**: Manages agent creation, hierarchy, and coordination
- **Key Components**:
  - `create_agent()`: Factory function for agent creation
  - `build_agent()`: Constructs individual agents with tools and models
  - Agent registry system
  - Content creation agent hierarchy

### Layer 4: Agent Base Classes
- **Location**: `src/base/`
- **Responsibility**: Provides core agent functionality (reused from AEOContentCreation)
- **Key Classes**:
  - `AsyncMultiStepAgent`: Base async agent with ReAct framework
  - `GeneralAgent`: General-purpose agent implementation
  - `ToolCallingAgent`: Tool calling capabilities

### Layer 5: Content Creation Agents
- **Location**: `src/agent/content_*_agent/`
- **Responsibility**: Domain-specific content creation agent implementations
- **Agents**:
  - **Content Planning Agent**: Creates plan and detailed outline with paragraphs
  - **Content Writer Agent**: Orchestrates step-by-step generation:
    - Research Phase: Conducts research per paragraph
    - Generation Phase: Generates content per paragraph
    - Synthesis Phase: Combines paragraphs with transitions
  - **Content Schema Agent**: Generates JSON-LD schema markup
  - **Content Validator Agent**: Validates quality and AEO compliance

### Layer 6: Input Processing Agents
- **Location**: `src/input_processing/`
- **Responsibility**: Process and analyze input data for knowledge base
- **Agents**:
  - Company Context Analyzer
  - Content Analyzer
  - Competitor Analyzer
  - Topic Definer
  - Market Analyzer

### Layer 7: Content Guidelines Module
- **Location**: `src/content_guidelines/`
- **Responsibility**: Implements content creation guidelines and decision logic
- **Components**:
  - Complexity Evaluator
  - Content Type Selector
  - Tone Selector
  - Length Calculator
  - Quality Validator
  - Structure Patterns

### Layer 8: Tool System
- **Location**: `src/tools/`
- **Responsibility**: Provides capabilities to agents
- **Tool Types**:
  - Knowledge base tools
  - Crawling tools (company, competitor, PAA, trends)
  - Content guideline tools
  - Schema generation tools
  - Research tools (reused from AEOContentCreation)
  - Browser tools (reused from AEOContentCreation)

### Layer 9: Model Abstraction
- **Location**: `src/models/`
- **Responsibility**: Unified interface for LLM providers (reused from AEOContentCreation)
- **Supported Providers**:
  - OpenAI (GPT-4.1, GPT-4o)
  - Anthropic (Claude 3.7 Sonnet Thinking)
  - Google (Gemini 2.5 Pro)
  - Local models via vLLM (Qwen 2.5 series)

---

## Agent Hierarchy

### Hierarchical Mode for Content Creation

```
                    ┌─────────────────────┐
                    │  Planning Agent      │
                    │  (Top-Level)         │
                    │                      │
                    │  - Task Routing      │
                    │  - Agent Coordination│
                    └──────────┬───────────┘
                               │
                               │ Routes content creation tasks
                               ▼
                    ┌─────────────────────┐
                    │ Content Planning    │
                    │ Agent               │
                    │                     │
                    │  - Query Knowledge  │
                    │    Base             │
                    │  - Evaluate         │
                    │    Complexity       │
                    │  - Select Content   │
                    │    Type             │
                    │  - Create Plan      │
                    └──────────┬──────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
                ▼              ▼              ▼
        ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
        │ Content      │ │ Content      │ │ Content      │
        │ Writer       │ │ Schema       │ │ Validator    │
        │ Agent        │ │ Agent        │ │ Agent        │
        │              │ │              │ │              │
        │ Tools:       │ │ Tools:       │ │ Tools:       │
        │ - knowledge_ │ │ - schema_    │ │ - quality_   │
        │   base_tool  │ │   generator  │ │   validator  │
        │ - web_       │ │ - schema_    │ │ - aeo_       │
        │   searcher   │ │   validator  │ │   checker    │
        │ - content_   │ │              │ │              │
        │   quality    │ │              │ │              │
        └──────────────┘ └──────────────┘ └──────────────┘
```

### Mermaid Diagram: Agent Hierarchy

```mermaid
graph TD
    subgraph "Top Level"
        PA[Planning Agent<br/>Top-Level Coordinator]
    end
    
    subgraph "Content Creation Layer"
        CPA[Content Planning Agent<br/>Content Strategy Planner]
        
        CPA --> CWA[Content Writer Agent]
        CPA --> CSA[Content Schema Agent]
        CPA --> CVA[Content Validator Agent]
    end
    
    subgraph "Input Processing Layer"
        CPA --> CCA[Company Context Analyzer]
        CPA --> COA[Competitor Analyzer]
        CPA --> MA[Market Analyzer]
        CPA --> TA[Topic Definer]
    end
    
    PA -->|Routes content tasks| CPA
    
    style PA fill:#4a90e2,stroke:#2c5aa0,stroke-width:3px,color:#fff
    style CPA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style CWA fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
    style CSA fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
    style CVA fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
```

### Agent Communication Flow

```
User Content Request
    │
    ▼
┌─────────────────────┐
│  Planning Agent     │
│  (Receives Task)    │
└──────────┬──────────┘
           │
           │ 1. Recognizes content creation task
           │ 2. Routes to Content Planning Agent
           │
           ▼
┌─────────────────────┐
│ Content Planning    │
│ Agent               │
│                     │
│ 1. Query Knowledge  │
│    Base             │
│ 2. Evaluate         │
│    Complexity       │
│ 3. Select Type      │
│ 4. Create Plan      │
└──────────┬──────────┘
           │
           │ Delegates to specialized agents
           │
    ┌──────┴──────┐
    │             │
    ▼             ▼
┌─────────┐  ┌─────────┐
│ Writer  │  │ Schema  │
│ Agent   │  │ Agent   │
│         │  │         │
│ Generates│  │Generates│
│ Content │  │Markup   │
└────┬────┘  └────┬────┘
     │             │
     │ Returns     │ Returns
     │ Results     │ Results
     │             │
     └─────┬───────┘
           │
           ▼
┌─────────────────────┐
│ Content Planning    │
│ Agent               │
│ (Synthesizes)       │
└──────────┬──────────┘
           │
           ▼
    Final Content + Schema + Rationale
```

### Mermaid Diagram: Agent Communication Flow

```mermaid
sequenceDiagram
    participant User
    participant PlanningAgent as Planning Agent
    participant ContentPlanningAgent as Content Planning Agent
    participant KnowledgeBase as Knowledge Manager
    participant ContentWriterAgent as Content Writer Agent
    participant ContentSchemaAgent as Content Schema Agent
    participant ContentValidatorAgent as Content Validator Agent
    
    User->>PlanningAgent: Submit Content Creation Task
    PlanningAgent->>PlanningAgent: Analyze & Route Task
    PlanningAgent->>ContentPlanningAgent: Delegate Content Creation
    
    ContentPlanningAgent->>KnowledgeBase: Query Company Context
    KnowledgeBase-->>ContentPlanningAgent: Company Info
    
    ContentPlanningAgent->>KnowledgeBase: Query Topic Info
    KnowledgeBase-->>ContentPlanningAgent: Topic Details
    
    ContentPlanningAgent->>KnowledgeBase: Query Competitor Insights
    KnowledgeBase-->>ContentPlanningAgent: Competitor Data
    
    ContentPlanningAgent->>ContentPlanningAgent: Evaluate Complexity
    ContentPlanningAgent->>ContentPlanningAgent: Select Content Type
    ContentPlanningAgent->>ContentPlanningAgent: Create Content Plan
    ContentPlanningAgent->>ContentPlanningAgent: Create Detailed Outline<br/>(Paragraphs/Sections)
    
    ContentPlanningAgent->>ContentWriterAgent: Delegate Research Phase
    
    loop For Each Paragraph
        ContentWriterAgent->>KnowledgeBase: Query Para-Specific Context
        KnowledgeBase-->>ContentWriterAgent: Context & Examples
        ContentWriterAgent->>ContentWriterAgent: Web Research for Para Topic
        ContentWriterAgent->>ContentWriterAgent: Collect Research Results
    end
    
    ContentPlanningAgent->>ContentWriterAgent: Delegate Generation Phase
    
    loop For Each Paragraph
        ContentWriterAgent->>ContentWriterAgent: Generate Paragraph Content<br/>Apply Tone & Guidelines
        ContentWriterAgent->>ContentWriterAgent: Add Examples & Citations
    end
    
    ContentWriterAgent->>ContentWriterAgent: Synthesize All Paragraphs<br/>Add Transitions & Coherence
    ContentWriterAgent-->>ContentPlanningAgent: Complete Generated Content
    
    ContentPlanningAgent->>ContentSchemaAgent: Delegate Schema Generation
    ContentSchemaAgent->>ContentSchemaAgent: Generate JSON-LD Schema
    ContentSchemaAgent-->>ContentPlanningAgent: Schema Markup
    
    opt Validation Enabled
        ContentPlanningAgent->>ContentValidatorAgent: Validate Content
        ContentValidatorAgent->>ContentValidatorAgent: Check Quality & AEO
        ContentValidatorAgent-->>ContentPlanningAgent: Validation Report
    end
    
    ContentPlanningAgent->>KnowledgeBase: Store Generated Content
    ContentPlanningAgent-->>PlanningAgent: Complete Content + Schema + Rationale
    PlanningAgent-->>User: Final Result
```

---

## Knowledge Base Architecture

### Knowledge Base Structure

```
┌─────────────────────────────────────────────────────────────┐
│                    Knowledge Base Layer                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │          Knowledge Manager API                    │     │
│  │  (Unified Interface for All Knowledge Operations) │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│        ┌─────────────────┼─────────────────┐                │
│        │                 │                 │                │
│        ▼                 ▼                 ▼                │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐            │
│  │  Vector  │    │   SQL    │    │  Cache   │            │
│  │Database  │    │Database  │    │  Layer   │            │
│  └──────────┘    └──────────┘    └──────────┘            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Vector Database Collections

**Collections:**
- `company_content`: Company's existing content pieces (embeddings + metadata)
- `competitor_content`: Competitor content for analysis (embeddings + metadata)
- `topics`: Core topics and subtopics (embeddings + metadata)
- `faqs`: Frequently asked questions (embeddings + metadata)
- `market_insights`: Market analysis data (embeddings + metadata)

**Embedding Strategy:**
- Model: text-embedding-3-large or similar
- Store embeddings with metadata (topic, complexity, audience, etc.)
- Enable semantic search and similarity matching

### SQL Database Schema

**Tables:**
- `companies`: Company information (industry, products, segments)
- `topics`: Topic definitions with complexity, audience mappings
- `content_pieces`: Generated content inventory (title, body, type, metadata)
- `competitors`: Competitor information
- `competitor_content`: Competitor content analysis
- `market_data`: Market analysis results
- `content_metrics`: AEO performance metrics
- `knowledge_base_versions`: Version control for knowledge updates

### Knowledge Manager API Operations

**Key Operations:**
- `get_company_context()`: Retrieve company information
- `get_topic_info()`: Fetch topic details and mappings
- `get_competitor_insights()`: Get competitor analysis data
- `search_similar_content()`: Semantic search for similar content
- `store_content()`: Persist generated content
- `update_knowledge_base()`: Incremental updates with version control

### Mermaid Diagram: Knowledge Base Architecture

```mermaid
classDiagram
    class KnowledgeManager {
        +VectorDatabase vector_db
        +SQLDatabase sql_db
        +Cache cache
        +get_company_context() CompanyContext
        +get_topic_info() TopicInfo
        +get_competitor_insights() CompetitorInsight
        +search_similar_content() List[ContentPiece]
        +store_content() void
        +update_knowledge_base() void
    }
    
    class VectorDatabase {
        +collections: Dict[str, Collection]
        +add_documents() void
        +search() List[Document]
        +update_documents() void
    }
    
    class SQLDatabase {
        +session: Session
        +get_company() Company
        +get_topic() Topic
        +store_content() void
        +query_competitors() List[Competitor]
    }
    
    class Cache {
        +get() Any
        +set() void
        +invalidate() void
    }
    
    KnowledgeManager --> VectorDatabase
    KnowledgeManager --> SQLDatabase
    KnowledgeManager --> Cache
```

---

## Component Architecture

### Content Planning Agent Component Structure

```
┌─────────────────────────────────────────────────────────────┐
│              Content Planning Agent Instance                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Agent Configuration                   │     │
│  │  - name: "content_planning_agent"                 │     │
│  │  - description: "Content strategy planner"        │     │
│  │  - model_id: "gpt-4.1"                           │     │
│  │  - max_steps: 5                                  │     │
│  │  - template_path: "prompts/content_planning.yaml"│     │
│  │  - tools: ["knowledge_base_tool", ...]           │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Agent Memory                          │     │
│  │  - system_prompt: Content planning instructions   │     │
│  │  - user_prompt: Task context                      │     │
│  │  - conversation_history: List[Message]            │     │
│  │  - state: Dict[str, Any]                          │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Knowledge Manager                     │     │
│  │  - Query company context                           │     │
│  │  - Query topic info                                │     │
│  │  - Query competitor insights                       │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Content Guidelines                    │     │
│  │  - Complexity Evaluator                            │     │
│  │  - Content Type Selector                           │     │
│  │  - Tone Selector                                   │     │
│  │  - Length Calculator                               │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Knowledge Manager Component Structure

```
┌─────────────────────────────────────────────────────────────┐
│                    Knowledge Manager                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Vector Database Interface             │     │
│  │  - Collections: company_content, topics, faqs     │     │
│  │  - Embedding model: text-embedding-3-large        │     │
│  │  - Search operations                               │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              SQL Database Interface                │     │
│  │  - Tables: companies, topics, content_pieces       │     │
│  │  - ORM: SQLAlchemy                                 │     │
│  │  - Query operations                                │     │
│  └────────────────────────────────────────────────────┘     │
│                          │                                   │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────┐     │
│  │              Cache Layer                           │     │
│  │  - TTL: 3600 seconds                               │     │
│  │  - Cache frequently accessed data                  │     │
│  └────────────────────────────────────────────────────┘     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Mermaid Diagram: Component Structure

```mermaid
classDiagram
    class ContentPlanningAgent {
        +AgentConfig config
        +AgentMemory memory
        +ModelInterface model
        +KnowledgeManager knowledge_manager
        +ContentGuidelines guidelines
        +run(task) RunResult
        +_step() ActionStep
    }
    
    class KnowledgeManager {
        +VectorDatabase vector_db
        +SQLDatabase sql_db
        +Cache cache
        +get_company_context() CompanyContext
        +get_topic_info() TopicInfo
        +search_similar_content() List[ContentPiece]
    }
    
    class ContentGuidelines {
        +ComplexityEvaluator complexity_evaluator
        +ContentTypeSelector type_selector
        +ToneSelector tone_selector
        +LengthCalculator length_calculator
    }
    
    class VectorDatabase {
        +collections: Dict[str, Collection]
        +add_documents() void
        +search() List[Document]
    }
    
    class SQLDatabase {
        +session: Session
        +get_company() Company
        +store_content() void
    }
    
    ContentPlanningAgent --> KnowledgeManager
    ContentPlanningAgent --> ContentGuidelines
    KnowledgeManager --> VectorDatabase
    KnowledgeManager --> SQLDatabase
```

---

## Data Flow

### Content Creation Task Execution Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              Content Creation Execution Pipeline                 │
│              (Step-by-Step: Outline → Research → Generate)      │
└─────────────────────────────────────────────────────────────────┘

1. User Input
   │
   │ "Create blog post about 'Payment Routing' for customers"
   │
   ▼
┌─────────────────────┐
│   main.py           │
│   - Parse config    │
│   - Initialize KB   │
│   - Create agent    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Planning Agent     │
│  .run(task)         │
└──────────┬──────────┘
           │
           │ Routes to Content Planning Agent
           ▼
┌─────────────────────┐
│ Content Planning    │
│ Agent               │
│ .run(content_task)  │
└──────────┬──────────┘
           │
           │ Step 1: Query Knowledge Base
           ▼
┌─────────────────────┐
│  Knowledge Manager  │
│  - Get company      │
│    context          │
│  - Get topic info   │
│  - Get competitors  │
└──────────┬──────────┘
           │
           │ Returns context data
           ▼
┌─────────────────────┐
│ Content Planning    │
│ Agent               │
│                     │
│ Step 2: Evaluate    │
│ - Complexity        │
│ - Content Type      │
│ - Length            │
│ - Create Detailed   │
│   Outline           │
│   (Para 1, Para 2,  │
│    ..., Para n)     │
│ - Tone              │
└──────────┬──────────┘
           │
           │ Content Plan + Detailed Outline Created
           ▼
┌─────────────────────┐
│ Research Phase      │
│ (For Each Paragraph)│
└──────────┬──────────┘
           │
           │ For Each Paragraph:
           │   - Query KB for paragraph-specific context
           │   - Web research for paragraph topic
           │   - Gather examples and references
           │
           ▼
┌─────────────────────┐
│ Research Results    │
│ Per Paragraph       │
└──────────┬──────────┘
           │
           │ Research data for each paragraph
           ▼
┌─────────────────────┐
│ Content Writer      │
│ Agent               │
│ (For Each Paragraph)│
└──────────┬──────────┘
           │
           │ For Each Paragraph:
           │   - Generate paragraph content
           │   - Apply tone and guidelines
           │   - Add examples and citations
           │   - Ensure quality and depth
           │
           ▼
┌─────────────────────┐
│ Generated           │
│ Paragraphs          │
│ (Per Paragraph)     │
└──────────┬──────────┘
           │
           │ All paragraphs generated
           ▼
┌─────────────────────┐
│ Content Writer      │
│ Agent               │
│                     │
│ Synthesize:         │
│ - Combine paragraphs│
│ - Add transitions   │
│ - Ensure coherence  │
│ - Final formatting  │
└──────────┬──────────┘
           │
           │ Complete content piece
           ▼
┌─────────────────────┐
│ Content Schema      │
│ Agent               │
│ .run(content)       │
└──────────┬──────────┘
           │
           │ Generates JSON-LD schema
           ▼
┌─────────────────────┐
│ Content Validator   │
│ Agent               │
│ .run(content)       │
└──────────┬──────────┘
           │
           │ Validates quality and AEO compliance
           ▼
┌─────────────────────┐
│ Content Planning    │
│ Agent               │
│ - Synthesizes       │
│ - Stores in KB      │
│ - Returns result    │
└──────────┬──────────┘
           │
           ▼
    Final Result
    (Content + Schema + Rationale)
```

### Mermaid Diagram: Content Creation Flow

```mermaid
flowchart TD
    START([User Input<br/>IN: task: str]) --> INIT[Initialization]
    
    subgraph INIT["Initialization Stage"]
        direction TB
        MAIN[main.py<br/>Parse Config & Initialize KB]
        INIT_KB[Initialize Knowledge Base<br/>Vector DB + SQL DB]
        CREATE_AGENT[Create Planning Agent<br/>IN: config, tools, model<br/>OUT: PlanningAgent instance]
        PA[Planning Agent<br/>.run task<br/>IN: task: str]
        ROUTE{Task Type?}
        
        MAIN --> INIT_KB
        INIT_KB --> CREATE_AGENT
        CREATE_AGENT --> PA
        PA --> ROUTE
    end
    
    INIT --> STAGE1
    
    subgraph STAGE1["Stage 1: Planning Phase"]
        direction TB
        CPA[Content Planning Agent<br/>.run content_task]
        KB_QUERY1[Query KB: Company Context]
        KB_QUERY2[Query KB: Topic Info]
        KB_QUERY3[Query KB: Competitor Insights]
        EVAL_COMPLEXITY[Evaluate Complexity<br/>ComplexityEvaluator]
        SELECT_TYPE[Select Content Type<br/>ContentTypeSelector]
        CALC_LENGTH[Calculate Length<br/>LengthCalculator]
        CREATE_OUTLINE[Create Detailed Outline<br/>Paragraphs/Sections with Topics]
        SELECT_TONE[Select Tone<br/>ToneSelector]
        PLAN[Content Plan Created<br/>OUT: ContentPlan]
        OUTLINE[Detailed Outline<br/>OUT: List of Paragraphs]
        
        CPA --> KB_QUERY1
        KB_QUERY1 --> KB_QUERY2
        KB_QUERY2 --> KB_QUERY3
        KB_QUERY3 --> EVAL_COMPLEXITY
        EVAL_COMPLEXITY --> SELECT_TYPE
        SELECT_TYPE --> CALC_LENGTH
        CALC_LENGTH --> CREATE_OUTLINE
        CREATE_OUTLINE --> SELECT_TONE
        SELECT_TONE --> PLAN
        CREATE_OUTLINE --> OUTLINE
    end
    
    ROUTE -->|Content Creation| STAGE1
    ROUTE -->|Other| OTHER[Other Agents]
    
    STAGE1 --> STAGE2
    
    subgraph STAGE2["Stage 2: Research Phase"]
        direction TB
        RESEARCH_ORCH[Research Orchestrator<br/>For Each Paragraph]
        
        subgraph PARA_RESEARCH["Research per Paragraph"]
            direction LR
            PARA1[Para 1: Topic & Goals]
            PARA2[Para 2: Topic & Goals]
            PARA3[Para 3: Topic & Goals]
            PARAN[Para n: Topic & Goals]
            
            R1[Research Para 1<br/>Query KB + Web Search]
            R2[Research Para 2<br/>Query KB + Web Search]
            R3[Research Para 3<br/>Query KB + Web Search]
            RN[Research Para n<br/>Query KB + Web Search]
            
            PARA1 --> R1
            PARA2 --> R2
            PARA3 --> R3
            PARAN --> RN
        end
        
        RESEARCH_RESULTS[Research Results<br/>Per Paragraph State]
        
        RESEARCH_ORCH --> PARA_RESEARCH
        PARA_RESEARCH --> RESEARCH_RESULTS
    end
    
    OUTLINE --> PARA1
    OUTLINE --> PARA2
    OUTLINE --> PARA3
    OUTLINE --> PARAN
    
    STAGE2 --> STAGE3
    
    subgraph STAGE3["Stage 3: Generation Phase"]
        direction TB
        WRITER_ORCH[Content Writer Orchestrator<br/>For Each Paragraph]
        
        subgraph PARA_GEN["Generate per Paragraph"]
            direction LR
            GEN_P1[Generate Para 1<br/>Apply Tone & Guidelines]
            GEN_P2[Generate Para 2<br/>Apply Tone & Guidelines]
            GEN_P3[Generate Para 3<br/>Apply Tone & Guidelines]
            GEN_PN[Generate Para n<br/>Apply Tone & Guidelines]
        end
        
        PARA_CONTENT[Generated Paragraphs<br/>Per Paragraph State]
        SYNTHESIS[Synthesize All Paragraphs<br/>Add Transitions & Coherence]
        CONTENT[Complete Content Piece<br/>OUT: ContentPiece]
        
        WRITER_ORCH --> PARA_GEN
        PARA_GEN --> PARA_CONTENT
        PARA_CONTENT --> SYNTHESIS
        SYNTHESIS --> CONTENT
    end
    
    RESEARCH_RESULTS --> GEN_P1
    RESEARCH_RESULTS --> GEN_P2
    RESEARCH_RESULTS --> GEN_P3
    RESEARCH_RESULTS --> GEN_PN
    PLAN --> GEN_P1
    PLAN --> GEN_P2
    PLAN --> GEN_P3
    PLAN --> GEN_PN
    
    STAGE3 --> STAGE4
    
    subgraph STAGE4["Stage 4: Schema Generation Phase"]
        direction TB
        CSA[Content Schema Agent<br/>.run content]
        GEN_SCHEMA[Generate JSON-LD Schema<br/>Validate Schema]
        SCHEMA[Schema Markup<br/>OUT: Schema]
        
        CSA --> GEN_SCHEMA
        GEN_SCHEMA --> SCHEMA
    end
    
    CONTENT --> CSA
    
    STAGE4 --> STAGE5
    
    subgraph STAGE5["Stage 5: Validation Phase"]
        direction TB
        VALIDATOR[Content Validator Agent<br/>Check Quality & AEO]
        VALIDATION_REPORT[Validation Report]
        
        VALIDATOR --> VALIDATION_REPORT
    end
    
    SCHEMA --> VALIDATOR
    
    STAGE5 --> STAGE6
    
    subgraph STAGE6["Stage 6: Storage Phase"]
        direction TB
        STORE[Store in Knowledge Base<br/>Vector DB + SQL DB]
    end
    
    VALIDATION_REPORT --> STORE
    
    STORE --> RETURN[Return Result<br/>Content + Schema + Rationale]
    
    style PA fill:#4a90e2,stroke:#2c5aa0,stroke-width:3px,color:#fff
    style CPA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style RESEARCH_ORCH fill:#ff9800,stroke:#f57c00,stroke-width:2px,color:#fff
    style WRITER_ORCH fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
    style CSA fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
    style INIT fill:#f5f5f5,stroke:#616161,stroke-width:2px
    style STAGE1 fill:#e3f2fd,stroke:#0277bd,stroke-width:2px
    style STAGE2 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style STAGE3 fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    style STAGE4 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style STAGE5 fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    style STAGE6 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

---

## Workflow Diagrams

### High-Level Content Creation Flow

```mermaid
flowchart LR
    %% ===== Legend =====
    LLM([LLM])
    TOOL[[Tool]]
    KB[(Knowledge Base)]

    %% ===== User & Request =====
    USER((User))
    REQUEST[Content Request<br/>Request State<br/>Topic, FAQs, Goal, Audience]

    USER --> REQUEST
    REQUEST --> LLM

    %% ===== Stage 1: Planning Phase =====
    subgraph STAGE1["Stage 1: Planning Phase"]
        direction LR

        %% ===== Content Plan =====
        subgraph PLAN[Content Plan]
            direction TB

            subgraph PLAN_STATE[Plan State]
                COMPLEXITY[Complexity<br/>Easy/Medium/Hard/Expert]
                TYPE[Content Type<br/>Blog/FAQ/How-To/etc.]
                LENGTH[Length<br/>Word Count Range]
                TONE[Tone & Style<br/>Language Guidelines]
            end

            subgraph OUTLINE_STATE[Detailed Outline State]
                P1[Paragraph 1<br/>Topic & Goals]
                P2[Paragraph 2<br/>Topic & Goals]
                P3[Paragraph 3<br/>Topic & Goals]
                PN[Paragraph n<br/>Topic & Goals]
                CONC[Conclusion<br/>Summary Points]

                P1 --> P2 --> P3 --> PN --> CONC
            end
        end

        %% ===== Planning Process =====
        PLAN_LLM[Planning<br/>LLM]
        KB_QUERY[[Query KB<br/>TOOL]]
        EVAL_COMPLEXITY[[Evaluate<br/>Complexity TOOL]]
        SELECT_TYPE[[Select Type<br/>TOOL]]
        CALC_LENGTH[[Calculate<br/>Length TOOL]]
        CREATE_OUTLINE[[Create<br/>Outline TOOL]]
        SELECT_TONE[[Select<br/>Tone TOOL]]

        PLAN_LLM --> KB_QUERY
        KB_QUERY --> EVAL_COMPLEXITY
        EVAL_COMPLEXITY --> SELECT_TYPE
        SELECT_TYPE --> CALC_LENGTH
        CALC_LENGTH --> CREATE_OUTLINE
        CREATE_OUTLINE --> SELECT_TONE
        SELECT_TONE --> PLAN_STATE
        CREATE_OUTLINE --> OUTLINE_STATE
    end

    LLM --> PLAN_LLM
    KB --> KB_QUERY

    %% ===== Stage 2: Research Phase =====
    subgraph STAGE2["Stage 2: Research Phase"]
        direction LR

        %% ===== Research per Paragraph =====
        subgraph RESEARCH_STATE[Research State]
            direction TB

            R1[Research<br/>Paragraph 1<br/>LLM]
            R2[Research<br/>Paragraph 2<br/>LLM]
            R3[Research<br/>Paragraph 3<br/>LLM]
            RN[Research<br/>Paragraph n<br/>LLM]
        end

        %% ===== Research Tools =====
        KB_SEARCH1[[Search KB<br/>Para 1 TOOL]]
        KB_SEARCH2[[Search KB<br/>Para 2 TOOL]]
        KB_SEARCH3[[Search KB<br/>Para 3 TOOL]]
        KB_SEARCHN[[Search KB<br/>Para n TOOL]]
        WEB_RESEARCH[[Web Research<br/>TOOL]]

        R1 --> KB_SEARCH1
        R2 --> KB_SEARCH2
        R3 --> KB_SEARCH3
        RN --> KB_SEARCHN
        KB_SEARCH1 --> WEB_RESEARCH
        KB_SEARCH2 --> WEB_RESEARCH
        KB_SEARCH3 --> WEB_RESEARCH
        KB_SEARCHN --> WEB_RESEARCH
    end

    %% ===== Connections Outline -> Research =====
    P1 --> R1
    P2 --> R2
    P3 --> R3
    PN --> RN

    KB --> KB_SEARCH1
    KB --> KB_SEARCH2
    KB --> KB_SEARCH3
    KB --> KB_SEARCHN

    %% ===== Stage 3: Generation Phase =====
    subgraph STAGE3["Stage 3: Generation Phase"]
        direction LR

        %% ===== Generate per Paragraph =====
        subgraph GEN_STATE[Content Generation State]
            direction TB

            WRITER1[Generate<br/>Paragraph 1<br/>LLM]
            WRITER2[Generate<br/>Paragraph 2<br/>LLM]
            WRITER3[Generate<br/>Paragraph 3<br/>LLM]
            WRITERN[Generate<br/>Paragraph n<br/>LLM]
            SYNTHESIS[Synthesize<br/>All Paragraphs<br/>LLM]
        end

        %% ===== Generation Tools =====
        GEN_P1[[Generate<br/>Para 1 TOOL]]
        GEN_P2[[Generate<br/>Para 2 TOOL]]
        GEN_P3[[Generate<br/>Para 3 TOOL]]
        GEN_PN[[Generate<br/>Para n TOOL]]
        SYNTHESIS_TOOL[[Synthesize<br/>Content TOOL]]

        WRITER1 --> GEN_P1
        WRITER2 --> GEN_P2
        WRITER3 --> GEN_P3
        WRITERN --> GEN_PN
        GEN_P1 --> SYNTHESIS
        GEN_P2 --> SYNTHESIS
        GEN_P3 --> SYNTHESIS
        GEN_PN --> SYNTHESIS
        SYNTHESIS --> SYNTHESIS_TOOL
    end

    %% ===== Connections Research -> Generation =====
    R1 --> WRITER1
    R2 --> WRITER2
    R3 --> WRITER3
    RN --> WRITERN

    PLAN_STATE --> WRITER1
    PLAN_STATE --> WRITER2
    PLAN_STATE --> WRITER3
    PLAN_STATE --> WRITERN

    %% ===== Stage 4: Schema & Validation Phase =====
    subgraph STAGE4["Stage 4: Schema & Validation Phase"]
        direction LR

        SCHEMA_GEN[Schema Generator<br/>LLM]
        VALIDATOR[Content Validator<br/>LLM]
        GEN_SCHEMA[[Generate<br/>Schema TOOL]]
        VALIDATE[[Validate<br/>Quality TOOL]]

        SCHEMA_GEN --> GEN_SCHEMA
        VALIDATOR --> VALIDATE
    end

    SYNTHESIS_TOOL --> SCHEMA_GEN
    SYNTHESIS_TOOL --> VALIDATOR

    %% ===== Generation -> Output =====
    GEN_SCHEMA --> OUTPUT_STATE
    VALIDATE --> OUTPUT_STATE

    %% ===== Final Output State =====
    subgraph OUTPUT_STATE[Final Output State]
        direction TB
        CONTENT[Content Piece<br/>Complete Article]
        SCHEMA_MARKUP[Schema Markup<br/>JSON-LD]
        RATIONALE[Rationale<br/>Decision Explanations]
    end

    %% ===== Feedback Loop =====
    OUTPUT_STATE -.-> USER

    %% ===== Styling =====
    style LLM fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style TOOL fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style KB fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style USER fill:#c8e6c9,stroke:#1b5e20,stroke-width:3px
    style OUTPUT_STATE fill:#ffcdd2,stroke:#b71c1c,stroke-width:3px
    style STAGE1 fill:#e3f2fd,stroke:#0277bd,stroke-width:2px
    style STAGE2 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style STAGE3 fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    style STAGE4 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
```

### New Content Creation Workflow

```mermaid
flowchart TD
    START([User Request<br/>Topic, FAQs, Goal, Audience]) --> STAGE1
    
    subgraph STAGE1["Stage 1: Planning Phase"]
        direction TB
        CPA[Content Planning Agent]
        KB1[Query KB: Company Context]
        KB2[Query KB: Topic Info]
        KB3[Query KB: Competitors]
        KB4[Query KB: Market Data]
        EVAL[Evaluate Complexity]
        SELECT_TYPE[Select Content Type]
        CALC_LEN[Calculate Length]
        CREATE_OUTLINE[Create Detailed Outline<br/>Paragraphs/Sections]
        TONE[Select Tone]
        PLAN[Content Plan + Rationale]
        OUTLINE[Detailed Outline<br/>Para 1, Para 2, ..., Para n]
        
        CPA --> KB1
        CPA --> KB2
        CPA --> KB3
        CPA --> KB4
        KB1 --> EVAL
        KB2 --> EVAL
        KB3 --> EVAL
        KB4 --> EVAL
        EVAL --> SELECT_TYPE
        SELECT_TYPE --> CALC_LEN
        CALC_LEN --> CREATE_OUTLINE
        CREATE_OUTLINE --> TONE
        TONE --> PLAN
        CREATE_OUTLINE --> OUTLINE
    end
    
    STAGE1 --> STAGE2
    
    subgraph STAGE2["Stage 2: Research Phase"]
        direction TB
        RESEARCH_AGENT[Research Agent<br/>Per Paragraph]
        
        subgraph PARA_RESEARCH["Research per Paragraph"]
            direction LR
            R1[Research Para 1<br/>Query KB + Web]
            R2[Research Para 2<br/>Query KB + Web]
            R3[Research Para 3<br/>Query KB + Web]
            RN[Research Para n<br/>Query KB + Web]
        end
        
        RESEARCH_RESULTS[Research Results<br/>Per Paragraph]
        
        RESEARCH_AGENT --> PARA_RESEARCH
        PARA_RESEARCH --> RESEARCH_RESULTS
    end
    
    OUTLINE --> R1
    OUTLINE --> R2
    OUTLINE --> R3
    OUTLINE --> RN
    
    STAGE2 --> STAGE3
    
    subgraph STAGE3["Stage 3: Generation Phase"]
        direction TB
        WRITER_AGENT[Content Writer Agent<br/>Per Paragraph]
        
        subgraph PARA_GEN["Generate per Paragraph"]
            direction LR
            GEN_P1[Generate Para 1<br/>Apply Tone & Guidelines]
            GEN_P2[Generate Para 2<br/>Apply Tone & Guidelines]
            GEN_P3[Generate Para 3<br/>Apply Tone & Guidelines]
            GEN_PN[Generate Para n<br/>Apply Tone & Guidelines]
        end
        
        SYNTHESIS[Synthesize All Paragraphs<br/>Add Transitions & Coherence]
        CONTENT[Complete Content Piece]
        
        WRITER_AGENT --> PARA_GEN
        PARA_GEN --> SYNTHESIS
        SYNTHESIS --> CONTENT
    end
    
    RESEARCH_RESULTS --> GEN_P1
    RESEARCH_RESULTS --> GEN_P2
    RESEARCH_RESULTS --> GEN_P3
    RESEARCH_RESULTS --> GEN_PN
    PLAN --> GEN_P1
    PLAN --> GEN_P2
    PLAN --> GEN_P3
    PLAN --> GEN_PN
    
    STAGE3 --> STAGE4
    
    subgraph STAGE4["Stage 4: Schema Generation Phase"]
        direction TB
        CSA[Content Schema Agent]
        SCHEMA[Generate JSON-LD Schema]
        
        CSA --> SCHEMA
    end
    
    CONTENT --> CSA
    
    STAGE4 --> STAGE5
    
    subgraph STAGE5["Stage 5: Validation Phase"]
        direction TB
        VALIDATE[Content Validator Agent<br/>Check Quality & AEO]
        
        VALIDATE
    end
    
    SCHEMA --> VALIDATE
    
    STAGE5 --> STAGE6
    
    subgraph STAGE6["Stage 6: Storage Phase"]
        direction TB
        STORE[Store in KB<br/>Vector DB + SQL DB]
    end
    
    VALIDATE --> STORE
    
    STAGE6 --> OUTPUT([Final Output<br/>Content + Schema + Rationale])
    
    style CPA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style RESEARCH_AGENT fill:#ff9800,stroke:#f57c00,stroke-width:2px,color:#fff
    style WRITER_AGENT fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
    style CSA fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
    style STAGE1 fill:#e3f2fd,stroke:#0277bd,stroke-width:2px
    style STAGE2 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style STAGE3 fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    style STAGE4 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style STAGE5 fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    style STAGE6 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### Content Enrichment Workflow

```mermaid
flowchart TD
    START([User Request<br/>Existing Content URL]) --> STAGE1
    
    subgraph STAGE1["Stage 1: Analysis Phase"]
        direction TB
        ANALYZE[Content Analyzer]
        EXTRACT[Extract Topics/FAQs]
        GAPS[Identify Gaps]
        QUALITY[Assess Quality]
        
        ANALYZE --> EXTRACT
        EXTRACT --> GAPS
        GAPS --> QUALITY
    end
    
    STAGE1 --> STAGE2
    
    subgraph STAGE2["Stage 2: Planning Phase"]
        direction TB
        CPA[Content Planning Agent]
        PLAN[Create Enrichment Plan]
        
        CPA --> PLAN
    end
    
    STAGE2 --> STAGE3
    
    subgraph STAGE3["Stage 3: Generation Phase"]
        direction TB
        CWA[Content Writer Agent]
        GEN_NEW[Generate New Sections]
        INTEGRATE[Integrate with Existing]
        
        CWA --> GEN_NEW
        GEN_NEW --> INTEGRATE
    end
    
    STAGE3 --> STAGE4
    
    subgraph STAGE4["Stage 4: Schema Update Phase"]
        direction TB
        CSA[Content Schema Agent]
        UPDATE[Update Schema]
        
        CSA --> UPDATE
    end
    
    STAGE4 --> STAGE5
    
    subgraph STAGE5["Stage 5: Storage Phase"]
        direction TB
        STORE[Store Updated Content]
    end
    
    STAGE5 --> OUTPUT([Enriched Content])
    
    style ANALYZE fill:#ff9800,stroke:#f57c00,stroke-width:2px,color:#fff
    style CPA fill:#7b68ee,stroke:#5a4fcf,stroke-width:2px,color:#fff
    style CWA fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
    style STAGE1 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style STAGE2 fill:#e3f2fd,stroke:#0277bd,stroke-width:2px
    style STAGE3 fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    style STAGE4 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style STAGE5 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

### Knowledge Base Update Workflow

```mermaid
flowchart TD
    START([Input Processing Trigger]) --> STAGE1
    
    subgraph STAGE1["Stage 1: Data Extraction Phase"]
        direction TB
        COMPANY[Company Context Analyzer]
        CONTENT[Content Analyzer]
        COMPETITOR[Competitor Analyzer]
        MARKET[Market Analyzer]
        EXTRACT1[Extract Company Data]
        EXTRACT2[Extract Content Data]
        EXTRACT3[Extract Competitor Data]
        EXTRACT4[Extract Market Data]
        
        COMPANY --> EXTRACT1
        CONTENT --> EXTRACT2
        COMPETITOR --> EXTRACT3
        MARKET --> EXTRACT4
    end
    
    STAGE1 --> STAGE2
    
    subgraph STAGE2["Stage 2: Storage Phase"]
        direction TB
        KM[Knowledge Manager]
        VECTOR[Store in Vector DB<br/>Generate Embeddings]
        SQL[Store in SQL DB<br/>Structured Data]
        
        EXTRACT1 --> KM
        EXTRACT2 --> KM
        EXTRACT3 --> KM
        EXTRACT4 --> KM
        KM --> VECTOR
        KM --> SQL
    end
    
    STAGE2 --> STAGE3
    
    subgraph STAGE3["Stage 3: Version Control Phase"]
        direction TB
        VERSION[Update Version Control]
        
        VECTOR --> VERSION
        SQL --> VERSION
    end
    
    STAGE3 --> COMPLETE([Knowledge Base Updated])
    
    style KM fill:#50c878,stroke:#3a9d5f,stroke-width:2px,color:#fff
    style VECTOR fill:#2196f3,stroke:#1976d2,stroke-width:2px,color:#fff
    style SQL fill:#2196f3,stroke:#1976d2,stroke-width:2px,color:#fff
    style STAGE1 fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style STAGE2 fill:#e3f2fd,stroke:#0277bd,stroke-width:2px
    style STAGE3 fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
```

---

## Tool System

### Tool Categories

```
┌─────────────────────────────────────────────────────────────┐
│                    Tool Categories                           │
└─────────────────────────────────────────────────────────────┘

1. Knowledge Base Tools
   ├── knowledge_base_tool
   └── knowledge_search_tool

2. Content Guidelines Tools
   ├── complexity_evaluator_tool
   ├── content_type_selector_tool
   ├── tone_selector_tool
   ├── length_calculator_tool
   └── quality_validator_tool

3. Crawling Tools
   ├── company_content_crawler
   ├── competitor_crawler
   ├── paa_crawler (People Also Ask)
   ├── trends_crawler (Google Trends)
   └── market_research_crawler

4. Content Tools
   ├── content_quality_tool
   ├── schema_generator_tool
   └── schema_validator_tool

5. Research Tools (Reused from AEOContentCreation)
   ├── web_searcher
   ├── web_fetcher
   └── archive_searcher

6. Browser Tools (Reused from AEOContentCreation)
   ├── auto_browser_use_tool
   └── custom_browser
```

### Tool Registration System

```
┌─────────────────────────────────────────────────────────────┐
│                  Tool Registry Flow                          │
└─────────────────────────────────────────────────────────────┘

Tool Definition
    │
    │ @TOOL.register_module(name="knowledge_base_tool")
    │ class KnowledgeBaseTool(AsyncTool):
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

### Model Assignment Strategy

**Content Planning Agent:**
- Primary: GPT-4.1 (for planning decisions)
- Alternative: Claude 3.7 Sonnet Thinking (for complex reasoning)

**Content Writer Agent:**
- Primary: Claude 3.7 Sonnet Thinking (for high-quality generation)
- Alternative: GPT-4.1 (for faster generation)

**Content Schema Agent:**
- Primary: GPT-4.1 (for structured output)
- Alternative: GPT-4o (for accuracy)

**Content Validator Agent:**
- Primary: Claude 3.7 Sonnet Thinking (for thorough analysis)
- Alternative: GPT-4.1 (for faster validation)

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
            - Content plan
            - Generated content
            - Schema markup
            - Rationale
```

### Memory Flow During Content Creation

```
┌─────────────────────────────────────────────────────────────┐
│          Memory Updates During Content Creation              │
└─────────────────────────────────────────────────────────────┘

1. Initialization
   │
   ├── SystemPromptStep added
   ├── UserPromptStep added
   └── TaskStep added (content creation request)
   
2. Content Planning Phase
   │
   ├── ActionStep created
   │   ├── Query knowledge base
   │   ├── Evaluate complexity
   │   ├── Select content type
   │   └── Create plan
   │
   └── State updated with content plan
   
3. Content Generation Phase
   │
   ├── ActionStep created
   │   ├── Query knowledge base for examples
   │   ├── Generate content
   │   └── Apply guidelines
   │
   └── State updated with generated content
   
4. Schema Generation Phase
   │
   ├── ActionStep created
   │   ├── Analyze content
   │   ├── Generate schema
   │   └── Validate schema
   │
   └── State updated with schema markup
   
5. Final Answer
   │
   └── FinalAnswerStep added with complete result
       (Content + Schema + Rationale)
```

### Mermaid Diagram: Memory Flow

```mermaid
flowchart TD
    START([Agent Initialization]) --> INIT[Add Initial Steps]
    INIT --> SYS[SystemPromptStep]
    INIT --> USER[UserPromptStep]
    INIT --> TASK[TaskStep<br/>Content Creation Request]
    
    TASK --> PLAN[Planning Phase]
    
    PLAN --> PLAN_ACTION[Create ActionStep]
    PLAN_ACTION --> PLAN_KB[Query Knowledge Base]
    PLAN_ACTION --> PLAN_EVAL[Evaluate Complexity]
    PLAN_ACTION --> PLAN_TYPE[Select Content Type]
    PLAN_ACTION --> PLAN_CREATE[Create Plan]
    
    PLAN_CREATE --> PLAN_STATE[Update State<br/>Store Content Plan]
    
    PLAN_STATE --> WRITE[Writing Phase]
    
    WRITE --> WRITE_ACTION[Create ActionStep]
    WRITE_ACTION --> WRITE_KB[Query KB for Examples]
    WRITE_ACTION --> WRITE_GEN[Generate Content]
    WRITE_ACTION --> WRITE_APPLY[Apply Guidelines]
    
    WRITE_APPLY --> WRITE_STATE[Update State<br/>Store Generated Content]
    
    WRITE_STATE --> SCHEMA[Schema Phase]
    
    SCHEMA --> SCHEMA_ACTION[Create ActionStep]
    SCHEMA_ACTION --> SCHEMA_GEN[Generate Schema]
    SCHEMA_ACTION --> SCHEMA_VAL[Validate Schema]
    
    SCHEMA_VAL --> SCHEMA_STATE[Update State<br/>Store Schema]
    
    SCHEMA_STATE --> FINAL[Add FinalAnswerStep<br/>Content + Schema + Rationale]
    
    FINAL --> END([Execution Complete])
    
    style START fill:#90EE90
    style END fill:#FFB6C1
    style PLAN_ACTION fill:#FFE4B5
    style WRITE_ACTION fill:#FFE4B5
    style SCHEMA_ACTION fill:#FFE4B5
    style PLAN_STATE fill:#E6E6FA
    style WRITE_STATE fill:#E6E6FA
    style SCHEMA_STATE fill:#E6E6FA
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
├── config_content_creation.py # Content creation config
│   ├── knowledge_base_config
│   │   ├── vector_db settings
│   │   ├── sql_db settings
│   │   └── cache settings
│   ├── content_planning_agent_config
│   ├── content_writer_agent_config
│   ├── content_schema_agent_config
│   ├── content_validator_agent_config
│   ├── input_processing_config
│   └── content_guidelines_config
│
└── [existing configs remain unchanged]
```

### Configuration Flow

```
┌─────────────────────────────────────────────────────────────┐
│              Configuration Loading Process                    │
└─────────────────────────────────────────────────────────────┘

Command Line Args
    │
    │ --config configs/config_content_creation.py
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
│  - knowledge_base   │
│  - agent_configs    │
│  - model_configs    │
│  - tool_configs     │
└──────────┬──────────┘
           │
           │ Used by
           ▼
┌─────────────────────┐
│  create_agent()     │
│  - Reads config     │
│  - Builds agents    │
│  - Initializes KB   │
└─────────────────────┘
```

### Mermaid Diagram: Configuration Flow

```mermaid
flowchart LR
    CMD[Command Line Args<br/>--config<br/>--cfg-options] --> PARSER[Config Parser<br/>mmengine]
    PARSER --> MERGE[Loads and Merges]
    MERGE --> CONFIG[Config Object<br/>config.py<br/><br/>- knowledge_base<br/>- agent_configs<br/>- model_configs<br/>- tool_configs]
    CONFIG --> CREATE[create_agent<br/>Reads config<br/>Builds agents<br/>Initializes KB]
    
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
│   ├── config_content_creation.py  # NEW
│   └── [existing configs]
│
├── src/                       # Source code
│   │
│   ├── knowledge_base/         # NEW MODULE
│   │   ├── __init__.py
│   │   ├── vector_db.py
│   │   ├── sql_db.py
│   │   ├── knowledge_manager.py
│   │   ├── embeddings.py
│   │   └── schemas.py
│   │
│   ├── input_processing/     # NEW MODULE
│   │   ├── __init__.py
│   │   ├── company_context_analyzer.py
│   │   ├── content_analyzer.py
│   │   ├── competitor_analyzer.py
│   │   ├── topic_definer.py
│   │   ├── market_analyzer.py
│   │   └── processors.py
│   │
│   ├── content_guidelines/    # NEW MODULE
│   │   ├── __init__.py
│   │   ├── complexity_evaluator.py
│   │   ├── content_type_selector.py
│   │   ├── tone_selector.py
│   │   ├── length_calculator.py
│   │   ├── quality_validator.py
│   │   ├── structure_patterns.py
│   │   └── guidelines_data.py
│   │
│   ├── agent/                 # Agent implementations
│   │   ├── __init__.py
│   │   ├── agent.py          # Agent factory functions
│   │   │
│   │   ├── content_planning_agent/  # NEW AGENT
│   │   │   ├── __init__.py
│   │   │   ├── content_planning_agent.py
│   │   │   └── prompts/
│   │   │       └── content_planning_agent.yaml
│   │   │
│   │   ├── content_writer_agent/    # NEW AGENT
│   │   │   ├── __init__.py
│   │   │   ├── content_writer_agent.py
│   │   │   └── prompts/
│   │   │       └── content_writer_agent.yaml
│   │   │
│   │   ├── content_schema_agent/    # NEW AGENT
│   │   │   ├── __init__.py
│   │   │   ├── content_schema_agent.py
│   │   │   └── prompts/
│   │   │       └── content_schema_agent.yaml
│   │   │
│   │   ├── content_validator_agent/ # NEW AGENT
│   │   │   ├── __init__.py
│   │   │   ├── content_validator_agent.py
│   │   │   └── prompts/
│   │   │       └── content_validator_agent.yaml
│   │   │
│   │   └── [existing agents remain unchanged]
│   │
│   ├── base/                  # Base agent classes (reused)
│   │   ├── async_multistep_agent.py
│   │   ├── multistep_agent.py
│   │   ├── tool_calling_agent.py
│   │   └── code_agent.py
│   │
│   ├── tools/                 # Tool implementations
│   │   ├── tools.py           # Tool base classes
│   │   ├── knowledge_base_tool.py      # NEW TOOL
│   │   ├── company_content_crawler.py  # NEW TOOL
│   │   ├── competitor_crawler.py       # NEW TOOL
│   │   ├── paa_crawler.py              # NEW TOOL
│   │   ├── trends_crawler.py           # NEW TOOL
│   │   ├── market_research_crawler.py  # NEW TOOL
│   │   └── [existing tools remain unchanged]
│   │
│   ├── models/                # Model abstractions (reused)
│   │   ├── models.py          # Model manager
│   │   ├── base.py            # Base model interface
│   │   ├── openaillm.py
│   │   ├── anthropicllm.py
│   │   ├── googlellm.py
│   │   ├── hfllm.py
│   │   └── litellm.py
│   │
│   ├── memory/                # Memory management (reused)
│   │   └── memory.py
│   │
│   ├── config/                # Configuration system (reused)
│   │   └── cfg.py
│   │
│   ├── logger/                # Logging system (reused)
│   │   ├── logger.py
│   │   └── monitor.py
│   │
│   ├── registry.py            # Registry system (reused)
│   └── utils/                 # Utility functions (reused)
│
├── examples/                   # Usage examples
│   ├── run_content_creation.py  # NEW EXAMPLE
│   └── [existing examples]
│
└── docs/                      # Documentation
    └── 4.content_creation/
        ├── content_creation.md
        ├── content_creation_system_design.md
        ├── system_architecture.md  # This file
        └── [other docs]
```

---

## Paragraph-Level Processing Details

### Research Phase Per Paragraph

**Process:**
For each paragraph in the detailed outline:
1. **Extract Paragraph Context**: Topic, research goals, key points to cover
2. **Query Knowledge Base**: Search for paragraph-specific context:
   - Company examples related to paragraph topic
   - Related content pieces
   - Domain knowledge specific to paragraph topic
3. **Web Research**: Conduct targeted web research:
   - Search for paragraph topic
   - Gather supporting data and references
   - Find relevant examples and case studies
4. **Collect Results**: Store research results per paragraph:
   - Knowledge base findings
   - Web research findings
   - Examples and references
   - Supporting data

**State Management:**
- Maintain research state per paragraph
- Store research results with paragraph ID
- Enable parallel research for multiple paragraphs

### Generation Phase Per Paragraph

**Process:**
For each paragraph:
1. **Retrieve Research**: Get research results for the paragraph
2. **Apply Plan**: Use content plan (complexity, tone, guidelines)
3. **Generate Content**: Create paragraph content:
   - Follow paragraph topic and goals
   - Apply appropriate tone and language style
   - Include examples and citations from research
   - Ensure quality and depth per complexity level
   - Meet target word count for paragraph
4. **Quality Check**: Verify paragraph meets guidelines
5. **Store Generated Paragraph**: Save paragraph content with metadata

**State Management:**
- Maintain generation state per paragraph
- Store generated paragraph content with paragraph ID
- Track word count and quality metrics per paragraph

### Synthesis Phase

**Process:**
After all paragraphs are generated:
1. **Collect All Paragraphs**: Retrieve all generated paragraphs in order
2. **Add Transitions**: Create smooth transitions between paragraphs:
   - Ensure logical flow
   - Add connecting sentences
   - Maintain coherence
3. **Final Formatting**: Apply final structure:
   - Organize sections
   - Format headings and subheadings
   - Add internal links
   - Ensure overall structure compliance
4. **Coherence Check**: Verify overall coherence and flow
5. **Complete Content**: Final content piece ready for schema generation

**Benefits:**
- Each paragraph receives focused attention
- Research is targeted and relevant
- Quality can be verified per paragraph
- Easier to improve individual sections
- Better alignment with content creation guidelines

---

## Key Design Patterns

### 1. Registry Pattern
- **Purpose**: Dynamic registration of agents and tools
- **Implementation**: `src/registry.py` (reused from AEOContentCreation)
- **Usage**: `@AGENT.register_module()` or `@TOOL.register_module()`

### 2. Factory Pattern
- **Purpose**: Agent creation based on configuration
- **Implementation**: `create_agent()`, `build_agent()` (reused from AEOContentCreation)
- **Benefits**: Decouples agent creation from usage

### 3. Facade Pattern
- **Purpose**: Unified interface for knowledge base operations
- **Implementation**: `KnowledgeManager` class
- **Benefits**: Hides complexity of vector + SQL database management

### 4. Strategy Pattern
- **Purpose**: Interchangeable model providers and guideline evaluators
- **Implementation**: Model interface with multiple implementations, guideline evaluators
- **Benefits**: Easy to add new LLM providers or guideline strategies

### 5. Template Method Pattern
- **Purpose**: ReAct loop implementation
- **Implementation**: `AsyncMultiStepAgent._step()` defines skeleton (reused from AEOContentCreation)
- **Benefits**: Consistent execution flow across agents

### 6. Singleton Pattern
- **Purpose**: Single instance of model manager, registry, and knowledge manager
- **Implementation**: `ModelManager`, `Registry`, `KnowledgeManager`
- **Benefits**: Shared state management

---

## Extension Points

### Adding a New Content Creation Agent

1. **Create Agent Class**
   ```python
   # src/agent/my_content_agent/my_content_agent.py
   from src.agent.general_agent import GeneralAgent
   from src.registry import AGENT
   
   @AGENT.register_module(name="my_content_agent")
   class MyContentAgent(GeneralAgent):
       # Custom implementation
   ```

2. **Create Prompt Template**
   ```yaml
   # src/agent/my_content_agent/prompts/my_content_agent.yaml
   system_prompt: "..."
   user_prompt: "..."
   ```

3. **Add Configuration**
   ```python
   # configs/config_content_creation.py
   my_content_agent_config = dict(
       type="my_content_agent",
       name="my_content_agent",
       model_id="claude-3.7-sonnet-thinking",
       tools=["knowledge_base_tool", "other_tools"],
   )
   ```

### Adding a New Knowledge Base Tool

1. **Create Tool Class**
   ```python
   # src/tools/my_kb_tool.py
   from src.tools import AsyncTool
   from src.registry import TOOL
   
   @TOOL.register_module(name="my_kb_tool")
   class MyKBTool(AsyncTool):
       name = "my_kb_tool"
       description = "Tool description"
       
       async def __call__(self, arg1: str) -> str:
           # Implementation
           return result
   ```

2. **Add to Agent Config**
   ```python
   agent_config = dict(
       tools=["my_kb_tool", ...]
   )
   ```

---

## Summary

The Content Creation System follows a hierarchical, modular architecture:

1. **Layered Design**: Clear separation between application, knowledge base, agent, tool, and model layers
2. **Hierarchical Agents**: Planning Agent coordinates Content Planning Agent, which coordinates specialized content agents
3. **Persistent Knowledge Base**: Vector + SQL database for semantic search and structured queries
4. **Extensible System**: Registry-based registration for easy extension
5. **Unified Interfaces**: Consistent interfaces for models, tools, and knowledge base
6. **Async Execution**: Full async support for efficient concurrent operations
7. **Configuration-Driven**: Flexible configuration system for different use cases

This architecture enables:
- **Scalability**: Easy to add new agents, tools, and knowledge base collections
- **Maintainability**: Clear separation of concerns
- **Flexibility**: Supports both new content creation and enrichment workflows
- **Performance**: Async execution and parallel tool calls
- **Extensibility**: Well-defined extension points
- **Reusability**: Leverages existing AEOContentCreation components

---

## Related Documentation

- [Content Creation System Design](./content_creation_system_design.md) - Detailed technical design
- [Content Creation Requirements](./content_creation.md) - Business requirements
- [Multi-Agent Architecture Discussion](./multi_agent_architecture_discussion.md) - Architecture exploration
- [AEOContentCreation System Architecture](../../deep_research/system_architecture.md) - Base system architecture

