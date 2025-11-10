---
description: Create a product vision with CPO and initiate the product development workflow
---

# Create Product Vision

Invoke the CPO (Chief Product Officer) agent to create a comprehensive product vision document.

## Usage

```bash
/product-vision [product-name] [brief-description]
```

Example:
```bash
/product-vision "Project Management Platform" "A collaborative platform for managing software projects"
```

## What This Command Does

1. **Invokes CPO agent** with the product idea
2. **Analyzes market opportunity** and target users
3. **Defines value proposition** and strategic goals
4. **Creates vision document** in `.product/vision/`
5. **Hands off to Sr Product Manager** for PRD creation

## CPO Agent Actions

The CPO will:

- Research target market and competitors
- Identify user needs and pain points
- Define product vision statement
- Set success metrics and KPIs
- Outline strategic goals and roadmap
- Create comprehensive vision document

## Example Interaction

```
User: /product-vision "Social Analytics Dashboard" "Real-time social media analytics"

CPO Agent: I'll create a product vision for the Social Analytics Dashboard.

1. Analyzing market opportunity...
   - Market size: $X billion
   - Target audience: Marketing professionals, agencies
   - Key competitors: Hootsuite, Buffer, Sprout Social

2. Defining value proposition...
   - Real-time analytics across all platforms
   - AI-powered insights and recommendations
   - Unified dashboard experience

3. Setting success metrics...
   - User acquisition: 10,000 users in 6 months
   - Engagement: 70% weekly active users
   - Revenue: $500K ARR in year 1

4. Creating vision document...
   ✅ Saved to .product/vision/social-analytics-vision.md

Next Steps:
- Review vision document
- If approved, run `/create-prd` to create detailed requirements
- Or run `/new-feature` to kickoff full development workflow
```

## Vision Document Structure

The CPO creates a document with:

```markdown
# Product Vision: [Product Name]

## Vision Statement
[Inspiring one-paragraph vision]

## Problem Statement
[What problem are we solving?]

## Target Users
- **Primary**: [Description]
- **Secondary**: [Description]

## Value Proposition
[Unique value we provide]

## Success Metrics
- [Metric 1]: [Target]
- [Metric 2]: [Target]

## Strategic Goals
1. [Goal 1]
2. [Goal 2]

## Roadmap Priorities
- **Phase 1** (0-3 months): [Features]
- **Phase 2** (3-6 months): [Features]
- **Phase 3** (6-12 months): [Features]

## Competitive Landscape
[Analysis of competitors]

## Go-to-Market Strategy
[High-level GTM approach]
```

## Follow-up Actions

After the CPO creates the vision:

1. **Review and approve** the vision document
2. **Run `/create-prd`** to have Sr PM create detailed requirements
3. **Or run `/new-feature`** to execute the full development workflow
4. **Share with stakeholders** for alignment

## Related Commands

- `/create-prd` - Create PRD from vision (next step)
- `/new-feature` - Full feature development workflow
- `/align-architect` - Discuss technical feasibility with Software Architect
