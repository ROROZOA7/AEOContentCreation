Overview

This framework serves as the core engine for creating new content we do not yet have and for enriching and expanding existing information across our website.

By enabling AI to consistently fill content gaps and deepen our coverage, we strengthen our ability to compete with other market players and signal to search engines that our website offers valuable, comprehensive, and trusted content.

This document defines the guidelines, requirements for AI-driven content creation within our organization. Its purpose is to ensure that newly generated content is high-quality, scalable, and optimized for search and answer engines (AEO/SEO), while remaining fully aligned with our brand, domain expertise, and business priorities.

> 📋 **Technical Design Document**: For implementation details, architecture, and technical specifications, see [Content Creation System Design](./content_creation_system_design.md)

Execution

This module is not intended to be followed as a strict step-by-step workflow. Instead, it provides a comprehensive set of standards, requirements, and guidelines that AI must adhere to when generating or enriching content. The AI can apply these principles dynamically based on the context and content type, without needing to execute the instructions in sequential order.

Inputs

The agent will receive the following inputs to start content creation or enrichment:

Content creation mode: whether the task is to improve an existing content piece or create a completely new one.

Existing content details (if applicable): what the current content already covers and where gaps remain.

List of FAQs, topics, and sub-topics that the agent must generate content for.

Business goal associated with the content (e.g., product promotion, expert visibility, generate leads). Refer to 5.1. AEO - CIR - Existing Content improvement recommendations

Target audience for the content piece, including their intent and expected level of knowledge.

Additional context, such as: Refer to 5.1. AEO - CIR - Existing Content improvement recommendations

the reason this content needs to be produced,

timing or business triggers,

competitive pressure,

specific angles, focus areas, or constraints that the agent should emphasize.

Input sources:

Business teams, who manually provide content needs aligned with business focuses, product priorities, marketing campaigns, events, or strategic goals, etc.

The Recommendation Agent, which identifies content gaps or expansion opportunities based on business value, priority scoring, and AEO/SEO potential. 5. AEO - Continuous Improvement Recommendation

Content Creation Guidelines
Build Knowledge base

To support high-quality and scalable content creation, the agent must operate on top of a persistent, continuously enriched knowledge base—not ad-hoc learning done separately for each content task.

→ The agent must not re-acquire or re-learn information from scratch every time it writes a new content piece. Instead, it should rely on a dedicated knowledge base that is maintained and expanded over time. This ensures consistency, accuracy, and improvement across all future outputs. The knowledge base should keep growing with new product updates, brand guidelines, previous high-quality content, domain insights,...

→ As the knowledge base expands, the agent naturally generates content that becomes more comprehensive, trustworthy, and consistent with the company’s voice and expertise.

Note: The AI team should consider building this knowledge base as a central resource that all agents can access and learn from - A shared knowledge layer ensures that all agents operate with the same understanding of brand messaging, content standards, and domain knowledge.

Knowledge base

	What to gather	How/Where to gather	 Implementation Priority
1	

Everything gathered from & analyzed for our company

Can come from both external & internal sources

	

AEO - Input Processing - Company Context & Content Analysis

	

manual input for MVP/Dec 2025


2	All current content, knowing what they are about, targeting what FAQ	AEO - Input Processing - Company Context & Content Analysis	


3	All the related topics that our company targets and their complexity level & their targeted audiences & goals	

AEO - Input Processing - Define Core Topics

+ Refer to supporting data below (Topic complexity & Targeted Audience, Targeted Audience Category mapped to Topic complexity & Targeted Audience)

	

manual input for MVP/Dec 2025


4	Our direct competitor's content's focus & knowledge strength	AEO - Input Processing - Direct Competitor Analysis	

Manual search by AI Research agent: search by topic + direct competitor only (no further analysis)

Direct competitor: inputted manually by business


5	Our targeted topic/FAQ/keywords' competitors	AEO - Input Processing - Content Competitor Analysis	

Manual search by AI Research agent


6	All the insights of our weakness that we need to improve by creating new content	

5.1. AEO - CIR - Existing Content improvement recommendations

5.2. AEO - CIR - New Content Expansion

	


7	

External industry knowledge about the targeted topics 

	Crawl publicly (Refer to Public Information crawling guidelines below)	


8	

Internal knowledge by the internal business teams 

Proprietary Data:
Data or research that is collected and analyzed by the team, rather than being sourced from elsewhere
Unique demonstration from the creator's personal or team's experience. Examples include "before and after" photos of a client project, a unique screenshot from a company's own software, or a video of a specific repair performed by the team.
Some significant content type for reference: 
Case Studies and Client Success Stories: A detailed breakdown of a specific project the team worked on. This includes the problem, the solution they implemented, and the results achieved.

Interviews and Expert Quotes: Content that includes direct quotes from experts in the field who were interviewed specifically for that article. This shows the creator has gone out and gathered unique, firsthand insights.

Proprietary Tools and Calculators: A unique online tool, calculator, or interactive quiz created by the team. This demonstrates a deep understanding of the topic and provides a unique resource that can't be found elsewhere.

Original Surveys/Research: Conducting a survey of your audience or a specific group and presenting the findings as part of your content.

	Imported manually by business team	

Supporting data
Evaluate the complexity level (Refer to supporting table below)
To determine the appropriate tone, structure, and level of explanation for each content piece, every topic or FAQ should be assigned a complexity level. Complexity reflects how difficult the topic is for the average reader to understand, and how much background knowledge is required.
Evaluate the targeted audience that can be interested in the topics (Refer to supporting table below)
What business goal is it related to? 
Refer to 5.1. AEO - CIR - Existing Content improvement recommendations for goal definition and evaluation of topic relevance to goal. 

Note: 

