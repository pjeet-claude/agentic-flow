---
description: Perform comprehensive security review before allowing code commits
---

# Security Review

Invoke the App Security Engineer to perform a comprehensive security review of code changes.

## Usage

```bash
/security-review [feature-name]
```

Example:
```bash
/security-review user-authentication
```

## What This Command Does

1. **Invokes App Security Engineer agent**
2. **Scans for security vulnerabilities**
3. **Reviews code for OWASP Top 10**
4. **Scans for exposed secrets**
5. **Checks dependencies for vulnerabilities**
6. **Creates security report**
7. **Approves or blocks commit** based on findings

## Security Checks Performed

### 1. Static Code Analysis
- ESLint security plugins
- Semgrep rules
- SonarQube scan

### 2. Secret Scanning
- TruffleHog scan
- GitGuardian check
- Hardcoded credentials detection

### 3. Dependency Scanning
- npm audit
- Snyk vulnerability scan
- Outdated package check

### 4. OWASP Top 10 Review
- ✅ A01: Broken Access Control
- ✅ A02: Cryptographic Failures
- ✅ A03: Injection
- ✅ A04: Insecure Design
- ✅ A05: Security Misconfiguration
- ✅ A06: Vulnerable Components
- ✅ A07: Authentication Failures
- ✅ A08: Data Integrity Failures
- ✅ A09: Logging Failures
- ✅ A10: SSRF

### 5. Code Review
- Authentication/Authorization logic
- Input validation
- Output encoding
- SQL injection prevention
- XSS prevention
- CSRF protection

## Example Interaction

```
User: /security-review user-authentication

App Security Engineer: Starting comprehensive security review...

🔍 Phase 1: Static Code Analysis
  ✅ ESLint security scan: 0 issues
  ⚠️ Semgrep scan: 2 medium severity issues
  ✅ SonarQube scan: Passed

🔐 Phase 2: Secret Scanning
  ❌ TruffleHog: Found 1 AWS key in config/aws.ts
  ✅ GitGuardian: Clean
  ✅ Hardcoded credentials: None

📦 Phase 3: Dependency Scan
  ❌ npm audit: 3 high vulnerabilities
    - lodash@4.17.15 (Prototype Pollution)
    - axios@0.21.1 (Server-Side Request Forgery)
    - node-forge@0.10.0 (Prototype Pollution)
  ⚠️ Snyk: 5 medium vulnerabilities

🛡️ Phase 4: OWASP Review
  ❌ A01 Broken Access Control:
    - Missing authorization in DELETE /api/projects/:id
  ✅ A02 Cryptographic Failures: Passed
  ✅ A03 Injection: Passed (using Prisma ORM)
  ...

📝 Phase 5: Manual Code Review
  ❌ Authentication: Missing rate limiting on /api/auth/login
  ⚠️ Authorization: Inconsistent permission checks
  ✅ Input Validation: Using Zod schemas
  ✅ XSS Prevention: React auto-escaping

📊 Security Report Generated
  Location: .security/reports/user-auth-security-review-2024-01-15.md

  Findings Summary:
  - 🔴 Critical: 1 (Exposed AWS key)
  - 🟠 High: 4 (Missing authorization, vulnerable dependencies)
  - 🟡 Medium: 7 (Rate limiting, inconsistent checks)
  - 🔵 Low: 3 (Security headers)

❌ SECURITY REVIEW FAILED

🚨 Blocking commit due to critical and high severity issues.

Required Actions:
1. Remove AWS key from config/aws.ts (Use environment variables)
2. Add authorization check to DELETE /api/projects/:id
3. Update vulnerable dependencies:
   - npm update lodash axios node-forge
4. Add rate limiting to authentication endpoints

Once fixed, run /security-review again for re-approval.
```

## Security Report

The App Security Engineer creates a detailed report:

```markdown
# Security Review Report: user-authentication

**Date**: 2024-01-15
**Reviewer**: App Security Engineer
**Status**: ❌ FAILED - Blocking commit

## Critical Issues (Must Fix)

### 1. Exposed AWS Credentials
**Location**: `config/aws.ts:12`
**Severity**: 🔴 Critical
**Description**: AWS access key hardcoded in source code

**Fix**:
```typescript
// ❌ Bad
const AWS_KEY = 'AKIAIOSFODNN7EXAMPLE';

// ✅ Good
const AWS_KEY = process.env.AWS_ACCESS_KEY_ID;
```

## High Severity Issues

### 2. Missing Authorization Check
**Location**: `app/api/projects/[id]/route.ts:25`
**Severity**: 🟠 High
**Description**: Any authenticated user can delete any project

**Fix**:
```typescript
// ✅ Add authorization
const canDelete = await projectService.userCanDelete({
  projectId: params.id,
  userId: user.id,
});
if (!canDelete) {
  throw new ForbiddenError();
}
```

[... more issues ...]

## Recommendations
1. Fix all critical and high issues immediately
2. Update vulnerable dependencies
3. Implement rate limiting on auth endpoints
4. Add security headers (CSP, HSTS)
```

## Approval Flow

```
If Critical or High issues found:
  ❌ Block commit
  → Create tickets for fixes
  → Developer fixes issues
  → Run /security-review again

If only Medium/Low issues:
  ⚠️ Approve with notes
  → Create tickets for future fixes
  → Allow commit to proceed

If no issues:
  ✅ Approved
  → Allow commit to proceed
  → Ready for QA testing
```

## Re-run After Fixes

```bash
# After fixing issues
/security-review user-authentication

App Security Engineer: Re-running security review...

🔍 Phase 1: Static Code Analysis
  ✅ All scans passed

🔐 Phase 2: Secret Scanning
  ✅ No secrets found

📦 Phase 3: Dependency Scan
  ✅ All dependencies updated

🛡️ Phase 4: OWASP Review
  ✅ All checks passed

📝 Phase 5: Manual Review
  ✅ All issues resolved

✅ SECURITY REVIEW PASSED

Approved for commit and deployment.
```

## Integration with Git Workflow

```bash
# Git pre-commit hook
#!/bin/bash

# Run security review before allowing commit
/security-review $(git branch --show-current)

if [ $? -eq 0 ]; then
  echo "✅ Security review passed. Proceeding with commit."
  exit 0
else
  echo "❌ Security review failed. Fix issues before committing."
  exit 1
fi
```

## Related Commands

- `/scan-secrets` - Run only secret scanning
- `/audit-dependencies` - Run only dependency audit
- `/approve-commit` - Manually approve after review
- `/security-report` - Generate detailed security report
