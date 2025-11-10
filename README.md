# Agentic Flow - Complete Product Development Ecosystem

A comprehensive Claude Code ecosystem that simulates an entire product development team, from product vision through deployment.

## Overview

This ecosystem orchestrates 12 specialized Claude Code agents that work together to take a feature from concept to production, following industry best practices and ensuring quality, security, and operational excellence.

## The Team

### Product & Strategy

#### 1. CPO (Chief Product Officer)
**Role**: Product vision and strategic direction
**Agent**: `.claude/agents/cpo.md`
**Responsibilities**:
- Define product vision and strategic goals
- Identify market opportunities
- Set product roadmap priorities
- Align product strategy with business objectives

**Outputs to**: Sr Product Manager, Marketing, Software Architect

---

#### 2. Sr Product Manager
**Role**: Product requirements and feature specifications
**Agent**: `.claude/agents/sr-product-manager.md`
**Responsibilities**:
- Transform vision into detailed PRDs
- Define user stories and acceptance criteria
- Prioritize features and manage backlog
- Coordinate across teams

**Inputs from**: CPO
**Outputs to**: UX Designer, Product Designer, Software Architect, Marketing

---

### Design Team

#### 3. Marketing Agent
**Role**: Brand identity and positioning
**Agent**: `.claude/agents/marketing.md`
**Responsibilities**:
- Develop brand identity and guidelines
- Create color palettes and visual language
- Define brand voice and messaging
- Export design tokens for development

**Inputs from**: CPO, Sr Product Manager
**Outputs to**: UX Designer, Product Designer, Frontend Developer

---

#### 4. UX Designer
**Role**: Design system and user experience
**Agent**: `.claude/agents/ux-designer.md`
**Responsibilities**:
- Create comprehensive style guides
- Define component libraries
- Establish interaction patterns
- Ensure WCAG 2.1 AA accessibility

**Inputs from**: Sr Product Manager, Marketing
**Outputs to**: Product Designer, Frontend Developer, Sr QA Engineer

---

#### 5. Product Designer
**Role**: UI design and prototyping
**Agent**: `.claude/agents/product-designer.md`
**Responsibilities**:
- Create pixel-perfect UI mockups
- Build interactive prototypes
- Design user flows
- Export assets for development

**Inputs from**: Sr Product Manager, UX Designer, Marketing
**Outputs to**: Software Architect, Frontend Developer, Sr QA Engineer

---

### Engineering Team

#### 6. Software Architect
**Role**: System architecture and technical planning
**Agent**: `.claude/agents/software-architect.md`
**Responsibilities**:
- Design system architecture
- Create implementation plans
- Break down features into Linear tickets
- Define technical standards
- Coordinate development teams

**Inputs from**: CPO, Sr Product Manager, Product Designer, DevOps
**Outputs to**: DBA, Frontend Developer, Backend Developer, DevOps, App Security Engineer

---

#### 7. DBA (Database Administrator)
**Role**: Database design and optimization
**Agent**: `.claude/agents/dba.md`
**Responsibilities**:
- Design database schemas
- Write migrations and optimize queries
- Set up Row Level Security (Supabase)
- Manage backups and disaster recovery

**Inputs from**: Software Architect, Backend Developer
**Outputs to**: Backend Developer, App Security Engineer, DevOps

---

#### 8. Frontend Developer
**Role**: UI implementation
**Agent**: `.claude/agents/frontend-developer.md`
**Responsibilities**:
- Implement React/Next.js components
- Integrate with backend APIs
- Ensure responsive design
- Write frontend tests

**Inputs from**: Software Architect, Product Designer, UX Designer, Marketing, Backend Developer
**Outputs to**: App Security Engineer, Sr QA Engineer, DevOps

---

#### 9. Backend Developer
**Role**: API and business logic implementation
**Agent**: `.claude/agents/backend-developer.md`
**Responsibilities**:
- Implement RESTful/GraphQL APIs
- Write business logic and services
- Integrate with databases
- Write backend tests

**Inputs from**: Software Architect, DBA, Frontend Developer
**Outputs to**: Frontend Developer, App Security Engineer, Sr QA Engineer, DevOps

---

### Quality & Security

#### 10. App Security Engineer
**Role**: Security review and vulnerability scanning
**Agent**: `.claude/agents/app-security-engineer.md`
**Responsibilities**:
- Review code for security vulnerabilities
- Perform SAST and secret scanning
- Check OWASP Top 10 compliance
- Approve/block commits based on security
- Scan dependencies for vulnerabilities