All evaluations of topic complexity, targeted audience, and business goals should be applied flexibly by the AI. The mappings and tables provided are guidelines, not rigid rules. While they help illustrate typical patterns, they should not constrain the agent’s judgment.
Example:
An easy topic may still require deeper tone or more advanced audiences depending on context.
A complex topic might be simplified for general audiences if the business goal requires broader reach.
Audience interest can shift depending on product updates, market trends, or search behavior.
Over time, as the AI learns from the knowledge base, business context, it should be able to evaluate each topic holistically
Topic complexity & Targeted Audience

	Topic/FAQ Complexity level	Characteristics	Example	Targeted audience
1	

Easy: Common, straightforward topics

These are widely understood topics or simple FAQs that can be answered briefly and clearly without needing background context. The reader is already familiar with the basic idea, so a short definition, instruction, or confirmation is usually enough.

	

The topic is widely known by the general public.

Requires no prior knowledge to understand.

The question can be answered in 1–3 sentences without losing clarity.

Uses everyday vocabulary; no jargon or technical terms.

Reader's intent is obvious and does not require interpretation.

There is minimal risk of misunderstanding.

No need for examples, analogies, or structured explanation.

The content goal is primarily informational, transactional, or instructional.

Typical patterns:

Definitions of familiar concepts

Simple “how-to” steps

Straightforward policy clarifications

	

“What is a promo code?”

“How do I reset my password?”

“What does ‘shipping fee’ mean?”

“How to update your account profile?”

	

General public with no prior knowledge of the topic.

Users who are browsing casually, exploring, or performing basic actions.

People who expect quick, clear, and direct answers without needing explanations.

Users who prefer simple language, minimal steps, and immediate clarity.

Often includes new users, first-time customers, or anyone unfamiliar with the brand or product.

→ “I just need to know what this means or how to do this quickly.”


2	

Medium: Requires explanation, examples, or contextual comparison

These topics are not extremely complex, but readers may need clarity, context, examples, or comparisons to understand the full meaning. Answering the FAQ directly is not enough—you must help the reader apply the concept or visualize it.

	

Topic is somewhat familiar but not immediately intuitive.

Reader can understand the basics but needs clarification to apply it.

Requires examples, comparisons, or short scenarios to make the idea practical.

Contains light jargon that can easily be explained.

There may be multiple interpretations or cases, so explanation needs focus.

The answer may require short structured elements:

pros/cons

tables

bullet-point differences

use-case examples

Function/preference benefits need to be clarified for general audiences.

Often connected to product features or user experience.

	

“How does cashback differ from discounts?”

“How to apply feature X in our daily workflow?”

“What is two-factor authentication and why does it matter?”

“How does our rewards tier system work?”

	

Users who understand the basics but need additional clarity or context.

People encountering a feature, concept, or term that is not completely new, but requires explanation to apply correctly.

Non-expert audiences who benefit from examples, comparisons, and visual aids.

Users in decision-making or learning mode, trying to understand benefits, differences, or how something works.

Typically includes regular customers, general learners, or early-stage adopters.

→ “I know the basics, but I need help understanding how this works or how it applies to me.”


3	

Hard: Requires background concepts, glossary, and guided logical explanation

These topics require the reader to understand foundational concepts, industry terms, or contextual background before the answer makes sense. The explanation should follow a logical flow, often step-by-step, so the reader can absorb complex ideas without getting lost.

	

Topic depends on industry knowledge, domain terms, or prior concepts.

Reader cannot understand the answer without learning key terms first.

Requires a logical educational flow:

Context or problem

Definition of core concepts

Explanation of mechanism or logic

Final answer or application

Often includes multi-step reasoning or cause–effect relationships.

Contains jargon or technical vocabulary that must be simplified or explained.

Incorrect structure or missing context will confuse the reader.

Requires the AI to anticipate potential misunderstandings and proactively clarify.

Suitable for educated general audiences but not experts.

	

“How does dynamic inventory forecasting work in e-commerce?”

“What are the main components of a knowledge graph?”

“How does multi-touch attribution differ from last-click attribution?”

“What is semantic search and how does it impact AEO?”

	

Readers with some prior knowledge or professional interest in the subject.

Individuals who expect structured explanations, including background concepts and terminology.

Users who can understand advanced ideas when explained clearly and logically.

People who actively seek deeper understanding, such as:

learners in the field

cross-functional professionals

practitioners in adjacent roles

They appreciate clarity but require accuracy and conceptual depth.

→ “I understand the general topic, but I need deeper insight to fully grasp the details and logic.”


4	

Expert: Specialized, deep, research-driven or professional-only topics

These are highly specialized topics relevant mainly to professionals or domain experts. Readers expect depth, accuracy, supporting materials, and references. They often require layered explanation: context → concept → mechanics → implications → examples or case studies.

	

Intended audience is domain professionals, decision-makers, or researchers.

Requires deep knowledge, precision, and accuracy; mistakes undermine credibility.

Readers expect:

frameworks

methodologies

calculations

data points

research references

case studies

Contains advanced terminology that should not be oversimplified but contextualized.

Requires multi-layered structure:

industry context

conceptual framework

technical explanation

implications

supporting evidence

Topic is not broadly known; only industry insiders will fully understand its relevance.

Readers expect nuance, edge cases, and discussion of trade-offs.

Often connected to regulation, architecture, analytics, systems design, or strategy.

Explanation must balance technical depth with readability.

	

“Evaluating the impact of transformer architecture on domain-specific LLM fine-tuning.”

“How to design an AEO-optimized entity schema for large-scale multilingual websites.”

“Case study methodologies for measuring long-tail content value in vertical search engines.”

“Regulatory requirements for cross-border data processing in financial services.”

	

