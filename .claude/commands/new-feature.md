---
description: Orchestrate the complete feature development workflow from vision to deployment
---

# New Feature Development Workflow

This command orchestrates the entire development ecosystem to take a feature from product vision through deployment.

## Usage

```bash
/new-feature [feature-name] [feature-description]
```

Example:
```bash
/new-feature user-authentication "Add JWT-based authentication with login, signup, and password reset"
```

## Workflow

This command coordinates all agents in the ecosystem:

### Phase 1: Product & Design (Week 1)

#### 1. CPO - Product Vision
**Agent**: `cpo`
**Action**: Create product vision and strategic direction

**Tasks**:
- Analyze market opportunity
- Define value proposition
- Set success metrics
- Create vision document in `.product/vision/`

**Output**: Product vision document
**Hands off to**: Sr Product Manager

---

#### 2. Sr Product Manager - PRD Creation
**Agent**: `sr-product-manager`
**Action**: Transform vision into detailed PRD

**Tasks**:
- Define user stories and acceptance criteria
- Specify functional and non-functional requirements
- Create prioritized feature backlog
- Save PRD to `.product/prds/`

**Output**: Comprehensive PRD
**Hands off to**: Marketing, UX Designer, Software Architect

---

#### 3. Marketing - Brand Identity
**Agent**: `marketing`
**Action**: Create brand identity and design tokens

**Tasks**:
- Define color palette
- Create typography system
- Design brand assets
- Export design tokens to `.product/brand/`

**Output**: Brand identity and design tokens
**Hands off to**: UX Designer, Product Designer

---

#### 4. UX Designer - Style Guide
**Agent**: `ux-designer`
**Action**: Create design system and style guide

**Tasks**:
- Import brand identity from Marketing
- Define component library
- Create accessibility guidelines
- Document in `.product/design-system/`

**Output**: Comprehensive style guide
**Hands off to**: Product Designer

---

#### 5. Product Designer - UI Design
**Agent**: `product-designer`
**Action**: Create high-fidelity UI designs

**Tasks**:
- Import style guide from UX Designer
- Design all UI screens
- Create interactive prototype
- Export assets to `.product/designs/`

**Output**: UI designs and assets
**Hands off to**: Software Architect

---

### Phase 2: Architecture & Planning (Week 2)

#### 6. Software Architect - Technical Design
**Agent**: `software-architect`
**Action**: Create implementation plan and architecture

**Tasks**:
- Review PRD from Sr Product Manager
- Study UI designs from Product Designer
- Design system architecture
- Create database schema design
- Define API contracts
- Break down into Linear tickets
- Save to `.architecture/tech-designs/`

**Output**: Technical design document + Linear tickets
**Hands off to**: DBA, Frontend Dev, Backend Dev, DevOps

---

### Phase 3: Implementation (Week 3-4)

#### 7. DBA - Database Implementation
**Agent**: `dba`
**Tickets**: ARCH-001, ARCH-002
**Action**: Implement database schema

**Tasks**:
- Create database tables
- Write migrations
- Set up Row Level Security
- Create indexes
- Save to `.database/`

**Output**: Database schema and migrations
**Hands off to**: Backend Developer

---

#### 8. Backend Developer - API Implementation
**Agent**: `backend-developer`
**Tickets**: ARCH-003, ARCH-004
**Action**: Implement backend APIs

**Tasks**:
- Get database schema from DBA
- Implement services and repositories
- Create API endpoints
- Add validation and error handling
- Write unit tests

**Output**: Backend implementation
**Hands off to**: App Security Engineer, Frontend Developer

---

#### 9. Frontend Developer - UI Implementation
**Agent**: `frontend-developer`
**Tickets**: ARCH-005, ARCH-006, ARCH-007
**Action**: Implement UI components

**Tasks**:
- Import design system from UX Designer
- Get UI designs from Product Designer
- Build React components
- Integrate with backend APIs
- Write component tests

**Output**: Frontend implementation
**Hands off to**: App Security Engineer

---

### Phase 4: Security & Quality (Week 5)

#### 10. App Security Engineer - Security Review
**Agent**: `app-security-engineer`
**Action**: Comprehensive security review

**Tasks**:
- Review frontend code for XSS, CSRF
- Review backend code for SQL injection, auth issues
- Scan for secrets and vulnerabilities
- Run SAST tools
- Create security report in `.security/reports/`

**Output**: Security review report + required fixes
**Hands off to**: Developers (if issues) → QA Engineer (if approved)

---