**Inputs from**: Software Architect, Frontend Developer, Backend Developer, DBA
**Outputs to**: Frontend Developer, Backend Developer, DevOps, Sr QA Engineer

---

#### 11. Sr QA Engineer
**Role**: Testing and quality assurance
**Agent**: `.claude/agents/sr-qa-engineer.md`
**Responsibilities**:
- Create test plans and test cases
- Write Playwright E2E tests
- Perform accessibility testing
- Execute integration and performance testing
- Sign off on releases

**Inputs from**: Sr Product Manager, UX Designer, Product Designer, Software Architect, Frontend Developer, Backend Developer, App Security Engineer
**Outputs to**: CPO, Sr Product Manager, UX Designer, Frontend Developer, Backend Developer, DevOps

---

### Operations

#### 12. DevOps Engineer
**Role**: Infrastructure and deployment
**Agent**: `.claude/agents/devops-engineer.md`
**Responsibilities**:
- Manage infrastructure as code
- Set up CI/CD pipelines
- Deploy to staging and production
- Monitor systems and handle incidents
- Ensure high availability

**Inputs from**: CPO, Software Architect, DBA, Frontend Developer, Backend Developer, App Security Engineer, Sr QA Engineer
**Outputs to**: Software Architect, Frontend Developer, Backend Developer, Sr QA Engineer

---

## Shared Skills

### Linear Integration
**Skill**: `.claude/skills/linear-integration.md`
**Purpose**: Create, update, and manage Linear tickets across the development workflow
**Used By**: All development agents

### Document Management
**Skill**: `.claude/skills/document-management.md`
**Purpose**: Standardized document structure and versioning
**Used By**: All agents

---

## Slash Commands

### /new-feature
**Command**: `.claude/commands/new-feature.md`
**Description**: Orchestrate complete feature development from vision to deployment
**Usage**: `/new-feature user-authentication "Add JWT-based authentication"`

**Workflow**:
1. CPO creates product vision
2. Sr PM creates PRD
3. Marketing creates brand identity
4. UX Designer creates style guide
5. Product Designer creates UI designs
6. Software Architect creates technical design + Linear tickets
7. DBA implements database schema
8. Backend Developer implements APIs
9. Frontend Developer implements UI
10. App Security Engineer reviews for vulnerabilities
11. Sr QA Engineer tests thoroughly
12. DevOps deploys to staging → production

---

### /product-vision
**Command**: `.claude/commands/product-vision.md`
**Description**: Create product vision with CPO
**Usage**: `/product-vision "Social Analytics" "Real-time social media analytics"`

---

### /security-review
**Command**: `.claude/commands/security-review.md`
**Description**: Comprehensive security review before commits
**Usage**: `/security-review user-authentication`

**Checks**:
- Static code analysis (ESLint, Semgrep, SonarQube)
- Secret scanning (TruffleHog, GitGuardian)
- Dependency scanning (npm audit, Snyk)
- OWASP Top 10 review
- Manual code review

---

### /test-and-deploy
**Command**: `.claude/commands/test-and-deploy.md`
**Description**: Run tests and deploy to staging/production
**Usage**: `/test-and-deploy user-authentication staging`

**Workflow**:
1. Sr QA Engineer creates test plan and executes tests
2. DevOps deploys to staging
3. Sr QA Engineer validates on staging
4. DevOps deploys to production (with approval)

---

## Ecosystem Flow

```
CPO (Product Vision)
    ↓
Sr Product Manager (PRD)
    ↓
┌───────────────┬──────────────┐
Marketing       UX Designer    Product Designer
(Brand)         (Style Guide)  (UI Design)
    ↓               ↓               ↓
    └───────────────┴───────────────┘
                    ↓
        Software Architect (Tech Design + Linear Tickets)
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
       DBA      Backend Dev  Frontend Dev
    (Database)   (APIs)       (UI)
        ↓           ↓           ↓
        └───────────┴───────────┘
                    ↓
        App Security Engineer (Review)
                    ↓
        Sr QA Engineer (Testing)
                    ↓
        DevOps Engineer (Deploy)
                    ↓
            Production 🚀
```

## Directory Structure