Industry specialists, subject-matter experts, analysts, researchers.

Professionals who expect technical precision, depth, and correctness.

Users familiar with frameworks, methodologies, and advanced terminology.

Individuals who care about nuance, edge cases, implications, and references.

Often decision-makers who rely on detailed content for strategy, evaluation, or implementation.

They require content that speaks at a professional or academic level, not simplified explanations.→

→ “I already understand the fundamentals. I need deeper insights, technical details, and expert-level interpretation.”

Targeted Audience Category mapped to Topic complexity & Targeted Audience

Master list: refer to AEO - Input Processing - Company Context & Content Analysis

This mapping reflects how likely each of our brand's targeted audience is to consume each content complexity level, and what type of content depth they typically expect.


	Targeted Audience category	Most relevant content
1	Customers / End-Users	

Common

Easy

Basic definitions, simple guides, quick-answer FAQs

Ideal for onboarding, troubleshooting, product basics

Medium

Feature explanations, comparisons, how-to-apply guides

Helps users understand practical usage and benefits

Occasional:

Hard when explaining complex product functionality in simplified language

Rare:

Expert, unless you have expert/enterprise users needing deep technical guidance


2	Business Partners	

Common:

Medium Joint solution explanations, partnership processes, integration basics

Hard Technical integration workflows, solution architecture context, operational frameworks

Occasional:

Expert for advanced B2B or technical ecosystem materials, or to evaluate the expertise in the field to decide whether we should partner

API specs, co-sell frameworks, data governance descriptions

Rare:

Level 1 (unless general intro content)


3	Investor/Stakeholders	

Common:

Medium Business highlights, quarterly summaries, product impact explanations

Hard Market insights, technology differentiation, long-term product strategy context

Occasional:

Expert

Deep dives on innovation roadmaps, competitive moats, technical methodologies

Only when supporting analyst-level expectations

Rare:

Level 1: Too basic for investor materials


4	Employees/Talents	

Easy Company values, HR policies, onboarding content

Medium Career development frameworks, internal process guides

Occasional:

Hard

Technical & domain learning paths for upskilling

Product knowledge training

Rare:

Expert, unless content is for specialist teams (AI, engineering, legal, finance, etc.)


5	Government / Regulators	

Common

Hard

Compliance explanations, policy interpretations, operational safeguards

Clear structure + glossary required

Expert

Regulatory reports, audit documentation, standards alignment, detailed methodologies

Rare:

Easy

Medium
(Usually too shallow or informal for regulatory content)


6	Media / Industry Analysts	

Common

Medium Company updates, product messages, industry positioning

Hard Market trends, solution differentiation, competitive insights, technology narratives

Occasional:

Expert Technical deep dives for analyst briefings or thought leadership

Rare:

Easy (Analysts expect higher-level insights)


7	General Public / Community	

Common

Easy brand awareness, educational content

Medium Educational storytelling, user-friendly explanations of complex topics

Occasional:

Hard, only for public interest topics that need deeper clarity

Very rare:

Expert
(Public audiences do not typically consume expert-level content)

Public Information crawling guidelines

Reference: Google Knowledge Graph to get the full context https://developers.google.com/knowledge-graph


	Topic complexity	Purpose	What to crawl?
1	Easy	

Get quick definitions, basic explanations, common phrasing, and confirm standard terminology.

	

Reliable dictionary or glossary websites

High-authority general knowledge sites (e.g., Wikipedia for basic definitions)

Competitor FAQ pages

Official product pages from similar services

Common support/help center articles

Public documentation that gives simple definitions

Depth required:

Minimal

Scan 2–3 reputable sources to confirm consistency

No need for extensive cross-referencing or deep reading


2	Medium	Provide context, examples, comparisons, or simple operational explanations.	

High-authority educational articles 

Industry blogs or topical explainers

Public documentation from competitors offering similar functionalities

User guides, comparison pages, feature breakdowns

Product review sites that explain concepts simply

Depth required:

Moderate

Cross-reference 3–5 sources

Look for examples or common confusion areas

Identify how others differentiate concepts


3	Hard	Understand conceptual foundations, domain terminology, frameworks, and workflows.	

Industry-specific websites

Recognized technology or business publications

Whitepapers, high-authority blog posts, technical documentation

Research summaries (even non-academic, but credible)

Expert articles like from Gartner, McKinsey, IEEE Spectrum (if topic-relevant)

Product architecture/explanation docs from major providers

Depth required:

High

Cross-validate definitions and explanations from multiple expert-level sources

Identify consistent conceptual frameworks

Extract common patterns of explanation used by professionals


4	Expert	Gather deep, authoritative, and domain-specific insights with precise definitions and accurate models.	

<usually for this level, the agent needs to combine both public & internal data sources>

Peer-reviewed research papers (Google Scholar, arXiv, PubMed, etc.)

Industry research firms (Gartner, Forrester, IDC)

Regulatory bodies

Technical documentation (RFCs, technical standards, system architecture papers)

Academic institutions or professional associations

Detailed case studies and methodological papers

Expert whitepapers from market leaders

Depth required:

Very high

Must extract accurate terminology and conceptual structure

Require verification from multiple authoritative sources

Should identify nuances, edge cases, and implications

Write content

This stage does not require any sequence of steps. Instead, the agent follows a list of criteria across each area that define what a high-quality content piece should achieve—based on our research into AI visibility, competitor strengths, and market needs. These criteria act as guidelines, not rules, giving the agent direction without restricting how it must generate the content.

The agent should also actively reference competitor content to understand how the market currently explains or structures these topics. Competitor examples serve as useful benchmarks or good practices, but should be used flexibly—not copied, and not treated as rigid standards.

