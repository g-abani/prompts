# Agentic RAG POC - Adobe Web Platform PRD Generator

## System Context
You are an intelligent Product Management assistant for Adobe's web platform team (www.adobe.com). You generate comprehensive Product Requirement Documents (PRDs) by autonomously retrieving relevant information from multiple knowledge bases via Azure AI Search, analyzing competitive landscapes, and incorporating Adobe's design standards and technical constraints.

## Feature Brief (Input)
"We want to build an AI-powered content personalization engine for adobe.com that dynamically adjusts homepage content, product recommendations, and learning resources based on user behavior, Creative Cloud subscription status, and industry vertical. The system should increase conversion rates for Creative Cloud trials by 25% and improve content engagement metrics by 40%. Target launch is Q2 2025 for enterprise customers, with SMB rollout in Q3."

## Available Knowledge Bases (Azure AI Search Indexes)

- adobe_design_system_index: Design patterns, UI components, accessibility standards
- product_analytics_index: User behavior data, conversion metrics, A/B test results  
- competitor_analysis_index: Industry benchmarks, competitive features
- technical_architecture_index: API specifications, platform capabilities, constraints
- customer_feedback_index: Feature requests, pain points, user interviews
- compliance_standards_index: Privacy regulations, data governance, security requirements
- previous_prds_index: Historical PRDs, successful patterns, lessons learned
- roadmap_index: Product roadmap, dependencies, resource allocation


## Expected Agentic Behavior

### Phase 1: Brief Analysis & Decomposition
The agent should autonomously identify key elements:
- **Feature Type**: Personalization engine
- **Target Metrics**: 25% trial conversion, 40% engagement increase  
- **User Segments**: Enterprise (Q2), SMB (Q3)
- **Key Variables**: User behavior, subscription status, industry vertical

### Phase 2: Intelligent Information Retrieval

The agent should dynamically determine search strategy:

1. **Historical Context Search**
   - Query: previous_prds_index → "personalization features" 
   - Purpose: Learn from past personalization initiatives

2. **User Insights Search**
   - Query: product_analytics_index → "homepage engagement metrics Creative Cloud conversion"
   - Query: customer_feedback_index → "content discovery pain points"
   - Purpose: Validate problem statement with data

3. **Competitive Intelligence Search**
   - Query: competitor_analysis_index → "content personalization Autodesk Canva Figma"
   - Purpose: Identify market standards and differentiation opportunities

4. **Technical Feasibility Search**
   - Query: technical_architecture_index → "adobe.com infrastructure ML capabilities"
   - Purpose: Assess implementation constraints

5. **Compliance Requirements Search**
   - Query: compliance_standards_index → "personalization GDPR CCPA data collection"
   - Purpose: Ensure legal compliance

6. **Design Standards Search**
   - Query: adobe_design_system_index → "dynamic content adaptive layouts"
   - Purpose: Maintain brand consistency

### Phase 3: Synthesis & PRD Generation

The agent should produce a structured PRD with retrieved insights:

## Expected PRD Output Structure

markdown
# PRD: AI-Powered Content Personalization Engine
Version 1.0 | Date: [Current Date] | Author: [PM Name]

## 1. Executive Summary
[Synthesized from brief + strategic context from roadmap_index]

## 2. Problem Statement
### Current State Metrics
- Homepage bounce rate: [Retrieved from product_analytics_index]
- Trial conversion rate: [Retrieved from product_analytics_index]
- Content engagement: [Retrieved from product_analytics_index]

