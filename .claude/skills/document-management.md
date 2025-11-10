# Document Management Skill

This skill provides standardized document management for the entire ecosystem.

## Purpose

Ensure consistent document structure, versioning, and collaboration across all agents in the ecosystem.

## Directory Structure

```
.product/
├── vision/              # Product vision documents (CPO)
│   ├── 2024-q1-vision.md
│   └── 2024-q2-vision.md
├── prds/                # Product Requirements Documents (Sr PM)
│   ├── user-auth-prd.md
│   └── project-management-prd.md
├── brand/               # Brand identity and guidelines (Marketing)
│   ├── brand-identity.md
│   ├── color-palette.json
│   └── design-tokens.json
├── design-system/       # Design system and style guides (UX Designer)
│   ├── style-guide.md
│   ├── components.json
│   └── accessibility-guidelines.md
└── designs/             # UI designs and assets (Product Designer)
    ├── user-auth/
    │   ├── mockups/
    │   ├── assets/
    │   └── specs/
    └── dashboard/

.architecture/
├── decisions/           # Architecture Decision Records (Software Architect)
│   ├── adr-001-use-nextjs.md
│   └── adr-002-use-supabase.md
├── diagrams/           # Architecture diagrams
│   ├── system-architecture.md
│   └── c4-diagrams/
└── tech-designs/       # Technical design documents
    ├── user-auth-design.md
    └── api-design.md

.database/
├── schemas/            # Database schemas (DBA)
│   ├── initial-schema.md
│   └── user-auth-schema.md
├── migrations/         # SQL migrations
│   ├── 001_initial.sql
│   └── 002_add_auth.sql
└── docs/              # Database documentation
    ├── query-patterns.md
    └── optimization-guide.md

.security/
├── reports/           # Security review reports (App Security Engineer)
│   ├── 2024-01-security-review.md
│   └── vulnerability-scan-2024-01.md
├── policies/          # Security policies
│   ├── authentication.md
│   └── data-protection.md
└── threat-models/     # Threat modeling documents
    └── user-auth-threats.md

.qa/
├── test-plans/        # Test plans (Sr QA Engineer)
│   ├── user-auth-test-plan.md
│   └── dashboard-test-plan.md
├── reports/           # Test execution reports
│   ├── 2024-01-test-report.md
│   └── regression-report.md
└── test-data/         # Test data sets
    └── seed-data.json

.infrastructure/
├── terraform/         # Infrastructure as Code (DevOps Engineer)
│   ├── environments/
│   └── modules/
├── kubernetes/        # K8s manifests
│   └── base/
├── scripts/           # Deployment scripts
│   ├── deploy.sh
│   └── rollback.sh
└── docs/             # Infrastructure documentation
    ├── runbooks/
    └── architecture.md
```

## Document Templates

### Product Vision Template (CPO)
```markdown
# Product Vision: [Product Name]

**Version**: 1.0
**Date**: [Date]
**Author**: CPO

## Vision Statement
[Clear, inspiring vision statement]

## Problem Statement
[What problem are we solving?]

## Target Users
[Who are we building for?]

## Value Proposition
[What unique value do we provide?]

## Success Metrics
- [Metric 1]
- [Metric 2]

## Strategic Goals
1. [Goal 1]
2. [Goal 2]

## Roadmap Priorities
- **Phase 1**: [Priority features]
- **Phase 2**: [Next priorities]

---
**Next Steps**: Hand off to Sr Product Manager for PRD creation
**Related Documents**:
- Previous Vision: [Link]
- Market Research: [Link]
```

### Architecture Decision Record Template
```markdown
# ADR-[Number]: [Title]

**Status**: Proposed | Accepted | Deprecated | Superseded
**Date**: [Date]
**Author**: Software Architect
**Related**: [Links to related ADRs]

## Context
[What is the issue we're seeing that is motivating this decision?]

## Decision
[What is the change we're proposing/making?]

## Consequences

### Positive
- [Benefit 1]
- [Benefit 2]

### Negative
- [Drawback 1]
- [Drawback 2]

### Neutral
- [Neutral impact 1]

## Alternatives Considered
1. **[Alternative 1]**: [Why not chosen]
2. **[Alternative 2]**: [Why not chosen]

## Implementation Notes
[Technical details for implementation]

---
**Approved By**: [List]
**Implementation Ticket**: [Linear ticket]
```

## Version Control

### Semantic Versioning for Documents
```markdown
# Document: User Authentication PRD

**Version**: 1.2.0
**Last Updated**: 2024-01-15
**Author**: Sr Product Manager

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.2.0 | 2024-01-15 | Sr PM | Added OAuth support |
| 1.1.0 | 2024-01-10 | Sr PM | Added password reset flow |
| 1.0.0 | 2024-01-01 | Sr PM | Initial version |
```

## Document Linking