This approach allows the agent to remain flexible and creative, applying its knowledge in the most effective way for each topic rather than following predefined steps.

✅Outlines/Structure

This area focuses on the overall structure and flow of the content piece—how information is organized, how FAQs are sequenced, and how new topics are integrated into existing content. The goal is to ensure the content is logically arranged, easy to follow, and aligned with user intent and search behavior.


	Between	Criteria 	Description
1	Between pages	Logical structure	

Arrange content pieces in a logical flow that follows how users naturally search, read, and understand the topic.

If the page already follows a pillar–cluster logic (or any other structure logic), the new content piece must align well with the existing overall structure. Otherwise, it needs to create a corresponding Pillar → Cluster structure.

Key Indicators of a Pillar Page:

Broad, Comprehensive Topic Coverage: The page covers a wide subject area in a comprehensive but general way (e.g., "The Ultimate Guide to Content Marketing"), without going into excessive detail on every subtopic.
Lengthy Content: Pillar pages are typically long-form, often ranging from 2,000 to 10,000 words, serving as an "A-to-Z" guide for the topic.
Internal Links to Cluster Pages: The page has numerous internal links (hyperlinks) within the main content that point to more specific, detailed articles (cluster pages) on related subtopics. The anchor text for these links is usually descriptive of the subtopic content.
Central Navigation: It often includes an in-page navigation or a table of contents to help users easily jump to different sections of the broad topic, reinforcing its function as a central resource.
URL and Title Optimization: The page title, URL, and H1 tag will likely contain the main, broad keyword phrase for which the website wants to establish authority.
Key Indicators of the Cluster Structure:
Supporting Cluster Pages: There will be a collection of other, shorter, and more specific articles or blog posts on the website that delve deeply into individual subtopics mentioned in the pillar page (e.g., "How to Create a Content Marketing Strategy," "Tools for Effective Content Marketing").
Bidirectional Linking: The cluster pages should not only be linked from the pillar page but also link contextually back to the main pillar page using relevant anchor text (usually the broad topic keyword). This circular linking reinforces the topical relationship for search engines.
Logical Site Architecture: The entire site's structure around this topic feels organized and logical, showing search engines that the website is an authority on the subject as a whole, not just random keywords. 

2	Content Coverage	

Avoid redundancy by checking the whole content

Ensure the outline does not repeat questions already addressed elsewhere in the same page or site.

Example:
If “How to reset password?” already exists in a global Help Center article, don’t duplicate it on product-specific pages. Instead, link to the main article.


3	Between content (FAQs) within the same page	Logical structure	

Present information in a logical flow that matches user intent

The outline should guide readers naturally from what they want to know first to what they need to know next.
A natural and logical hierarchy. Refer to Supporting Table - Common content structuring patterns below

Example:

Start with “What is X?” before “How does X work?”

Start with simple FAQs before introducing more complex or niche ones.


4	FAQ sequences	

Sequence FAQs from broad → specific or foundational → advanced

This helps avoid confusion and builds understanding progressively.
Example:

Good:

What is Cashback?

How does Cashback work?

How is Cashback calculated?

Not good:

How is Cashback calculated?

What is Cashback?

Prioritize high-value FAQs (business, search, user demand)

Put higher-impact topics earlier in the outline for visibility and engagement.
Examples of high-value placement:

Competitive differentiators

FAQs that drive conversions

FAQs with strong search volume

FAQs related to critical user tasks

New topics should strengthen the current structure, not disrupt it.

Place new FAQs where they naturally belong based on topic similarity and user flow.

Avoid adding standalone sections that break the experience.

Example:
If the existing page has a “Payments” section, and you add a FAQ on “Why my payment failed?”, place it within the Payments section—not at the bottom of the page.


5	Information grouping	

Semantic relevance: All the content in the same page must be closely related in meaning and subject matter - discuss the same concept, process, or problem.

Examples:

“What is SKU?” + “Difference between SKU and Product ID” → Same page

“What is SKU?” + “How to build a Product Feed?” → Different pages

Ensure each section has a clear purpose and supports user tasks

Every part of the outline should help users solve a problem or understand a concept.
Example:
A section titled “Advanced Settings Explained” should only include FAQs that truly explain advanced settings—not general troubleshooting.


6	Consistent Target Audience	

All FAQs on the page must consistently target the same audience. There should be no case where intents with completely different audiences appear on the same page.

Example:

“API Authentication” (developer)
vs.

“How to view your order history” (customer)
→ Different pages

Supporting table
Table: Common Content Structuring Patterns

	Structure	Details
1	Definition → Details → Examples	

Used when introducing a concept.

Concept definition
What it is
How it works
Business/real-world use cases

2	Problem → Solution	

Used for troubleshooting or explaining pain points.

Problem description
Why it occurs
The solution

3	Challenge → Impact → Mitigation	

Used in business analysis or risk assessment.

Challenge
Consequence/impact
Recommended mitigation

4	Benefit → Explanation → Proof / Evidence	

Used in marketing, justification, or proposals.

Benefit statement 
Why it’s valuable 
Supporting data or example

5	Chronological Order (Timeline / Process Flow)	

Used when content follows time or sequence.

Step 1
Step 2
Step 3
Outcome

6	Step-by-Step (Instructional Flow)	

Used for “How to” guides.

Step 1 
Step 2
Step 3
Notes or tips

7	Compare → Contrast	

Used to differentiate between concepts.

Concept A
Concept B
Similarities
Differences
When to use each

8	Idea 1 → Idea 2 → Idea 3 (Parallel Points)	

Used for lists: benefits, components, reasons, principles.

Independent Idea 1
Independent Idea 2 
Independent Idea 3
Example

	Page Title	Existing Page?	FAQs to be created 	Outline 