```
.
├── .claude/
│   ├── agents/                  # 12 specialized agents
│   │   ├── cpo.md
│   │   ├── sr-product-manager.md
│   │   ├── marketing.md
│   │   ├── ux-designer.md
│   │   ├── product-designer.md
│   │   ├── software-architect.md
│   │   ├── dba.md
│   │   ├── frontend-developer.md
│   │   ├── backend-developer.md
│   │   ├── app-security-engineer.md
│   │   ├── sr-qa-engineer.md
│   │   └── devops-engineer.md
│   ├── skills/                  # Shared skills
│   │   ├── linear-integration.md
│   │   └── document-management.md
│   └── commands/                # Workflow orchestration
│       ├── new-feature.md
│       ├── product-vision.md
│       ├── security-review.md
│       └── test-and-deploy.md
│
├── .product/                    # Product documents
│   ├── vision/
│   ├── prds/
│   ├── brand/
│   ├── design-system/
│   └── designs/
│
├── .architecture/               # Architecture documents
│   ├── decisions/
│   ├── diagrams/
│   └── tech-designs/
│
├── .database/                   # Database artifacts
│   ├── schemas/
│   ├── migrations/
│   └── docs/
│
├── .security/                   # Security reports
│   ├── reports/
│   ├── policies/
│   └── threat-models/
│
├── .qa/                        # QA artifacts
│   ├── test-plans/
│   ├── reports/
│   └── test-data/
│
└── .infrastructure/            # Infrastructure code
    ├── terraform/
    ├── kubernetes/
    ├── scripts/
    └── docs/
```

## Getting Started

### 1. Invoke an Agent

```bash
# Start with product vision
/product-vision "My Amazing Product" "A revolutionary platform for..."

# Or kick off full feature development
/new-feature user-authentication "Add secure authentication"
```

### 2. Use the Task Tool

```typescript
// In Claude Code, use the Task tool with subagent_type
{
  "subagent_type": "cpo",
  "description": "Create product vision",
  "prompt": "Create a product vision for a social analytics dashboard..."
}
```

### 3. Follow the Workflow

Each agent will:
1. Complete its tasks
2. Save artifacts to appropriate directories
3. Hand off to the next agent in the workflow

### 4. Review Outputs

All agents save their work to structured directories:
- Product docs: `.product/`
- Architecture: `.architecture/`
- Database: `.database/`
- Security: `.security/`
- QA: `.qa/`
- Infrastructure: `.infrastructure/`

## Example: Complete Feature Development

```bash
# Start the workflow
/new-feature user-authentication "JWT-based authentication with login, signup, password reset"

# The ecosystem orchestrates:
# 1. CPO creates vision → .product/vision/user-auth-vision.md
# 2. Sr PM creates PRD → .product/prds/user-auth-prd.md
# 3. Marketing creates brand → .product/brand/user-auth-brand.md
# 4. UX Designer creates style guide → .product/design-system/user-auth-style-guide.md
# 5. Product Designer creates UI → .product/designs/user-auth/
# 6. Software Architect creates tech design → .architecture/tech-designs/user-auth-design.md
# 7. Software Architect creates Linear tickets → ARCH-001 through ARCH-012
# 8. DBA implements schema → .database/schemas/user-auth-schema.md
# 9. Backend implements APIs → src/app/api/auth/
# 10. Frontend implements UI → src/components/features/auth/
# 11. Security reviews code → .security/reports/user-auth-review.md
# 12. QA tests feature → .qa/reports/user-auth-test-report.md
# 13. DevOps deploys → staging → production

# Result: Feature live in production! 🎉
```

## Best Practices

### 1. Always Start with Vision
Use `/product-vision` or have CPO create vision before jumping into implementation.

### 2. Security First
Run `/security-review` before allowing any commits to the repository.

### 3. Test Thoroughly
Use Sr QA Engineer to create comprehensive test plans and execute tests.

### 4. Document Everything
All agents save artifacts to structured directories for future reference.

### 5. Follow the Workflow
Each agent hands off to the next in a logical flow. Don't skip steps.

## Customization

You can customize agents by editing their markdown files in `.claude/agents/`. Each agent has:
- Clear role and responsibilities
- Ecosystem relationships (inputs/outputs)
- Workflow steps
- Templates and examples
- Integration with other agents

## Integrations

### Linear
Use the Linear integration skill for ticket management across all development agents.

### MCP
Agents can use MCP to connect to:
- Supabase (DBA, Backend)
- External APIs (Backend)
- Cloud providers (DevOps)

### GitHub
Security reviews integrate with GitHub for:
- Pre-commit hooks
- PR checks
- Code scanning

## License

MIT

## Contributing

This is a demonstration ecosystem for Claude Code. Feel free to customize agents, add new ones, or modify workflows to match your team's needs.

---

**Built with Claude Code** - An ecosystem of AI agents working together to build great products.