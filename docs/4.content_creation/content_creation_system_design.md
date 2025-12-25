# Content Creation System - Technical Design Document

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Requirements Analysis](#requirements-analysis)
3. [Solution Architecture](#solution-architecture)
4. [System Design](#system-design)
5. [Project Structure](#project-structure)
6. [New Agents Design](#new-agents-design)
7. [New Modules Design](#new-modules-design)
8. [Data Models](#data-models)
9. [Workflows](#workflows)
10. [Implementation Plan](#implementation-plan)
11. [Migration Strategy](#migration-strategy)
12. [Testing Strategy](#testing-strategy)

---

## Executive Summary

This document describes the technical design for adapting the AEOContentCreation framework to support AI-driven blog content creation. The system will enable automated content generation that adheres to AEO (Answer Engine Optimization) guidelines, brand voice, and business objectives.

**Key Objectives:**
- Transform AEOContentCreation from a research-focused system to a content creation platform
- Implement persistent knowledge base for company context, competitor data, and market insights
- Create specialized agents for content planning, writing, and validation
- Support both new content creation and existing content enrichment workflows

**Key Challenges:**
- Building persistent knowledge base (current system is session-only)
- Implementing content creation guidelines as structured rules
- Integrating multiple data sources (company data, competitors, market analysis)
- Ensuring content quality and AEO compliance

**Content Generation Approach:**
The system uses a **step-by-step generation approach** (Outline → Research → Generate per Paragraph → Synthesize) rather than generating full content at once. This approach ensures:
- Better quality control for each section
- Targeted research per paragraph for accuracy and depth
- Easier compliance with content creation guidelines per section
- Better scalability for long-form content
- More opportunities to leverage knowledge base effectively
- Flexibility to improve individual sections without full regeneration

---

## Requirements Analysis

### 1. Functional Requirements

#### 1.1 Knowledge Base Requirements
- **FR-KB-001**: System must maintain a persistent knowledge base containing:
  - Company context and content analysis
  - Core topics and complexity mappings
  - Competitor insights and analysis
  - Market analysis data
  - Existing content inventory
  - Brand guidelines and domain knowledge

- **FR-KB-002**: Knowledge base must support:
  - Semantic search (vector similarity)
  - Structured queries (SQL)
  - Incremental updates
  - Version control

- **FR-KB-003**: Agents must access knowledge base without re-learning information from scratch

#### 1.2 Content Creation Requirements
- **FR-CC-001**: System must support two modes:
  - New content creation
  - Existing content enrichment

- **FR-CC-002**: Content creation must follow guidelines for:
  - Topic complexity evaluation (Easy/Medium/Hard/Expert)
  - Content type selection (Blog/FAQ/How-To/Case Study/etc.)
  - Content length determination
  - Language and tone adaptation
  - Structure and outline generation
  - Quality and clarity standards

- **FR-CC-003**: Generated content must include:
  - Complete content piece
  - Markup schema (JSON-LD)
  - Supporting rationale (complexity, audience, goals, structure reasoning)

#### 1.3 Input Processing Requirements
- **FR-IP-001**: System must process inputs from:
  - Business teams (manual input)
  - Recommendation Agent (automated suggestions)
  - Content gaps identified by analysis

- **FR-IP-002**: Input processing must gather:
  - Company context and content analysis
  - Competitor analysis (direct and content competitors)
  - Core topic definition
  - Market analysis data
  - Current site AEO performance

#### 1.4 Data Collection Requirements
- **FR-DC-001**: System must crawl and store:
  - Company website content
  - Competitor content
  - Google PAA (People Also Ask) questions
  - Google Trends data
  - Market research reports
  - Industry data

### 2. Non-Functional Requirements

#### 2.1 Performance
- **NFR-PERF-001**: Knowledge base queries must complete in < 500ms
- **NFR-PERF-002**: Content generation must complete in < 5 minutes for standard articles
- **NFR-PERF-003**: System must support concurrent content creation tasks

#### 2.2 Scalability
- **NFR-SCAL-001**: Knowledge base must scale to 100K+ documents
- **NFR-SCAL-002**: System must handle 50+ concurrent content creation tasks

#### 2.3 Reliability
- **NFR-REL-001**: System must have 99% uptime
- **NFR-REL-002**: Data loss must be < 0.1%

#### 2.4 Maintainability
- **NFR-MAIN-001**: Code must follow existing AEOContentCreation patterns
- **NFR-MAIN-002**: New modules must be modular and testable

---

## Solution Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Application Layer                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │   main.py    │  │  examples/   │  │  configs/    │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│              Knowledge Base Layer (NEW)                              │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Vector Database (ChromaDB/Qdrant)                           │  │
│  │  - Semantic search for content, topics, FAQs                │  │
│  │  - Embeddings for similarity matching                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  SQL Database (PostgreSQL/SQLite)                            │  │
│  │  - Structured data: topics, competitors, metrics            │  │
│  │  - Relationships and metadata                                │  │
│  └──────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Knowledge Manager API                                        │  │
│  │  - Unified interface for all knowledge operations            │  │
│  │  - Caching layer                                              │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Agent Layer                                       │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │         Content Planning Agent (Top-Level Coordinator)      │  │
│  │  - Orchestrates content creation workflow                   │  │
│  │  - Accesses knowledge base                                  │  │
│  │  - Coordinates specialized agents                          │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                          │                                          │
│        ┌─────────────────┼─────────────────┐                    │
│        ▼                 ▼                 ▼                      │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                  │
│  │  Input   │    │ Content  │    │ Research │                  │
│  │Processing│    │ Creation │    │ Agents   │                  │
│  │ Agents   │    │ Agents   │    │(Adapted) │                  │
│  └──────────┘    └──────────┘    └──────────┘                  │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Tool Layer                                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │ Crawling │  │ Analysis │  │ Content │  │ Research │         │
│  │  Tools  │  │  Tools   │  │  Tools  │  │  Tools   │         │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘         │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Model Layer                                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │  OpenAI  │  │ Anthropic│  │  Google  │  │  Local   │         │
│  │   API    │  │   API    │  │   API    │  │  vLLM    │         │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘         │
└─────────────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

```
User Request
    │
    ▼
Content Planning Agent
    │
    ├──► Query Knowledge Base (Company Context, Topics, Competitors)
    │
    ├──► Input Processing Agents (if needed)
    │    ├──► Company Context Analyzer
    │    ├──► Content Analyzer
    │    ├──► Competitor Analyzer
    │    └──► Market Analyzer
    │
    ├──► Content Planning Decision
    │    ├──► Evaluate Complexity
    │    ├──► Select Content Type
    │    ├──► Determine Length
    │    └──► Create Detailed Outline
    │        └──► Paragraph List (Para 1, Para 2, ..., Para n)
    │
    ├──► Research Phase (For Each Paragraph)
    │    ├──► Query KB (paragraph-specific)
    │    ├──► Web Research (paragraph topic)
    │    └──► Collect Research Results
    │
    ├──► Generation Phase (For Each Paragraph)
    │    ├──► Generate Paragraph Content
    │    ├──► Apply Tone & Guidelines
    │    └──► Ensure Quality per Paragraph
    │
    ├──► Synthesis Phase
    │    ├──► Combine All Paragraphs
    │    ├──► Add Transitions
    │    └──► Ensure Coherence
    │
    ├──► Schema Generator Agent
    │    └──► Generate Markup Schema
    │
    ├──► Content Validator Agent (Optional)
    │    └──► Validate Quality & AEO
    │
    └──► Return Complete Content + Schema + Rationale
```

---

## System Design

### 1. Knowledge Base Design

#### 1.1 Vector Database Schema

**Collections:**
- `company_content`: Company's existing content pieces
- `competitor_content`: Competitor content for analysis
- `topics`: Core topics and subtopics
- `faqs`: Frequently asked questions
- `market_insights`: Market analysis data

**Embedding Strategy:**
- Use text-embedding-3-large or similar for semantic search
- Store embeddings with metadata (topic, complexity, audience, etc.)

#### 1.2 SQL Database Schema

**Tables:**
- `companies`: Company information
- `topics`: Topic definitions with complexity, audience mappings
- `content_pieces`: Generated content inventory
- `competitors`: Competitor information
- `competitor_content`: Competitor content analysis
- `market_data`: Market analysis results
- `content_metrics`: AEO performance metrics
- `knowledge_base_versions`: Version control for knowledge updates

#### 1.3 Knowledge Manager API

**Solution Approach:**

The Knowledge Manager provides a unified interface for all knowledge base operations. It abstracts away the complexity of managing both vector and SQL databases, providing a single API for agents to access knowledge.

**Key Capabilities:**
- **Get Company Context**: Retrieves comprehensive company information including industry, products, customer segments, content themes, and expertise areas from the knowledge base
- **Get Topic Info**: Fetches topic information including complexity level, target audience mappings, related FAQs, and keywords
- **Get Competitor Insights**: Retrieves competitor analysis data for a given topic, including content volume, formats used, and performance metrics
- **Search Similar Content**: Performs semantic search to find similar content pieces using vector similarity matching
- **Get Content Guidelines**: Returns structured content creation guidelines including complexity mappings, content type rules, tone matrix, and length guidelines
- **Store Content**: Persists generated content to both vector database (for semantic search) and SQL database (for structured queries)
- **Update Knowledge Base**: Handles incremental updates to the knowledge base with version control tracking

**Implementation Strategy:**
- Acts as a facade pattern, hiding internal database complexity
- Implements caching layer to improve query performance
- Provides async/await interface for non-blocking operations
- Handles errors gracefully with fallback mechanisms

### 2. Agent Design Patterns

All new agents follow the existing AEOContentCreation pattern:
- Inherit from `GeneralAgent` or `AsyncMultiStepAgent`
- Use YAML prompt templates
- Support tool calling
- Maintain conversation memory
- Return structured results

---

## Project Structure

### New Directory Structure

```
AEOContentCreation/
├── src/
│   ├── knowledge_base/                    # NEW MODULE
│   │   ├── __init__.py
│   │   ├── vector_db.py                   # Vector database interface
│   │   ├── sql_db.py                      # SQL database interface
│   │   ├── knowledge_manager.py           # Unified knowledge API
│   │   ├── embeddings.py                   # Embedding utilities
│   │   └── schemas.py                     # Data models
│   │
│   ├── input_processing/                  # NEW MODULE
│   │   ├── __init__.py
│   │   ├── company_context_analyzer.py
│   │   ├── content_analyzer.py
│   │   ├── competitor_analyzer.py
│   │   ├── topic_definer.py
│   │   ├── market_analyzer.py
│   │   └── processors.py                  # Base processor class
│   │
│   ├── content_guidelines/                 # NEW MODULE
│   │   ├── __init__.py
│   │   ├── complexity_evaluator.py
│   │   ├── content_type_selector.py
│   │   ├── tone_selector.py
│   │   ├── length_calculator.py
│   │   ├── quality_validator.py
│   │   ├── structure_patterns.py
│   │   └── guidelines_data.py            # Structured guideline data
│   │
│   ├── agent/
│   │   ├── content_planning_agent/         # NEW AGENT
│   │   │   ├── __init__.py
│   │   │   ├── content_planning_agent.py
│   │   │   └── prompts/
│   │   │       └── content_planning_agent.yaml
│   │   │
│   │   ├── content_writer_agent/           # NEW AGENT
│   │   │   ├── __init__.py
│   │   │   ├── content_writer_agent.py
│   │   │   └── prompts/
│   │   │       └── content_writer_agent.yaml
│   │   │
│   │   ├── content_schema_agent/           # NEW AGENT
│   │   │   ├── __init__.py
│   │   │   ├── content_schema_agent.py
│   │   │   └── prompts/
│   │   │       └── content_schema_agent.yaml
│   │   │
│   │   ├── content_validator_agent/        # NEW AGENT (Optional)
│   │   │   ├── __init__.py
│   │   │   ├── content_validator_agent.py
│   │   │   └── prompts/
│   │   │       └── content_validator_agent.yaml
│   │   │
│   │   └── [existing agents remain unchanged]
│   │
│   └── tools/
│       ├── company_content_crawler.py      # NEW TOOL
│       ├── competitor_crawler.py           # NEW TOOL
│       ├── paa_crawler.py                  # NEW TOOL (People Also Ask)
│       ├── trends_crawler.py               # NEW TOOL (Google Trends)
│       ├── market_research_crawler.py      # NEW TOOL
│       ├── knowledge_base_tool.py          # NEW TOOL (Knowledge base access)
│       └── [existing tools remain unchanged]
│
├── configs/
│   ├── config_content_creation.py          # NEW CONFIG
│   └── [existing configs remain unchanged]
│
├── docs/
│   └── 4.content_creation/
│       ├── content_creation.md             # Existing requirements
│       ├── content_creation_system_design.md  # This document
│       └── [other existing docs]
│
└── [existing files remain unchanged]
```

---

## New Agents Design

### 1. Content Planning Agent

**Purpose:** Top-level orchestrator for content creation workflow

**Responsibilities:**
- Receive content creation requests
- Query knowledge base for context
- Coordinate input processing if needed
- Make planning decisions (complexity, type, length, tone)
- **Create detailed outline** with paragraphs/sections:
  - Break down content into logical paragraphs/sections
  - Define topic and research goals for each paragraph
  - Assign target word count per paragraph
  - Determine paragraph sequence and flow
- Delegate to specialized agents (Research → Generation → Schema → Validation)
- Generate rationale

**Input Structure:**
- **Mode**: Either "new" for creating new content or "enrichment" for improving existing content
- **Topic**: The main topic or subject matter for the content
- **FAQs**: List of frequently asked questions that need to be addressed in the content
- **Business Goal**: Primary objective (Visibility, Education, Conversion, Compliance, or Thought Leadership)
- **Target Audience**: Intended audience group (Customers, Business Partners, Investors, etc.)
- **Existing Content**: Optional URL or content text if enriching existing content
- **Additional Context**: Optional dictionary containing any extra requirements, constraints, or business triggers

**Output Structure:**
- **Plan**: Contains all planning decisions including:
  - Complexity level (Easy, Medium, Hard, or Expert)
  - Content type (Blog Post, FAQ, How-To Guide, Case Study, etc.)
  - Target word count range (total)
  - Appropriate tone and language style
- **Detailed Outline**: List of paragraphs/sections, each containing:
  - Paragraph number and title/topic
  - Research goals for the paragraph
  - Key points to cover
  - Target word count for the paragraph
  - Related FAQs to address
- **Rationale**: Detailed explanations for each decision:
  - Why this complexity level was chosen
  - Why this content type is appropriate
  - How the outline structure supports user intent
  - How the audience needs are addressed
  - How the plan aligns with business goals
- **Next Steps**: List of actions to be taken by subsequent agents (Research → Generate → Schema → Validate)

**Tools:**
- `knowledge_base_tool`: Query knowledge base
- `complexity_evaluator_tool`: Evaluate topic complexity
- `content_type_selector_tool`: Select appropriate content type
- `outline_generator_tool`: Generate detailed outline with paragraphs/sections
- `length_calculator_tool`: Calculate content length
- `tone_selector_tool`: Select appropriate tone

**Prompt Template Approach:**

The agent uses YAML-based prompt templates following the existing AEOContentCreation pattern. The system prompt defines the agent's role and responsibilities, while the user prompt provides the specific task context.

**System Prompt Responsibilities:**
- Establishes the agent as a Content Planning Agent
- Defines core responsibilities: requirement analysis, knowledge base querying, complexity evaluation, content type selection, length determination, structure creation, and rationale generation
- Emphasizes the importance of referencing the knowledge base and following content creation guidelines

**User Prompt Structure:**
- Provides task-specific information: topic, FAQs, business goal, target audience, and mode
- Instructs the agent to query the knowledge base for relevant context including company information, existing content, competitor analysis, and market insights
- Directs the agent to create a comprehensive plan following all content creation guidelines

**Implementation Note:**
The prompt template is stored in YAML format at `src/agent/content_planning_agent/prompts/content_planning_agent.yaml` and loaded dynamically by the agent.

### 2. Content Writer Agent

**Purpose:** Generate high-quality content using step-by-step approach (Research → Generate per Paragraph → Synthesize)

**Responsibilities:**
- Receive content plan and detailed outline from Planning Agent
- **Research Phase**: For each paragraph/section:
  - Query knowledge base for paragraph-specific context
  - Conduct web research for paragraph topic
  - Gather examples, references, and supporting data
- **Generation Phase**: For each paragraph/section:
  - Generate paragraph content following guidelines
  - Apply appropriate tone and language
  - Add examples, definitions, use cases
  - Ensure quality and depth per paragraph
- **Synthesis Phase**:
  - Combine all paragraphs into coherent content
  - Add transitions between paragraphs
  - Ensure overall coherence and flow
  - Final formatting and structure

**Input Structure:**
- **Plan**: Complete content plan from the Planning Agent, including complexity, content type, length, tone, and rationale
- **Detailed Outline**: List of paragraphs/sections, each with:
  - Paragraph topic and subtopics
  - Research goals for the paragraph
  - Target word count
  - Key points to cover
- **Knowledge Context**: Dictionary containing relevant information from the knowledge base such as company examples, related content, domain knowledge, and competitor insights
- **Guidelines**: Structured content creation guidelines including tone matrix, quality criteria, and structure patterns

**Output Structure:**
- **Content**: The generated content piece containing:
  - Title optimized for search and clarity
  - Body text with all paragraphs synthesized
  - Sections organized according to the outline
  - Smooth transitions between paragraphs
  - FAQs addressed within the content
  - Internal links to related company content
  - External sources cited for credibility
- **Metadata**: Generation metadata including:
  - Actual word count per paragraph and total
  - Complexity level applied
  - Content type used
  - Research sources per paragraph
  - Timestamp of generation

**Workflow Approach:**
The agent follows a step-by-step generation approach:
1. **Research Phase**: Iterate through each paragraph in the outline, conducting targeted research
2. **Generation Phase**: Generate each paragraph individually using research results and plan
3. **Synthesis Phase**: Combine all paragraphs with transitions and ensure coherence

**Tools:**
- `knowledge_base_tool`: Query for paragraph-specific context and examples
- `web_searcher_tool`: Research additional information for each paragraph topic
- `content_quality_tool`: Validate content quality per paragraph
- `tone_applicator_tool`: Apply appropriate tone consistently
- `synthesis_tool`: Combine paragraphs with transitions

**Prompt Template Approach:**

The Content Writer Agent uses YAML prompt templates that emphasize step-by-step generation, quality, accuracy, and guideline adherence.

**System Prompt Responsibilities:**
- Establishes the agent as a specialist in AEO-optimized content creation using step-by-step approach
- Defines responsibilities: research per paragraph, paragraph-by-paragraph generation, synthesis, strict guideline adherence, tone application, quality assurance, and knowledge base referencing
- Emphasizes authenticity: never fabricate data, always use verified information from knowledge base or cite sources
- Instructs on maintaining coherence across paragraphs

**User Prompt Structure:**
- Provides the complete content plan and detailed outline from Planning Agent
- Includes paragraph-specific research goals
- Supplies relevant knowledge base context for accurate information
- Provides content creation guidelines for consistent application
- Directs step-by-step generation: research → generate → synthesize

**Implementation Note:**
The prompt template is stored at `src/agent/content_writer_agent/prompts/content_writer_agent.yaml` and follows the same pattern as other agents in the system. The agent manages state for each paragraph (research results, generated content) and synthesizes at the end.

### 3. Content Schema Agent

**Purpose:** Generate markup schema (JSON-LD) for content

**Responsibilities:**
- Analyze generated content
- Determine appropriate schema types
- Generate JSON-LD markup
- Validate schema compliance

**Input Structure:**
- **Content**: The complete generated content piece including title, body, sections, and FAQs
- **Content Type**: The type of content (Blog Post, FAQ, How-To, etc.) to determine appropriate schema type
- **Topic**: The main topic for context in schema generation

**Output Structure:**
- **Schema**: Contains:
  - Schema type (Article, FAQPage, HowTo, etc.) based on content type
  - Complete JSON-LD structured data markup
  - Validation status indicating if schema is valid
  - List of any validation errors if schema is invalid

**Solution Approach:**
The agent analyzes the content structure and content type to determine the most appropriate schema.org type. It then generates JSON-LD markup following schema.org standards and validates it for compliance.

**Tools:**
- `schema_generator_tool`: Generate appropriate schema
- `schema_validator_tool`: Validate schema compliance

### 4. Content Validator Agent (Optional)

**Purpose:** Validate content against AEO criteria and quality standards

**Responsibilities:**
- Check content quality and clarity
- Validate against AEO compliance criteria
- Check content depth and coverage
- Verify structure compliance
- Generate validation report

**Input Structure:**
- **Content**: The generated content piece to be validated
- **Plan**: The original content plan to compare against
- **Guidelines**: Content creation guidelines for validation criteria

**Output Structure:**
- **Valid**: Boolean indicating if content passes all validation checks
- **Score**: Numerical score from 0-100 representing overall quality
- **Issues**: List of validation issues found, each containing issue type, severity, and description
- **Recommendations**: List of actionable recommendations to improve content quality

**Solution Approach:**
The agent performs comprehensive validation against AEO criteria, quality standards, and guideline compliance. It checks clarity, accuracy, depth, structure, and generates a detailed report with specific recommendations for improvement.

---

## New Modules Design

### 1. Knowledge Base Module

#### 1.1 Vector Database (`vector_db.py`)

**Solution Approach:**

The Vector Database module provides an abstraction layer for vector database operations, enabling semantic search capabilities for the knowledge base.

**Key Capabilities:**
- **Initialization**: Sets up connection to vector database (ChromaDB or Qdrant) and configures embedding model (e.g., text-embedding-3-large)
- **Add Documents**: Stores documents with their embeddings and metadata in specified collections, enabling future semantic search
- **Search**: Performs semantic search within a collection using query embeddings, returning most similar documents with relevance scores
- **Collection Management**: Gets or creates collections as needed, supporting multiple content types (company content, competitor content, topics, FAQs, market insights)
- **Update Documents**: Updates existing documents and their embeddings when content changes

**Implementation Strategy:**
- Uses async/await for non-blocking operations
- Handles embedding generation automatically when adding documents
- Supports metadata filtering for refined searches
- Returns structured search results with relevance scores

#### 1.2 SQL Database (`sql_db.py`)

**Solution Approach:**

The SQL Database module handles all structured data storage and retrieval operations, providing relational database capabilities for metadata, relationships, and structured queries.

**Key Capabilities:**
- **Initialization**: Establishes connection to SQL database (PostgreSQL or SQLite) and sets up session management
- **Table Management**: Creates all required tables for companies, topics, content pieces, competitors, market data, metrics, and version control
- **Topic Operations**: Adds topics with all metadata (complexity, audience, goals) and retrieves topics by ID or name
- **Content Storage**: Stores generated content pieces with all metadata including title, body, type, complexity, audience, and rationale
- **Competitor Insights**: Retrieves competitor analysis data for specific topics, including content volume, formats, and performance metrics
- **Version Control**: Tracks knowledge base updates with version numbers and change logs

**Implementation Strategy:**
- Uses SQLAlchemy ORM for database operations
- Supports async operations for non-blocking queries
- Implements proper transaction management
- Provides structured query capabilities for complex filtering and joins

#### 1.3 Knowledge Manager (`knowledge_manager.py`)

**Solution Approach:**

The Knowledge Manager acts as a unified facade for all knowledge base operations, abstracting the complexity of managing both vector and SQL databases.

**Architecture:**
- Combines VectorDatabase and SQLDatabase instances
- Optional caching layer for frequently accessed data
- Provides single API for all knowledge operations

**Key Operations:**
- **Get Company Context**: Retrieves comprehensive company information from SQL database, including industry, products, customer segments, content themes, and expertise areas
- **Get Topic Info**: Fetches topic details from SQL database including complexity mappings, target audience, business goals, related FAQs, and keywords
- **Search Similar Content**: Uses vector database for semantic search to find content pieces similar to a query, returning ranked results with relevance scores
- **Get Competitor Insights**: Retrieves competitor analysis data from SQL database for a given topic, including content strategies and performance metrics
- **Store Content**: Persists content to both databases - stores embeddings in vector DB for search and structured data in SQL DB for queries
- **Update Knowledge Base**: Handles incremental updates with version tracking, updating both databases and maintaining consistency

**Implementation Strategy:**
- Implements facade pattern to hide internal complexity
- Uses caching to improve performance for frequently accessed data
- Handles errors gracefully with fallback mechanisms
- Ensures data consistency between vector and SQL databases

### 2. Input Processing Module

#### 2.1 Company Context Analyzer (`company_context_analyzer.py`)

**Solution Approach:**

The Company Context Analyzer processes company information from various sources and extracts structured context data for storage in the knowledge base.

**Key Capabilities:**
- **Analyze Company Information**: Processes company data from websites, internal documents, and business inputs to extract:
  - Industry and market context (industry classification, sub-industry, vertical industries, regions)
  - Core products and services (product names, types, purposes, features, customer value)
  - Target customer segments (B2B/B2C, demographics, firmographics, pain points)
  - Content themes (recurring topics in communications, expertise areas, keywords)
  - Expertise areas (topics where company demonstrates authority)
- **Extract Content Themes**: Analyzes company's existing content to identify recurring themes, topics, and messaging patterns

**Implementation Strategy:**
- Uses Knowledge Manager to store extracted context
- Processes data from multiple sources (website, LinkedIn, news, reports)
- Applies NLP techniques to identify themes and patterns
- Structures data according to CompanyContext schema

#### 2.2 Content Analyzer (`content_analyzer.py`)

**Solution Approach:**

The Content Analyzer examines existing content pieces to understand their characteristics, performance, and gaps.

**Key Capabilities:**
- **Analyze Content Piece**: Performs comprehensive analysis of individual content pieces:
  - Extracts topics and subtopics covered
  - Identifies content intent (educate, promote, convert, etc.)
  - Classifies content type (Blog, FAQ, How-To, etc.)
  - Analyzes structure (headings, sections, FAQs, visuals)
  - Evaluates quality metrics (clarity, depth, accuracy)
  - Retrieves search visibility data (impressions, clicks, rankings)
- **Analyze Topic Level**: Aggregates analysis across all content pieces for a topic to provide topic-level insights including average quality scores, common content types, and overall performance

**Implementation Strategy:**
- Uses web crawling tools to fetch content
- Applies NLP analysis for topic extraction and intent classification
- Integrates with SEO tools for visibility metrics
- Stores analysis results in knowledge base for future reference

#### 2.3 Competitor Analyzer (`competitor_analyzer.py`)

**Solution Approach:**

The Competitor Analyzer examines competitor content strategies to identify opportunities and benchmark performance.

**Key Capabilities:**
- **Analyze Direct Competitors**: Performs comprehensive analysis of direct competitors:
  - Measures content volume by topic to identify focus areas
  - Identifies content formats used (Blog, FAQ, Case Study, etc.)
  - Tracks update frequency to understand content freshness strategies
  - Retrieves search visibility metrics to assess performance
  - Identifies strengths (what they do well) and weaknesses (gaps or low-quality areas)
- **Analyze Content Competitors**: Analyzes competitors for specific keywords:
  - Identifies dominant domains ranking for keywords
  - Examines content formats that perform well
  - Studies structural patterns used in top-performing content
  - Measures topic dominance (how much of the topic they cover)

**Implementation Strategy:**
- Uses competitor crawler tools to gather content
- Integrates with SEO tools for visibility and ranking data
- Applies content analysis techniques to identify patterns
- Stores insights in knowledge base for strategic planning

#### 2.4 Topic Definer (`topic_definer.py`)

**Solution Approach:**

The Topic Definer identifies and categorizes core topics that align with business strategy and customer needs.

**Key Capabilities:**
- **Define Topics**: Identifies core topics based on multiple dimensions:
  - Business industry and sub-industry classifications
  - Products and services offered
  - Target customer segments and their needs
  - Strategic direction and business goals
  - Uses external data sources (Google Knowledge Graph, Trends) to validate topic relevance
- **Evaluate Topic Core Type**: Determines why a topic is "core" by evaluating against criteria:
  - Core by Product Promotion: Topics directly supporting product marketing
  - Core by Expertise: Topics where company demonstrates deep knowledge
  - Core by Strategic Direction: Topics aligned with future growth areas
  - Core by Customer Value: Topics addressing key customer pain points

**Implementation Strategy:**
- Uses company context to identify potential topics
- Integrates with external data sources for validation
- Applies scoring mechanism to evaluate core type relevance
- Stores topic definitions in knowledge base with metadata

#### 2.5 Market Analyzer (`market_analyzer.py`)

**Solution Approach:**

The Market Analyzer examines market trends and search behavior to identify content opportunities.

**Key Capabilities:**
- **Analyze Topic Interest**: Evaluates market interest in topics:
  - Tracks search volume trends over time to identify growth or decline
  - Identifies seasonality patterns (when interest peaks)
  - Discovers related queries and search intents
  - Identifies trending subtopics within broader topics
- **Identify Trending Topics**: Analyzes core topics to find emerging trends:
  - Compares current search volume to historical data
  - Identifies topics with accelerating interest
  - Ranks topics by growth rate and opportunity

**Implementation Strategy:**
- Integrates with Google Trends API for search volume data
- Uses Google PAA (People Also Ask) for related queries
- Applies trend analysis algorithms to identify patterns
- Stores market insights in knowledge base for content planning

### 3. Content Guidelines Module

#### 3.1 Complexity Evaluator (`complexity_evaluator.py`)

**Solution Approach:**

The Complexity Evaluator determines the appropriate complexity level for topics based on defined criteria from content creation guidelines.

**Evaluation Criteria:**
- **Easy**: Common, straightforward topics requiring no prior knowledge, simple vocabulary, quick answers
- **Medium**: Topics needing explanation, examples, or comparisons, with light jargon that can be explained
- **Hard**: Topics requiring background concepts, industry terms, logical step-by-step explanation
- **Expert**: Specialized, research-driven topics for professionals, requiring deep knowledge and precision

**Evaluation Process:**
- Analyzes topic for jargon usage and technical terminology
- Assesses required background knowledge level
- Determines explanation depth needed based on target audience
- Considers target audience's expected knowledge level
- Applies criteria matrix to assign complexity level

**Implementation Strategy:**
- Uses structured criteria from content creation guidelines
- Applies NLP techniques to analyze topic characteristics
- Considers context (audience, business goal) in evaluation
- Returns complexity level with reasoning

#### 3.2 Content Type Selector (`content_type_selector.py`)

**Solution Approach:**

The Content Type Selector determines the most appropriate content format based on topic characteristics, business goals, and audience needs.

**Content Type Rules:**
- **Blog Post**: For visibility, education goals, medium-to-hard complexity, general audience
- **FAQ**: For question-based intents, all complexity levels, quick answers
- **How-To Guide**: For task completion, step-by-step instructions, operational clarity
- **Case Study**: For conversion goals, demonstrating value, customer stories
- **White Paper**: For expert-level topics, thought leadership, deep analysis
- **Landing Page**: For focused conversion, product promotion, minimal navigation

**Selection Process:**
- Evaluates topic characteristics and user intent
- Considers complexity level requirements
- Matches business goal to appropriate format
- Considers target audience expectations
- Applies rule-based selection with flexibility for edge cases

**Implementation Strategy:**
- Uses structured rules from content creation guidelines
- Applies decision tree logic for type selection
- Considers competitor content formats as reference
- Returns selected type with reasoning

#### 3.3 Tone Selector (`tone_selector.py`)

**Solution Approach:**

The Tone Selector determines appropriate language style and tone based on the combination of complexity level, target audience, and business goal.

**Tone Matrix Logic:**
The selector uses a matrix approach combining three dimensions:
- **Complexity** (Easy, Medium, Hard, Expert)
- **Audience** (Customers, Business Partners, Investors, Regulators, etc.)
- **Business Goal** (Visibility, Education, Conversion, Compliance, Thought Leadership)

**Tone Characteristics:**
- **Language Style**: Vocabulary level, sentence structure, technical depth
- **Tone**: Friendly, professional, authoritative, formal, etc.
- **Rationale**: Explanation of why this tone is appropriate

**Selection Process:**
- Looks up tone matrix entry for complexity × audience × goal combination
- Applies tone characteristics to content generation
- Provides rationale for tone selection
- Handles edge cases with fallback logic

**Implementation Strategy:**
- Uses structured tone matrix from content creation guidelines
- Implements lookup mechanism for matrix access
- Supports flexible interpretation for edge cases
- Returns tone style with language guidelines and rationale

#### 3.4 Length Calculator (`length_calculator.py`)

**Solution Approach:**

The Length Calculator determines appropriate content length based on content type, complexity, and competitive analysis.

**Length Guidelines:**
- Uses base guidelines from content creation requirements:
  - FAQ (Easy): 40-120 words
  - Blog Post (Medium): 1,000-1,500 words
  - Blog Post (Hard): 1,500-2,500 words
  - White Paper (Expert): 5,000-10,000+ words
  - And other combinations as defined in guidelines

**Calculation Process:**
- Starts with base length range for content type × complexity combination
- Adjusts based on competitor content depth if available
- Considers business goal (conversion content may be shorter, thought leadership longer)
- Applies flexibility rules (guidelines are reference, not strict requirements)
- Returns length range with reasoning

**Implementation Strategy:**
- Uses structured length guidelines from content creation requirements
- Applies competitor benchmarking when available
- Supports dynamic adjustment based on context
- Returns length range with minimum and maximum word counts

#### 3.5 Quality Validator (`quality_validator.py`)

**Solution Approach:**

The Quality Validator checks content against quality standards and AEO compliance criteria.

**Validation Criteria:**
- **Clarity**: Ensures content is understandable, uses appropriate language, avoids ambiguity
- **Accuracy**: Verifies factual correctness, proper citations, no fabricated data
- **Depth**: Checks that content provides sufficient detail for complexity level
- **Structure**: Validates logical flow, proper headings, organized sections
- **AEO Compliance**: Verifies adherence to AEO criteria including schema markup, internal links, keyword usage

**Validation Process:**
- Analyzes content against each quality dimension
- Checks compliance with AEO criteria from assessment guidelines
- Identifies specific issues with severity levels
- Generates recommendations for improvement
- Calculates overall quality score

**Implementation Strategy:**
- Uses quality criteria from content creation guidelines
- Applies AEO compliance rules from assessment criteria
- Performs automated checks where possible
- Returns validation result with score, issues, and recommendations

---

## Data Models

### Core Data Models

**Solution Approach:**

Data models define the structure for all information stored and processed in the system. Models use structured schemas to ensure consistency and type safety.

**Key Data Models:**

1. **ComplexityLevel**: Enumeration defining four complexity levels (Easy, Medium, Hard, Expert) used throughout the system for topic classification and content planning.

2. **ContentType**: Enumeration of supported content formats (Blog Post, FAQ, How-To Guide, Case Study, Landing Page, White Paper, Infographic, Video Script) used for content type selection.

3. **BusinessGoal**: Enumeration of business objectives (Visibility, Education, Conversion, Compliance, Thought Leadership) used to align content with strategic goals.

4. **TopicInfo**: Structured information about topics including:
   - Topic name and related subtopics
   - Complexity level assignment
   - Target audience mappings
   - Associated business goals
   - Core type classifications (by Product, Expertise, Strategy, Customer Value)
   - Related FAQs and keywords

5. **CompanyContext**: Comprehensive company information including:
   - Company identifier and industry classifications
   - Products and services offered
   - Target customer segments with details
   - Content themes and messaging patterns
   - Expertise areas and keywords

6. **ContentPiece**: Complete generated content with metadata:
   - Content identifier, title, and body text
   - Content type and complexity level
   - Target audience and business goal
   - Word count and structure outline
   - FAQs addressed, internal/external links
   - Schema markup and generation rationale
   - Timestamps for creation and updates

7. **CompetitorInsight**: Competitor analysis data including:
   - Competitor identifier and topic
   - Content volume and types used
   - Update frequency patterns
   - Search visibility metrics
   - Identified strengths and weaknesses
   - Dominant content formats

8. **ContentPlan**: Planning decisions made by Content Planning Agent:
   - Topic and complexity level
   - Selected content type and target length
   - Structure outline and tone/style
   - Target audience and business goal
   - Rationale for all decisions

9. **ContentGuidelines**: Structured guideline data including:
   - Complexity mappings and criteria
   - Content type selection rules
   - Tone matrix for different combinations
   - Length guidelines by type and complexity
   - Quality criteria and structure patterns

**Implementation Strategy:**
- Models are defined using structured schema format (e.g., Pydantic BaseModel)
- Support validation and type checking
- Enable serialization for storage and API communication
- Maintain consistency across all system components

---

## Workflows

### 1. New Content Creation Workflow

```
1. User Request
   │
   ├──► Input: Topic, FAQs, Business Goal, Audience
   │
2. Content Planning Agent
   │
   ├──► Query Knowledge Base
   │    ├──► Get Company Context
   │    ├──► Get Topic Info
   │    ├──► Get Competitor Insights
   │    └──► Get Market Data
   │
   ├──► Evaluate Complexity
   │    └──► Use ComplexityEvaluator
   │
   ├──► Select Content Type
   │    └──► Use ContentTypeSelector
   │
   ├──► Determine Length
   │    └──► Use LengthCalculator
   │
   ├──► Create Detailed Outline
   │    └──► Use StructurePatterns
   │    └──► Generate Paragraph List:
   │        ├──► Paragraph 1: Topic & Research Goals
   │        ├──► Paragraph 2: Topic & Research Goals
   │        ├──► ...
   │        └──► Paragraph n: Topic & Research Goals
   │
   ├──► Select Tone
   │    └──► Use ToneSelector
   │
   └──► Generate Plan + Detailed Outline + Rationale
        │
3. Research Phase (For Each Paragraph)
   │
   ├──► For Paragraph 1:
   │    ├──► Query Knowledge Base (paragraph-specific)
   │    ├──► Web Research (paragraph topic)
   │    └──► Collect Examples & References
   │
   ├──► For Paragraph 2:
   │    ├──► Query Knowledge Base (paragraph-specific)
   │    ├──► Web Research (paragraph topic)
   │    └──► Collect Examples & References
   │
   ├──► ... (Repeat for each paragraph)
   │
   └──► Research Results per Paragraph
        │
4. Content Generation Phase (For Each Paragraph)
   │
   ├──► For Paragraph 1:
   │    ├──► Generate Paragraph Content
   │    ├──► Apply Tone & Guidelines
   │    ├──► Add Examples & Citations
   │    └──► Ensure Quality & Depth
   │
   ├──► For Paragraph 2:
   │    ├──► Generate Paragraph Content
   │    ├──► Apply Tone & Guidelines
   │    ├──► Add Examples & Citations
   │    └──► Ensure Quality & Depth
   │
   ├──► ... (Repeat for each paragraph)
   │
   └──► Generated Paragraphs
        │
5. Synthesis Phase
   │
   ├──► Combine All Paragraphs
   │
   ├──► Add Transitions Between Paragraphs
   │
   ├──► Ensure Coherence & Flow
   │
   ├──► Final Formatting & Structure
   │
   └──► Complete Content Piece
        │
6. Schema Generator Agent
   │
   ├──► Analyze Content
   │
   ├──► Generate JSON-LD Schema
   │
   └──► Validate Schema
        │
7. Content Validator Agent (Optional)
   │
   ├──► Validate Quality
   │
   ├──► Check AEO Compliance
   │
   └──► Generate Report
        │
8. Store in Knowledge Base
   │
   └──► Return Complete Output
```

### 2. Content Enrichment Workflow

```
1. User Request
   │
   ├──► Input: Existing Content URL, Enrichment Requirements
   │
2. Content Analyzer
   │
   ├──► Analyze Existing Content
   │    ├──► Extract Topics/FAQs
   │    ├──► Identify Gaps
   │    └──► Assess Quality
   │
3. Content Planning Agent
   │
   ├──► Create Enrichment Plan
   │    └──► Focus on Gaps
   │
4. Content Writer Agent
   │
   ├──► Generate New Sections
   │    └──► Integrate with Existing Content
   │
5. Schema Generator Agent
   │
   └──► Update Schema
        │
6. Store Updated Content
```

### 3. Knowledge Base Update Workflow

```
1. Input Processing Agents
   │
   ├──► Company Context Analyzer
   │    └──► Extract & Store Company Data
   │
   ├──► Content Analyzer
   │    └──► Analyze & Store Content Inventory
   │
   ├──► Competitor Analyzer
   │    └──► Analyze & Store Competitor Data
   │
   └──► Market Analyzer
        └──► Analyze & Store Market Data
             │
2. Knowledge Manager
   │
   ├──► Store in Vector DB (for semantic search)
   │
   ├──► Store in SQL DB (for structured queries)
   │
   └──► Update Version Control
```

---

## Implementation Plan

### Phase 1: Foundation (Weeks 1-4)

**Week 1-2: Knowledge Base Infrastructure**
- [ ] Set up Vector Database (ChromaDB)
- [ ] Set up SQL Database (PostgreSQL/SQLite)
- [ ] Implement KnowledgeManager API
- [ ] Create data models and schemas
- [ ] Write unit tests

**Week 3-4: Input Processing Module**
- [ ] Implement CompanyContextAnalyzer
- [ ] Implement ContentAnalyzer
- [ ] Implement basic CompetitorAnalyzer
- [ ] Create base processor class
- [ ] Write integration tests

### Phase 2: Content Creation Agents (Weeks 5-8)

**Week 5-6: Content Guidelines Module**
- [ ] Implement ComplexityEvaluator
- [ ] Implement ContentTypeSelector
- [ ] Implement ToneSelector
- [ ] Implement LengthCalculator
- [ ] Load guideline data from requirements

**Week 7-8: Content Agents**
- [ ] Implement ContentPlanningAgent
- [ ] Implement ContentWriterAgent
- [ ] Implement ContentSchemaAgent
- [ ] Create prompt templates
- [ ] Write agent tests

### Phase 3: Integration & Tools (Weeks 9-12)

**Week 9-10: Crawling Tools**
- [ ] Implement CompanyContentCrawler
- [ ] Implement CompetitorCrawler
- [ ] Implement PAACrawler (People Also Ask)
- [ ] Implement TrendsCrawler
- [ ] Implement MarketResearchCrawler

**Week 11-12: Integration**
- [ ] Integrate all components
- [ ] Create end-to-end workflows
- [ ] Write integration tests
- [ ] Performance optimization

### Phase 4: Enhancement (Weeks 13-16)

**Week 13-14: Advanced Features**
- [ ] Implement ContentValidatorAgent
- [ ] Enhance CompetitorAnalyzer
- [ ] Implement TopicDefiner
- [ ] Implement MarketAnalyzer

**Week 15-16: Polish & Documentation**
- [ ] Code review and refactoring
- [ ] Documentation updates
- [ ] User guides
- [ ] Deployment preparation

---

## Migration Strategy

### Step 1: Parallel Development
- Develop new modules alongside existing codebase
- Maintain backward compatibility
- Use feature flags for gradual rollout

### Step 2: Data Migration
- Migrate existing research data to knowledge base
- Set up initial knowledge base with sample data
- Create migration scripts

### Step 3: Gradual Integration
- Start with knowledge base integration
- Add input processing agents
- Add content creation agents incrementally

### Step 4: Testing & Validation
- Run both systems in parallel
- Compare outputs
- Validate quality improvements

### Step 5: Full Migration
- Switch to new system
- Deprecate old workflows
- Monitor performance

---

## Testing Strategy

### Unit Tests
- Each module/agent tested independently
- Mock dependencies
- Test edge cases

### Integration Tests
- Test agent interactions
- Test knowledge base operations
- Test end-to-end workflows

### Quality Tests
- Validate content quality
- Check AEO compliance
- Verify guideline adherence

### Performance Tests
- Load testing
- Response time testing
- Scalability testing

---

## Configuration

### Configuration Approach

**Solution Strategy:**

The system uses configuration files following the existing AEOContentCreation pattern (mmengine config format) to manage all settings.

**Configuration Structure:**

1. **Knowledge Base Configuration**:
   - Vector database settings (type: ChromaDB/Qdrant, storage path, embedding model)
   - SQL database settings (type: PostgreSQL/SQLite, connection string)
   - Cache settings (enabled/disabled, TTL duration)

2. **Content Creation Agents Configuration**:
   - **Content Planning Agent**: Model selection, max steps, available tools, prompt template path
   - **Content Writer Agent**: Model selection, max steps, available tools, prompt template path
   - **Content Schema Agent**: Model selection, schema generation settings
   - **Content Validator Agent**: Validation criteria, scoring thresholds

3. **Input Processing Configuration**:
   - **Company Context Analyzer**: Enable/disable, update frequency schedule
   - **Content Analyzer**: Analysis depth settings, quality thresholds
   - **Competitor Analyzer**: Enable/disable, update frequency, competitor list
   - **Topic Definer**: Topic identification criteria, core type thresholds
   - **Market Analyzer**: Data sources, trend detection settings

4. **Content Guidelines Configuration**:
   - Complexity evaluation criteria
   - Content type selection rules
   - Tone matrix data
   - Length guidelines
   - Quality validation thresholds

**Implementation Strategy:**
- Configuration files stored in `configs/` directory
- Uses mmengine config system for consistency with existing codebase
- Supports environment variable overrides
- Enables easy adjustment without code changes

---

## Step-by-Step Generation Approach

### Rationale

The system uses a **step-by-step generation approach** (Outline → Research per Paragraph → Generate per Paragraph → Synthesize) rather than generating full content at once. This approach was chosen for the following reasons:

**Quality Benefits:**
- **Targeted Research**: Each paragraph receives focused research, ensuring accuracy and relevance
- **Depth Control**: Can ensure each section meets complexity requirements and depth standards
- **Quality Verification**: Easier to verify quality per paragraph before synthesis
- **Knowledge Base Utilization**: More effective use of knowledge base with paragraph-specific queries

**Scalability Benefits:**
- **Long-Form Content**: Better suited for comprehensive blogs, white papers, and guides
- **Parallelization**: Can research multiple paragraphs in parallel for efficiency
- **Modular Improvement**: Can improve individual paragraphs without regenerating entire content

**Guideline Compliance:**
- **Per-Section Verification**: Easier to ensure each section meets complexity, tone, and structure requirements
- **Flexible Application**: Guidelines can be applied more flexibly per paragraph context
- **Better Alignment**: Each paragraph can be aligned with specific FAQs and business goals

### Implementation Considerations

**State Management:**
- Maintain paragraph-level state (research results, generated content)
- Track progress through research → generation → synthesis phases
- Enable recovery and continuation if process is interrupted

**Coherence Handling:**
- Ensure smooth transitions between paragraphs during synthesis
- Maintain consistent tone and style across all paragraphs
- Verify overall flow and logical progression

**Performance Optimization:**
- Parallel research for multiple paragraphs where possible
- Cache research results to avoid redundant queries
- Batch knowledge base queries when appropriate

**Error Handling:**
- Handle failures at paragraph level (retry individual paragraphs)
- Fallback to simpler generation if step-by-step fails
- Provide partial results if some paragraphs fail

---

## Conclusion

This design document provides a comprehensive blueprint for adapting AEOContentCreation into a content creation system. The modular architecture ensures maintainability, while the knowledge base layer addresses the critical requirement of persistent, reusable knowledge. The step-by-step generation approach ensures high-quality, well-researched content that meets all guidelines and requirements.

**Key Success Factors:**
1. Robust knowledge base implementation
2. Well-designed agent workflows with step-by-step generation
3. Comprehensive guideline integration
4. Paragraph-level state management and coherence handling
5. Thorough testing and validation
6. Gradual migration strategy

**Next Steps:**
1. Review and approve this design
2. Set up development environment
3. Begin Phase 1 implementation
4. Establish testing framework
5. Create project management plan
6. Implement paragraph-level state management
7. Develop synthesis and coherence mechanisms