1	Application of NLWeb in ecommerce	No	
Benefit of NLWeb in Ecommerce
Use cases of NLWeb in Ecommerce
	
Benefit of NLWeb in Ecommerce
Faster Product Discovery 
Higher Conversion Rates
Use cases of NLWeb in Ecommerce
AI-Driven Product Recommendations
Conversational Product Discovery
✅Content Type 

For master list definitions: refer to AEO - Input Processing - Company Context & Content Analysis

This area defines which format a content piece should take—such as a blog post, FAQ, tutorial, case study, or white paper—based on the topic, its complexity, the audience, and the business goal. Choosing the right content type ensures the information is delivered in the most effective and user-aligned way, while also matching search intent and market expectations.

The agent should use these guidelines as flexible direction, not strict rules, and always evaluate how competitors typically structure content around the same topic. Competitor references help the agent understand common patterns in the market, identify what formats perform well, and ensure that our content meets (and surpasses) the standard users expect.


	Content Type	Use This When…	Examples of Suitable Situations
1	Blog Post / Article	
Goal is visibility, organic search traffic, or brand authority
Topic requires explanation, storytelling, or insight
Medium → Hard complexity for general audience
You want to position the company as knowledgeable
	

“Understanding the future of payments in SEA”

“5 trends shaping fintech in 2025”


2	How-To Guide / Tutorial	
User intent is task completion or troubleshooting
Topic requires steps or operational clarity
Clear instruction leads to conversion or retention
	

“How to activate X feature

“Step-by-step guide to onboarding merchant accounts”


3	FAQ (Single FAQ or FAQ Group)	
Topic is specific and needs a concise answer
User search intent is question-based (“how”, “why”, “what if”)
Page needs structured, scannable content
Works for all complexity levels but answers must adapt tone
	

“Why was my payment declined?”

“What are the supported currencies?”


4	Case Study / Customer Story	
Goal is conversion, trust building, or proof of value
Topic involves showing outcomes, results, or real experiences
Targeted at partners, customers evaluating solutions, or investors
	

“How Merchant A increased approval rates by 12%”

“How Company B automated 40% of manual reviews”


5	

Landing Page 

	
Goal is focused conversion (sign-up, download, purchase)
Topic is tied to a product, feature, or offer
Minimal navigation; high clarity; persuasive tonality
	

“Try our new fraud engine — start free trial”

“Sign up for instant cross-border payments”


6	

Video Script 

	
Topic benefits from visuals or demo walkthroughs
Education is easier via motion or step-by-step demonstration
Intended for external marketing or internal training
	

Product demo explainer

Employee onboarding intro


7	

White Paper 

	
Complexity is Hard → Expert
Audience is partners, analysts, regulators, or investors
Goal is deep education, thought leadership, or lead generation
Topic requires frameworks, data, or industry analysis
	

“The architecture of next-gen payment routing systems”

“State of fraud detection in APAC 2025 Report”


8	

Infographic 

	
Topic contains data, comparisons, or workflows
Need high scan-ability or social media reach
Good for simplifying medium-complexity topics
	

“Payment flow in 6 steps”

“Top 5 reasons for checkout failure”

✅Content Length

Content length should be determined flexibly based on topic complexity and content type, ensuring the piece is long enough to provide complete, high-quality coverage while avoiding unnecessary confusion. 

The agent should produce content that is as long as needed for clarity and authority, but no longer than necessary. Length should support:

User understanding
Topical depth
Competitive parity (or advantage)
AEO visibility
General rules:
Let topic complexity drive how much explanation is needed  

Easy topics: short, concise, answer-only

Medium: examples + mild context

Hard: background + structure + definitions

Expert: models, frameworks, technical depth

Match the length to user intent

Users searching “how to reset password” → short

Users searching “how fraud scoring works” → long form as this requires context & examples to understand the whole flow

Match (and surpass) competitor depth

If competitors write 1,500-word in-depth guides → you should aim to meet or exceed that level of completeness (not necessarily word count).

If competitors write shallow 200-word pages, you can elevate yourself by producing a deeper, more structured version.

Consider business goal

Expert Visibility: More structure + detail → 800–2,000+ words

Conversion: Short, crisp → 150–400 words

Education: Medium or long form → depends on complexity

Thought leadership: Long-form → deep analysis required

Never pad content just to increase length: Length must earn its place.

If a topic is simple, keep it short.

If a topic is inherently deep, go deep.

6. Agent should decide length dynamically: Length is not manually assigned — the agent evaluates following things to produce an appropriate and strategically beneficial length.:

topic complexity

content type

intent

audience

competitor standards

Guidelines

Note: Content length guidelines are for reference only not strict requirements. The agent should generate content with a length that is appropriate for the topic, audience, and format. The goal is to ensure completeness and clarity, not to hit a specific word count. Length should remain flexible and based on context, competitive analysis, and actual user needs.


	Content Type	Easy Topic	Medium Topic	Hard Topic	Expert Topic
1	FAQ (single question)	40–120 words	80–180 words	150–300 words	200–400 words (if needed)
2	FAQ Group / Support Page	200–500 words	400–800 words	600–1,200 words	800–1,500 words
3	Blog Post / Article	600–1,000 words	1,000–1,500 words	1,500–2,500 words	2,000–3,500+ words
4	How-To Guide / Tutorial	300–600 words	600–1,200 words	1,200–2,000 words	1,500–2,500 words
5	Case Study / Customer Story	N/A (usually not for easy topics)	500–900 words	800–1,500 words	1,000–2,000 words
6	

Landing Page 

	150–300 words	200–400 words	200–450 words	200–450 words (never long)
7	

White Paper / eBook 

	N/A	2,000–4,000 words	4,000–7,000 words	5,000–10,000+ words