#### 11. Sr QA Engineer - Testing
**Agent**: `sr-qa-engineer`
**Action**: Comprehensive testing

**Tasks**:
- Create test plan
- Write Playwright E2E tests
- Write API integration tests
- Run accessibility tests
- Perform manual exploratory testing
- Create test report in `.qa/reports/`

**Output**: Test execution report + bug tickets
**Hands off to**: Developers (if bugs) → DevOps (if passing)

---

### Phase 5: Deployment (Week 6)

#### 12. DevOps Engineer - Staging Deployment
**Agent**: `devops-engineer`
**Action**: Deploy to staging environment

**Tasks**:
- Run database migrations
- Deploy backend to staging
- Deploy frontend to staging
- Run smoke tests
- Monitor metrics

**Output**: Staging deployment
**Hands off to**: QA Engineer for final testing

---

#### 13. Sr QA Engineer - Staging Validation
**Agent**: `sr-qa-engineer`
**Action**: Validate on staging

**Tasks**:
- Run full regression suite
- Perform final manual testing
- Sign off for production

**Output**: Production approval
**Hands off to**: DevOps Engineer

---

#### 14. DevOps Engineer - Production Deployment
**Agent**: `devops-engineer`
**Action**: Deploy to production

**Tasks**:
- Create production release
- Run database migrations
- Deploy to production
- Monitor metrics and logs
- Verify health checks

**Output**: Production deployment
**Status**: ✅ Feature complete!

---

## Command Implementation

When you run `/new-feature user-authentication "Add authentication"`, the command:

1. **Creates project structure**:
```bash
mkdir -p .product/{vision,prds,brand,design-system,designs}
mkdir -p .architecture/{tech-designs,diagrams,decisions}
mkdir -p .database/{schemas,migrations}
mkdir -p .security/reports
mkdir -p .qa/{test-plans,reports}
mkdir -p .infrastructure
```

2. **Initiates CPO agent** to create product vision

3. **Passes vision to Sr PM** for PRD creation

4. **Coordinates design team** (Marketing → UX → Product Designer)

5. **Hands off to Software Architect** for technical planning

6. **Creates Linear tickets** and assigns to development team

7. **Orchestrates development** (DBA → Backend → Frontend in parallel)

8. **Triggers security review** before allowing commits

9. **Runs QA testing** suite

10. **Manages deployment** through staging to production

## Example Output

```
🚀 Starting new feature development: user-authentication

📋 Phase 1: Product & Design
  ✅ CPO created product vision
  ✅ Sr PM created PRD
  ✅ Marketing created brand identity
  ✅ UX Designer created style guide
  ✅ Product Designer created UI designs

🏗️ Phase 2: Architecture
  ✅ Software Architect created technical design
  ✅ Created 12 Linear tickets

💻 Phase 3: Implementation
  ✅ DBA: Database schema implemented (ARCH-001, ARCH-002)
  ✅ Backend: API implemented (ARCH-003, ARCH-004)
  ✅ Frontend: UI implemented (ARCH-005, ARCH-006, ARCH-007)

🔒 Phase 4: Security & Quality
  ✅ App Security Engineer: Security review passed
  ✅ Sr QA Engineer: All tests passing (95% pass rate)

🚀 Phase 5: Deployment
  ✅ DevOps: Deployed to staging
  ✅ QA: Staging validation passed
  ✅ DevOps: Deployed to production

✅ Feature complete! user-authentication is live in production.

📊 Summary:
- Total time: 6 weeks
- Tickets completed: 12/12
- Tests passing: 95%
- Security issues: 0 critical, 2 low (fixed)
- Production deployment: successful

📁 Documentation:
- Vision: .product/vision/user-auth-vision.md
- PRD: .product/prds/user-auth-prd.md
- Tech Design: .architecture/tech-designs/user-auth-design.md
- Security Report: .security/reports/user-auth-security-review.md
- Test Report: .qa/reports/user-auth-test-report.md
```

## Customization

You can customize the workflow by specifying options:

```bash
# Skip certain phases
/new-feature user-auth "..." --skip-design

# Fast-track for small features
/new-feature small-fix "..." --fast-track

# Specify priority
/new-feature critical-bug "..." --priority=urgent

# Assign to specific team
/new-feature backend-api "..." --team=backend
```

## Related Commands

- `/product-vision` - Create just the product vision (CPO)
- `/create-prd` - Create just the PRD (Sr PM)
- `/implement-feature` - Skip planning, go straight to implementation
- `/deploy-feature` - Deploy an implemented feature