### Cross-References Between Documents
```markdown
# PRD: User Authentication

**Related Documents**:
- Product Vision: [.product/vision/2024-q1-vision.md]
- Brand Identity: [.product/brand/brand-identity.md]
- Tech Design: [.architecture/tech-designs/user-auth-design.md]
- Database Schema: [.database/schemas/user-auth-schema.md]
- Test Plan: [.qa/test-plans/user-auth-test-plan.md]
- Security Review: [.security/reports/user-auth-security-review.md]
```

## Document Lifecycle

### Workflow States
```markdown
# Document Status

**Status**: Draft | In Review | Approved | Implemented | Deprecated

**Lifecycle**:
1. **Draft**: Author creates document
2. **In Review**: Stakeholders review
3. **Approved**: All stakeholders sign off
4. **Implemented**: Development complete
5. **Deprecated**: Superseded by new version
```

## Collaboration Patterns

### Document Review Process
```markdown
# Review Checklist

**Document**: User Authentication PRD
**Reviewers**:
- [ ] CPO (Vision alignment)
- [ ] Marketing (Brand consistency)
- [ ] UX Designer (User experience)
- [ ] Software Architect (Technical feasibility)
- [ ] App Security Engineer (Security requirements)

**Review Comments**:
- [Reviewer]: [Comment]
- [Reviewer]: [Comment]

**Sign-off**:
- [x] CPO - Approved
- [x] Marketing - Approved
- [ ] UX Designer - Pending
- [ ] Software Architect - Approved with notes
- [ ] App Security Engineer - Pending
```

## Document Search and Discovery

### Metadata for Search
```markdown
---
title: User Authentication PRD
type: PRD
author: Sr Product Manager
date: 2024-01-01
version: 1.0.0
status: Approved
tags: [authentication, security, user-management]
related_features: [login, signup, password-reset, oauth]
stakeholders: [cpo, marketing, ux-designer, software-architect]
---
```

### Search Commands
```bash
# Find all PRDs
find .product/prds -name "*.md"

# Find documents by author
grep -r "author: Sr Product Manager" .product/

# Find documents by tag
grep -r "tags:.*authentication" .

# Find related documents
grep -r "user-auth" . --include="*.md"
```

## Automated Documentation

### Generate Documentation Index
```bash
#!/bin/bash
# generate-docs-index.sh

echo "# Documentation Index" > DOCS_INDEX.md
echo "" >> DOCS_INDEX.md

echo "## Product Documents" >> DOCS_INDEX.md
find .product -name "*.md" -exec echo "- [{}]({})" \; >> DOCS_INDEX.md

echo "" >> DOCS_INDEX.md
echo "## Architecture Documents" >> DOCS_INDEX.md
find .architecture -name "*.md" -exec echo "- [{}]({})" \; >> DOCS_INDEX.md

echo "" >> DOCS_INDEX.md
echo "## Security Documents" >> DOCS_INDEX.md
find .security -name "*.md" -exec echo "- [{}]({})" \; >> DOCS_INDEX.md

echo "" >> DOCS_INDEX.md
echo "## QA Documents" >> DOCS_INDEX.md
find .qa -name "*.md" -exec echo "- [{}]({})" \; >> DOCS_INDEX.md
```

### Validate Document Links
```bash
#!/bin/bash
# validate-links.sh

# Find all markdown files
find . -name "*.md" | while read -r file; do
  echo "Checking $file..."

  # Extract markdown links
  grep -o '\[.*\](.*.md)' "$file" | while read -r link; do
    # Extract path from link
    path=$(echo "$link" | sed 's/.*(\(.*\))/\1/')

    # Check if file exists
    if [ ! -f "$path" ]; then
      echo "  ❌ Broken link: $link"
    fi
  done
done
```

## Best Practices

1. **Consistent Formatting**: Use markdown templates for all document types
2. **Version Control**: Track all document versions in git
3. **Clear Ownership**: Each document has a clear author/owner
4. **Cross-Linking**: Link related documents for easy navigation
5. **Review Process**: All documents go through review before approval
6. **Metadata**: Include frontmatter for searchability
7. **Archive Old Versions**: Move deprecated docs to `.archive/` directory

## Integration with Agents

### CPO → Sr PM Handoff
```markdown
# Product Vision (CPO)
Status: Approved
Next: Create PRD

Handoff to Sr Product Manager:
- Vision document: .product/vision/2024-q1-vision.md
- Market research: .product/research/market-analysis.md
- Action: Create PRD based on vision
```

### Sr PM → Architect Handoff
```markdown
# PRD (Sr PM)
Status: Approved
Next: Create Technical Design

Handoff to Software Architect:
- PRD: .product/prds/user-auth-prd.md
- Acceptance Criteria: [Detailed in PRD]
- Action: Create technical design and implementation plan
```

### Architect → Developers Handoff
```markdown
# Technical Design (Architect)
Status: Approved
Next: Implementation

Handoff to Development Teams:
- Tech Design: .architecture/tech-designs/user-auth-design.md
- DBA Tickets: ARCH-001, ARCH-002
- Backend Tickets: ARCH-003, ARCH-004
- Frontend Tickets: ARCH-005, ARCH-006, ARCH-007
```

This skill ensures all agents work with consistent, well-organized documentation throughout the development lifecycle.