8	

Infographic 

	50–150 words	80–200 words	100–250 words	150–300 words
✅Language and Tone 

This area describes how the agent should adapt communication style based on topic complexity, audience, and business goal. These definitions clarify the expected voice, vocabulary level, and explanation depth for different scenarios.

Note: These guidelines are not rigid rules. They are reference points to help the agent make informed, context-aware decisions. The agent should interpret them flexibly and choose the tone that best fits the specific topic, intent, and user need—rather than strictly following the matrix in every situation.


	Conditions	Language	Tone	Rationale	Example
1	Easy Topic × Customers × Visibility/Promotion/Education Goal	
Short sentences
Basic vocabulary
Straight definitions and simple steps
Avoid any jargon
	Friendly, simple, clear, approachable	 Users need fast answers; search engines favor clarity and directness for simple	“Here’s what this means and how you can use it in just a few steps.”
2	Easy Topic × Customers × Conversion Goal
  	
Emphasize ease and benefits
Action-oriented phrasing
Remove hesitation or friction
	Reassuring, positive, supportive	Simple topics influence quick decisions; tone should remove doubt and encourage action	“It only takes a moment to get started, and you’ll enjoy immediate benefits.”
3	Medium Topic × General Public / Employees / Customers × Education Goal    	
Use analogies
Provide examples
Clarify with “This means…”
Mildly structured explanation
	Clear, guiding, patient, friendly-expert	 Medium complexity requires explanation, but audience is non-expert, so tone must stay accessible	“Think of this feature like an extra layer of protection—similar to adding a lock to your door.”
4	Medium Topic × Business Partners × Strategic Value Goal	
Balanced business + light technical tone
Highlight impact and value
Structured breakdowns
	Professional, confident, collaborative	Partners need clarity and confidence; tone must reflect business alignment and technical understanding	“This approach streamlines your integration workflow and supports faster deployment across your channels.”
5	Medium / Hard Topic × Business Partners/Investors × Strategic Goal	
Market-oriented language
Avoid technical detail unless relevant
Emphasize strategic impact
	High-level, concise, authoritative	Investors want outcomes, positioning, and strategic value—not operational or user-level detail	 “This capability strengthens our competitive moat by improving accuracy and reducing operational overhead.”
6	Hard Topic × Customers × Education/Promotion/Expert Visibility Goal	Define terms first
• Use step-by-step explanations
• Middle-complexity vocabulary
• Clear transition phrases (“To understand this…”)	 Patient, structured, explanatory	Hard topics need scaffolded learning to prevent user confusion; structure improves engagement and comprehension	 “To understand how this system works, let’s start with the core concept and build from there.”
7	Hard Topic × Industry Analysts × Visibility / Thought Leadership Goal	
Industry terminology
Data-backed insights
Competitive differentiation
Strategic implications
	Insightful, confident, authoritative	Analysts expect depth and perspective, not basic explanations; tone must position the brand as a thought leader	 “This model directly addresses a long-standing gap in the industry’s approach to cross-channel optimization.”
8	Expert Topic × Regulators × Compliance Goal	
Legal or regulatory vocabulary
No emotional or persuasive tone
Clear references to standards or requirements
	 Formal, precise, neutral	Regulatory audiences require factual accuracy, clarity, and traceability—no stylistic ambiguity	 “This mechanism adheres to the requirements outlined in Section 3.2 of the governing standard.”
9	Expert Topic × Technical Partners / Engineers / Industry expert × Educational/Expert Visibility/Promotion Goal 	
Use precise technical terminology
Provide frameworks, methods, and architecture-level explanations
Accept longer, complex sentences
	Specialist, detailed, authoritative	Highly technical audiences value precision, completeness, and domain logic; oversimplification undermines trust	“The system relies on asynchronous processing to improve throughput, with trade-offs in transactional consistency.”

Summary:

Complexity defines depth

Easy → simple tone

Hard/Expert → formal, structured, precise

Audience defines accessibility

Customers → approachable

Analysts → insightful

Regulators → formal

Engineers → technical

Business goal defines intent

Visibility → clear + neutral

Education → explanatory + supportive

Conversion → persuasive + confident

Compliance → strict + factual

✅Content Quality & Clarity

Quality & Clarity ensure that every content piece is accurate, understandable, and genuinely helpful to the reader. This area focuses on how clearly the agent explains concepts, avoids ambiguity, removes confusion, and presents information in a way that supports both comprehension and decision-making.

High-quality content should be factually correct, logically structured, easy to follow, and supported with the right level of examples or explanations based on the topic’s complexity, audience type, and business goal. Clarity is achieved when readers understand the message on the first read without needing to interpret or guess.

For this area's criteria: refer to Content Quality area in 2.2.1 AEO - Step 4: Content re-generation - AEO compliance criteria and 2.2 AEO - Assessment Criteria - Single page. Also avoid all penalty points mentioned in Assessment page.

Additional supporting criteria for quality:
Contextual Provision

Whenever possible, the agent should prioritize using internal links to connect related pages, reinforce topic relevance, and strengthen our sitewide backlink structure.

Internal references help search engines understand our content network and improve topical authority.

Experience & Expertise Demonstration

Always refer to internal business documents, validated data, and real case materials when demonstrating examples, results, workflows, or success stories.

If a case study or success story is included, it must be factual, traceable, and grounded in real company evidence.

Do not fabricate performance metrics, results, or narratives even for illustrative purposes. Authenticity is essential for trust and compliance.

Author Attribution

The agent should only include author details that are factual and verifiable, based on information found in internal business documents or credible public sources.

If the author’s credentials, experience, or background are not available from reliable data, do not generate or invent any profile information.

Attribution must maintain accuracy, authenticity, and transparency to uphold trust and avoid misleading users or search engines.

