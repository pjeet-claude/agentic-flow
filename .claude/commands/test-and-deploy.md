---
description: Run comprehensive testing and deploy to staging/production
---

# Test and Deploy

Orchestrate QA testing and deployment workflow through staging to production.

## Usage

```bash
/test-and-deploy [feature-name] [environment]
```

Examples:
```bash
# Deploy to staging
/test-and-deploy user-authentication staging

# Deploy to production (requires staging approval)
/test-and-deploy user-authentication production
```

## Workflow

### Stage 1: QA Testing

#### Sr QA Engineer - Create Test Plan
**Agent**: `sr-qa-engineer`

**Actions**:
1. Review PRD and acceptance criteria
2. Create comprehensive test plan
3. Write Playwright E2E tests
4. Write API integration tests
5. Prepare test data

**Output**: Test plan in `.qa/test-plans/`

---

#### Sr QA Engineer - Execute Tests
**Agent**: `sr-qa-engineer`

**Actions**:
1. Run Playwright E2E tests across browsers
2. Run API integration tests
3. Run accessibility tests (WCAG 2.1 AA)
4. Run performance tests (Lighthouse)
5. Execute manual exploratory testing
6. Generate test execution report

**Output**: Test report in `.qa/reports/`

---

### Stage 2: Staging Deployment

#### DevOps Engineer - Deploy to Staging
**Agent**: `devops-engineer`

**Actions**:
1. Build Docker image
2. Run database migrations
3. Deploy to staging environment
4. Run smoke tests
5. Monitor metrics

**Output**: Staging deployment URL

---

### Stage 3: Staging Validation

#### Sr QA Engineer - Validate Staging
**Agent**: `sr-qa-engineer`

**Actions**:
1. Run full regression suite on staging
2. Perform manual testing
3. Validate all acceptance criteria
4. Sign off for production or report bugs

**Decision**:
- ✅ **Pass**: Approve for production
- ❌ **Fail**: Create bug tickets, block production

---

### Stage 4: Production Deployment

#### DevOps Engineer - Deploy to Production
**Agent**: `devops-engineer`
**Requires**: QA sign-off

**Actions**:
1. Create production release tag
2. Run production database migrations
3. Deploy to production with blue-green strategy
4. Run health checks
5. Monitor metrics and logs
6. Verify successful deployment

**Output**: Production deployment

---

## Example Interaction

```
User: /test-and-deploy user-authentication staging

🧪 Phase 1: QA Testing

Sr QA Engineer: Creating test plan...
  ✅ Test plan created: .qa/test-plans/user-auth-test-plan.md
  - 45 test cases defined
  - Test data prepared

Sr QA Engineer: Executing tests...

  🎭 E2E Tests (Playwright)
    ✅ Login - Happy path (Chrome, Firefox, Safari)
    ✅ Login - Invalid password
    ✅ Signup - New user
    ✅ Signup - Validation errors
    ✅ Password reset flow
    ✅ Keyboard navigation
    Results: 42/45 passed (93%)

  🔌 API Integration Tests
    ✅ POST /api/auth/signup
    ✅ POST /api/auth/login
    ✅ POST /api/auth/logout
    ✅ GET /api/auth/me
    Results: 12/12 passed (100%)

  ♿ Accessibility Tests (WCAG 2.1 AA)
    ✅ Login page: 0 violations
    ⚠️ Signup page: 2 warnings (color contrast)
    Results: AA compliant with minor warnings

  ⚡ Performance Tests (Lighthouse)
    ✅ Login page: 95/100
    ✅ Signup page: 92/100
    Results: All pages > 90

  📊 Test Summary:
    - Total: 57 tests
    - Passed: 54 (95%)
    - Failed: 3
    - Blocked: 0

  ❌ Failed Tests:
    - TC-023: Signup with existing email (timeout)
    - TC-034: Password reset email delivery (flaky)
    - TC-041: OAuth Google login (blocked - not implemented)

🐛 Creating bug tickets...
  ✅ BUG-101: Signup timeout with existing email
  ✅ BUG-102: Password reset email flaky

  Note: TC-041 blocked due to unimplemented feature (not a bug)

📝 Test Report: .qa/reports/user-auth-test-report-2024-01-15.md

⚠️ Recommendation: Fix BUG-101 and BUG-102 before staging deployment

Continue to staging? (y/n)
```

```
User: n

Workflow paused. Please fix bugs and re-run /test-and-deploy
```

After fixes:

```
User: /test-and-deploy user-authentication staging

Sr QA Engineer: Re-running failed tests...
  ✅ TC-023: Signup with existing email - FIXED
  ✅ TC-034: Password reset email - FIXED

  📊 Final Results: 56/56 passed (100%)

✅ All tests passing. Proceeding to staging deployment.

🚀 Phase 2: Staging Deployment

DevOps Engineer: Deploying to staging...

  📦 Building Docker image...
    ✅ Image built: myapp:user-auth-abc123

  🗄️ Running database migrations...
    ✅ Migration 003_add_auth_tables.sql applied

  🚀 Deploying to ECS Staging...
    ✅ Task definition updated
    ✅ Service updated
    ✅ Deployment successful

  ✅ Smoke tests passed
  ✅ Health check: https://staging.myapp.com/api/health

  📊 Staging Metrics:
    - Response time: 150ms (p95)
    - Error rate: 0%
    - CPU: 25%
    - Memory: 40%

✅ Staging deployment complete!
  URL: https://staging.myapp.com

🧪 Phase 3: Staging Validation

Sr QA Engineer: Running regression suite on staging...

  🎭 E2E Tests on Staging
    ✅ All user flows tested
    ✅ Cross-browser testing passed
    ✅ Mobile responsiveness verified

  🔌 API Integration Tests
    ✅ All endpoints working
    ✅ Rate limiting verified
    ✅ Error handling correct

  ♿ Accessibility Re-check
    ✅ All pages WCAG 2.1 AA compliant

  ⚡ Performance on Staging
    ✅ All pages load < 2s
    ✅ API responses < 200ms
    ✅ Lighthouse scores > 90

  📋 Acceptance Criteria Review:
    ✅ Users can sign up with email/password
    ✅ Users can log in
    ✅ Users can reset password
    ✅ Sessions persist correctly
    ✅ Users can log out

  ✅ All acceptance criteria met!

📝 Final Report: .qa/reports/user-auth-staging-validation.md

✅ APPROVED FOR PRODUCTION DEPLOYMENT

Ready to deploy to production? (y/n)
```

```
User: y

🚀 Phase 4: Production Deployment

DevOps Engineer: Deploying to production...

  🏷️ Creating release tag...
    ✅ Tagged: v1.2.0

  🗄️ Running production migrations...
    ⚠️ Backup created: prod-backup-2024-01-15.sql
    ✅ Migration applied successfully
    ✅ Rollback script ready

  🚀 Deploying with blue-green strategy...
    ✅ Green environment deployed
    ✅ Health checks passed
    ✅ Switching traffic to green
    ✅ Blue environment standby for rollback

  🔍 Post-deployment checks...
    ✅ Health check: https://myapp.com/api/health
    ✅ Smoke tests passed
    ✅ No errors in logs
    ✅ Metrics normal

  📊 Production Metrics (first 5 minutes):
    - Response time: 180ms (p95)
    - Error rate: 0%
    - CPU: 30%
    - Memory: 45%
    - Active users: 1,245

✅ PRODUCTION DEPLOYMENT SUCCESSFUL!

🎉 Feature "user-authentication" is now live!

📊 Deployment Summary:
  - Version: v1.2.0
  - Deployed: 2024-01-15 14:30 UTC
  - Tests passed: 100%
  - Zero downtime deployment
  - Rollback available

📁 Documentation:
  - Test Report: .qa/reports/user-auth-test-report.md
  - Deployment Log: .infrastructure/deployments/v1.2.0.log
  - Rollback: Run /rollback v1.2.0 if needed

🔔 Notifications sent:
  ✅ #engineering Slack channel
  ✅ Stakeholders emailed
  ✅ Status page updated
```

## Rollback Procedure

If issues are detected after production deployment:

```bash
/rollback v1.2.0

DevOps Engineer: Initiating rollback...

  🔄 Rolling back to v1.1.0
    ✅ Traffic switched to blue (previous version)
    ✅ Green environment stopped
    ✅ Database rolled back (if needed)

  ✅ Rollback complete
  ✅ System restored to previous state

  📊 Current Status:
    - Version: v1.1.0 (previous)
    - Health: All systems normal
    - Impact: ~2 minutes of issues before rollback

  📝 Incident Report:
    Location: .infrastructure/incidents/rollback-v1.2.0.md
    Required: Post-mortem analysis
```

## Options

```bash
# Skip QA tests (use with caution!)
/test-and-deploy feature-name staging --skip-tests

# Deploy specific version
/test-and-deploy feature-name production --version=v1.2.0

# Canary deployment (gradual rollout)
/test-and-deploy feature-name production --canary

# Emergency hotfix deployment
/test-and-deploy hotfix production --emergency
```

## Related Commands

- `/run-tests` - Run only QA tests (no deployment)
- `/deploy-staging` - Deploy only to staging
- `/deploy-production` - Deploy only to production (requires approval)
- `/rollback` - Rollback production deployment
- `/check-health` - Check production health metrics