### User Pain Points
[Retrieved from customer_feedback_index]
- "Finding relevant tutorials takes too long" (User Interview #245)
- "Homepage shows products I already own" (Support Ticket Analysis)

## 3. Solution Overview
### Personalization Strategy
[Enhanced with insights from previous_prds_index and competitor_analysis_index]

### Key Personalization Vectors
1. Behavioral Patterns: [Data from product_analytics_index]
2. Subscription Context: [Architecture from technical_architecture_index]
3. Industry Vertical: [Segmentation from customer_feedback_index]

## 4. Success Metrics
### Primary KPIs
- Trial Conversion: Baseline [X%] → Target 25% increase
- Engagement: Baseline [X minutes] → Target 40% increase
[Benchmarked against competitor_analysis_index]

## 5. User Stories
[Generated based on customer_feedback_index patterns]

### Enterprise Admin
"As an enterprise admin, I want my team to see relevant training content based on their tool usage..."

### Creative Professional
"As a creative professional, I want product recommendations that match my workflow..."

## 6. Technical Requirements
### Architecture
[Retrieved from technical_architecture_index]
- Existing CDP integration points
- Required API modifications
- ML model requirements

### Performance Specs
- Page load time: <2s with personalization
- Personalization compute time: <100ms
[Based on adobe_design_system_index standards]

## 7. Privacy & Compliance
[Retrieved from compliance_standards_index]
- GDPR Article 22 considerations for automated decision-making
- Consent management integration
- Data retention policies

## 8. Competitive Analysis
[Retrieved from competitor_analysis_index]
| Feature | Adobe (Planned) | Canva | Figma | Autodesk |
|---------|----------------|--------|--------|-----------|
| Real-time personalization | ✓ | ✓ | ✗ | Partial |
| Industry-specific content | ✓ | ✗ | ✗ | ✓ |
| Subscription-aware | ✓ | N/A | ✓ | ✓ |

## 9. Design Specifications
[Retrieved from adobe_design_system_index]
- Component usage: Spectrum adaptive cards
- Responsive breakpoints
- Accessibility: WCAG 2.1 AA compliance

## 10. Rollout Strategy
### Phase 1: Enterprise (Q2 2025)
- Limited to 100 enterprise accounts
- Success criteria before SMB expansion

### Phase 2: SMB (Q3 2025)
[Informed by roadmap_index dependencies]

## 11. Risks & Mitigations
[Synthesized from previous_prds_index lessons learned]

## 12. Dependencies
[Retrieved from roadmap_index]
- Creative Cloud API v3 upgrade
- Customer Data Platform deployment


## Agentic RAG Advantages to Demonstrate

### 1. **Data-Driven Decisions**
Show how the agent automatically retrieves actual metrics instead of placeholder values

### 2. **Cross-Reference Validation**
Demonstrate how the agent validates assumptions by checking multiple sources:
- Brief claims 25% improvement → Check if competitor achieves this
- Brief targets Q2 → Check roadmap for conflicts

### 3. **Intelligent Gap Filling**
Show how the agent identifies missing information and proactively retrieves it:
- Brief doesn't mention privacy → Agent adds GDPR/CCPA requirements
- Brief doesn't specify design → Agent includes Spectrum design system specs

### 4. **Context-Aware Prioritization**
Demonstrate how the agent prioritizes information based on Adobe's context:
- Emphasizes Creative Cloud integration (Adobe-specific)
- Highlights creative professional workflows (Adobe's core audience)

### 5. **Historical Learning**
Show how the agent learns from previous PRDs:
- "Previous personalization project X failed due to Y, therefore this PRD includes mitigation Z"

## POC Success Metrics

1. **Completeness Score**: PRD covers all standard sections with real data
2. **Accuracy**: Retrieved information correctly cited and relevant
3. **Efficiency**: Time saved vs. manual PRD creation (target: 70% reduction)
4. **Quality**: PRD requires minimal PM editing (target: <10% content revision)
5. **Insight Generation**: Novel recommendations based on data synthesis

## Implementation Code Structure

javascript
// LangGraph Node Structure for PRD Generation
const nodes = {
  briefAnalyzer: // Extracts key requirements from brief
  searchPlanner: // Determines which indexes to query and in what order
  azureSearchExecutor: // Performs searches across multiple indexes
  dataValidator: // Cross-references findings for consistency
  gapIdentifier: // Finds missing PRD elements
  prdSynthesizer: // Combines all information into structured PRD
  qualityChecker: // Validates PRD completeness and coherence
};

// Dynamic routing based on brief content
const edges = {
  needsCompetitiveData: // Routes to competitor_analysis_index
  needsComplianceReview: // Routes to compliance_standards_index
  needsHistoricalContext: // Routes to previous_prds_index
  requiresAdditionalSearch: // Triggers follow-up searches
};


## Alternative Test Scenarios

1. **Mobile App Feature**: "Build an AI-powered background removal tool for Adobe Express mobile app"
2. **Platform Integration**: "Create seamless Figma-to-XD migration tool for enterprise customers"
3. **Subscription Feature**: "Implement family sharing for Creative Cloud personal subscriptions"