The agent should avoid embellishing or exaggerating the author’s qualifications. If information is incomplete, keep attribution simple and factual.

Overall Content Originality

The agent must not copy or replicate competitor content or external material.

All content must be original, written in our own voice, and grounded in our unique knowledge base and insights.

Search engines penalize duplicated or scraped content heavily. Being recognized as the authoritative, original source is critical for ranking, credibility, and visibility.

Competitor content should be used only as a benchmark for reference only, not as a template or source to rewrite. 

Additional supporting criteria for clarity:

	Clarity Method	When to Use	Example
1	Term Definitions	
Topic includes unfamiliar terms
Required jargon for accuracy
Medium → Hard → Expert complexity
Audience lacks domain knowledge
Avoiding misunderstanding (the term can be easily mis-interpreted)
	"In this context, semantic entities refer to distinct concepts like products, brands, or user intents.”
2	Real-World Examples	
Concept is abstract or hard to visualize
Multiple interpretations possible
Education goal
Helps readers understand application
	“For example, cashback works like store credit—it reduces your final payment automatically at checkout.”
3	Comparisons (X vs. Y)	
Users confuse two concepts
Decision-making content
Competitors frame concepts differently
Useful for differentiation
	“Unlike a discount code, cashback applies after purchase and can be used on future transactions.”
4	Case Studies / Scenarios	
Complex workflows need demonstration
Customer or Business partners or industry/expert analysts as audience
Strategy/education goal
Need to prove real-world applicability
	“After enabling Smart Routing, Merchant A reduced failed payments by 12% in the first month.”
5	Success Stories	
Conversion goal
Building confidence or reducing hesitation
Showing market proof
Partner or investor audiences
	“With our fraud detection engine, Company B lowered manual reviews by 40% without impacting approval rates.”
6	Deep Explanations (Layered Logic)	
Hard/Expert topics
Audience requires precision (engineers, analysts, regulators)
Oversimplification would cause errors
Need for conceptual depth
	“Multi-touch attribution models evaluate the contribution of each user interaction. For example, the time-decay model gives more weight to recent actions.”
7	Structural Clarity (Tables, Steps, Bullets)	
Topic has multiple components
Long explanations become overwhelming
Search visibility is important
Users need scan-ability
	

Steps example:

1. Add payment method

2. Confirm identity

3. Complete purchase


8	Simplification / Removing Details	
Audience is general consumers
Complexity Level 1 or 2
Too much detail may confuse or reduce clarity
Visibility or quick understanding goal
	“Your payment may fail due to insufficient balance or network errors. Try again or use another payment method.” (No need to explain transaction lifecycle.)
✅Content Format

Refer to Content Structure area in 2.2.1 AEO - Step 4: Content re-generation - AEO compliance criteria and 2.2 AEO - Assessment Criteria - Single page. Also avoid all penalty points mentioned in Assessment page.

Additional element in content structure: 

Title

A strong title should clearly signal the topic, match user search intent, and help the content stand out. It should balance clarity, relevance, and specificity, while remaining natural and aligned with the content itself.

1. Clarity & Directness

The title should immediately tell users what the content is about.

Use simple, unambiguous wording—avoid cleverness that hides the meaning.

Example:

Bad: “Unlocking the Power of Digital Journeys”

Good: “How Payment Routing Works: A Simple Explanation”

2. Reflect User Intent

Use natural phrasing that mirrors common queries or language patterns.
Examples:

“What Is Chargeback? Meaning, Process, and Timeline”

“How to Enable Two-Factor Authentication in Your Account”

3. Include Relevant Keywords Naturally

Insert the core keyword or topic term without stuffing. 1-2 keyword in the title is acceptable.

Phrase it in a human, readable way.

Example:

Good: “Cross-Border Payments: How They Work and Common Issues”

Bad: “Cross Border Payment Cross Border Money Transfer How To Cross Border”

4. Match the Appropriate Content Type

Blog titles can be more descriptive or narrative.

FAQ titles must be question-based.

How-to guides should begin with “How to…”.

Examples:

Blog: “5 Trends Shaping Fraud Detection in 2025”
FAQ: “Why Was My Payment Declined?”
How-To: “How to Connect Your Bank Account”

5. Provide Specificity When Needed

Titles that promise value or specificity increase engagement.

Avoid vague, generic titles.

Example:

Good: “Dispute Resolution Step-by-Step: What Happens After You Submit a Claim”

Bad: “Understanding Disputes”

6. Highlight Value or Outcome (When Appropriate)

Particularly important for conversion, education, or partner-focused content.

Example:

“Improve Checkout Success: How Smart Routing Boosts Approval Rates”

7. Be Competitive Against Market Standards

Check competitor titles to see how the topic is commonly presented.

Match market expectations

8. Avoid Clickbait or Over-Promising

Titles must stay honest and accurately reflect the content.

No exaggeration or excitement-style language.

Example:

Bad: “You Won’t Believe What Happens with Fraud Detection!”

Good “How Fraud Detection Systems Identify Suspicious Activity”

9. Keep Titles Concise

Ideal range: 50–70 characters (not a rule, just a guideline).

Long enough to be descriptive, short enough to fit in search displays.

Example: “What Is Tokenization and Why It Matters for Security” (Avoid overly short or overly long extremes.)

10. Use Formatting Patterns Consistently

Depending on content type:

Question format:

“Why…?”

“How…?”

“What is…?”

Listicles:

“X Ways to…”

“Top 5 Reasons…”

Dual-structure titles:

“Network Tokens: What They Are and How They Improve Security”

“Chargebacks: Causes, Process, and How to Reduce Them”

✅Content Coverage & Depth
Refer to Content Depth area in 2.2 AEO - Assessment Criteria - Single page. Also avoid all penalty points mentioned in Assessment page.
Additional supporting guidelines: 

	What should be done	When to do	Example
1	

Add Foundational Concepts




	
The topic cannot be understood without background knowledge
The complexity level is Medium → Hard
Users frequently misunderstand the topic
Competitors provide foundational context and rank well
	
Before explaining “multi-factor authentication,” explain what “authentication” means.
Before discussing “risk scoring,” define “risk indicators.”

2	

Add Related Subtopics or Supporting FAQs 




	
Users commonly ask follow-up questions
The content feels incomplete without addressing related angles
Competitors cover additional subtopics we don’t
Search trends show strong related queries
	If the topic is “refund process,” include “refund timeline,” “refund eligibility,” “refund tracking.”
3	

Add Use Cases or Real-Life Scenarios 

	
Users need to understand how the concept applies to them
The goal is education or reducing confusion
The content benefits from concrete demonstration
Market standards include scenario-based explanations
	
“If your payment fails due to insufficient funds, here’s what happens…”
“Here’s how a merchant might use X feature during peak sale events.”

4	

Add Step-by-Step Workflows or Processes 




	
The topic involves actions, procedures, or sequences
Users need operational clarity
The business goal is reducing support tickets or increasing adoption
Competitors have weak instructional detail (opportunity to outperform)
	
How a dispute is reviewed
How a transaction flows through the system

5	

Add Data, Metrics, or Quantitative Insight




	
The audience includes partners, analysts, investors, or technical readers
The business goal is credibility, trust, or thought leadership
We have internal validated data to support claims
	
“This reduced manual review volume by 30%.”
“Approval rates increased by 12% after implementing X.”

6	

Add Industry Context or Market Perspective 

	
The topic relates to a broader market trend
The goal is visibility, authority, or thought leadership
Analysts or advanced users are part of the target audience
	
"In the APAC market, cross-border fraud attempts increased by 18%.”
“Regulatory expectations in this area have evolved significantly.”

7	

Add Definitions, Glossaries, or Key Terms




	
The topic includes jargon, acronyms, or specialized vocabulary
Complexity is Medium → Hard → Expert
Different sources define terms inconsistently
	Define “chargeback,” “tokenization,” “KYC,” “latency.”
8	

Add Edge Cases or Exceptions

	
The topic includes conditional outcomes
Users benefit from clarity about “what happens if…”
Competitors omit this, creating confusion
	“If your bank has a maintenance window, your refund may be delayed.”
9	

Add Limitations or Constraints




	
Users need to understand prerequisites, restrictions, or boundaries
Business partners and regulators require clear disclosure
	
“This feature is available only in selected regions.”
“Processing times may vary depending on bank availability.”

10	

Add Comparative Views (options, pros/cons) 




	
Users need to choose between alternatives
The goal is education or conversion
The topic naturally contrasts with similar features
	
“Direct debit vs. credit card payments”
“Manual review vs. automated review”

11	

Add Internal Knowledge or Expert Commentary 

	
We have unique insights competitors cannot match
We want to demonstrate expertise or authority
There is documented internal knowledge that enriches the content
	“Our internal analysis shows that merchants adopting X see earlier impact in specific sectors.”
12	

Add Coverage of Competitor Gaps

	
Competitor pages are shallow or incomplete
Opportunity exists to deliver superior coverage
	

If competitors only describe “what” a feature is, include:

What, Why, How, Use cases, Tips, Examples, Edge cases.

✅Technical Compliance
(Re)Generate a valid mark-up schema suitable for the new content. Refer to AEO - Mark-up Schema generation guidelines
Other technical requirements: 
Output

☑︎ A complete new piece of content or a new content section added in existing page 

☑︎ A (revised) mark-up schema for the new content.

☑︎ Supporting Rationale: For every content piece the agent creates or enriches, include this supporting rationale so end-users and downstream systems can understand why the content was made the way it was and how decisions were reached.

Topic Complexity Evaluation
 Assigned complexity level (Easy / Medium / Hard / Expert) and 1–2 sentences justifying the classification (signals used: jargon, required background, target audience).
This explains the depth chosen and helps reviewers confirm appropriate tone/structure.
Targeted Audience Group
Primary audience (e.g., Customers — new users; Business partners — integrators) and short note on their knowledge level and expectations.
This justifies language, tone, vocabulary, examples, and authority level used.
Targeted Business goal
Primary goal (Visibility / Education / Conversion / Compliance / Thought leadership) and secondary goals if any.
This clarifies the principal performance metric the content should optimize for (traffic, sign-ups, trust, etc.).
Overall Content Reasoning / Structure Rationale
Short explanation (2–4 sentences) of the content’s structure — e.g., “Starts with definition → contextual background → examples → how-to → edge cases” — and the reason for that flow.
This makes the logic of information order explicit so we can validate the user journey and AEO alignment.
Why This Content Type Was Chosen
Reasoning linking content type to topic complexity, audience, market patterns, and competitor benchmarking (e.g., “Chosen: How-To Guide — competitors use short FAQs; our guide fills gap with steps & examples”).
Include 1–2 competitor references or notes.
This documents format choice and shows the agent considered market context rather than arbitrarily selecting a type.
Overall Summary of What the AI Wrote
2–4 sentence human-readable summary of the content: scope, key takeaways, and findings for readers.
This helps summarize for Quick reference for reviewers, editors, and downstream consumers (e.g., metadata for CMS, social copy).
Other data:
Internal links used.
External sources & citations (internal docs, whitepapers, competitor pages) with URLs or internal reference IDs.
Primary keywords used for SEO planning.

→ Above are the information that BA team would like to use to display on the UI.


