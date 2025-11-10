# Linear Integration Skill

This skill provides integration with Linear for project management and ticket tracking across the development ecosystem.

## Purpose

Enable agents to create, update, and manage Linear tickets programmatically as part of the development workflow.

## Used By

- **Software Architect**: Creates and assigns tickets from implementation plans
- **DBA**: Updates database-related tickets
- **Frontend Developer**: Updates frontend tickets
- **Backend Developer**: Updates backend tickets
- **App Security Engineer**: Creates security tickets
- **Sr QA Engineer**: Creates bug tickets and test tasks
- **DevOps Engineer**: Updates infrastructure tickets

## Prerequisites

```bash
# Install Linear CLI
npm install -g @linear/cli

# Authenticate
linear auth login

# Or use API key
export LINEAR_API_KEY=your-api-key
```

## Common Functions

### Create Ticket
```bash
# Create a new ticket
linear issue create \
  --title "Implement user authentication" \
  --description "Add JWT-based authentication..." \
  --team "Engineering" \
  --assignee "backend-dev" \
  --label "backend,security" \
  --priority "high" \
  --estimate 5

# Returns: Issue ID (e.g., ENG-123)
```

### Update Ticket
```bash
# Update ticket status
linear issue update ENG-123 \
  --state "In Progress"

# Add comment
linear issue comment ENG-123 \
  --message "Started implementation. Created PR #456"

# Link to PR
linear issue update ENG-123 \
  --add-label "in-review"
```

### Query Tickets
```bash
# Get tickets by assignee
linear issue list \
  --assignee "frontend-dev" \
  --state "In Progress,To Do"

# Get tickets by label
linear issue list \
  --label "security" \
  --state "To Do"

# Get ticket details
linear issue view ENG-123
```

## Agent Usage Examples

### Software Architect: Create Implementation Tickets
```bash
#!/bin/bash
# Create tickets from implementation plan

# Database tickets
linear issue create \
  --title "ARCH-001: Create database schema" \
  --description "$(cat .architecture/db-schema.md)" \
  --team "Engineering" \
  --assignee "dba" \
  --label "database,p0" \
  --priority "urgent"

# Backend tickets
linear issue create \
  --title "ARCH-003: Implement authentication" \
  --description "Set up NextAuth.js..." \
  --team "Engineering" \
  --assignee "backend-dev" \
  --label "backend,auth" \
  --priority "high" \
  --estimate 8

# Frontend tickets
linear issue create \
  --title "ARCH-005: Build authentication UI" \
  --description "Create login/signup pages..." \
  --team "Engineering" \
  --assignee "frontend-dev" \
  --label "frontend,ui" \
  --priority "high" \
  --estimate 5
```

### Backend Developer: Update Progress
```bash
# Mark ticket in progress
linear issue update ENG-456 --state "In Progress"

# Add progress comment
linear issue comment ENG-456 \
  --message "Implemented authentication service. Running tests."

# Mark complete
linear issue update ENG-456 \
  --state "Done" \
  --add-label "ready-for-review"
```

### Sr QA Engineer: Create Bug Tickets
```bash
# Create bug ticket
linear issue create \
  --title "BUG: Login form validation not working" \
  --description "Steps to reproduce:
1. Go to /login
2. Click submit without entering data
3. Expected: Show validation errors
4. Actual: Form submits

Severity: High
Browser: Chrome 120
Environment: Staging" \
  --team "Engineering" \
  --assignee "frontend-dev" \
  --label "bug,frontend,p0" \
  --priority "urgent"
```

### App Security Engineer: Create Security Tickets
```bash
# Create security issue
linear issue create \
  --title "SEC: Missing authorization check in DELETE endpoint" \
  --description "$(cat .security/reports/finding-001.md)" \
  --team "Engineering" \
  --assignee "backend-dev" \
  --label "security,critical" \
  --priority "urgent" \
  --estimate 2
```

## Workflow Integration

### Automated Ticket Creation from PRD
```bash
#!/bin/bash
# Parse PRD and create tickets automatically

PRD_FILE=".product/prds/user-auth.md"

# Extract user stories and create tickets
grep -A 10 "User Story" $PRD_FILE | while read -r story; do
  linear issue create \
    --title "$story" \
    --description "From PRD: $PRD_FILE" \
    --team "Engineering" \
    --label "user-story"
done
```

### Link Tickets to GitHub PRs
```bash
# When creating PR, reference Linear ticket
git commit -m "feat: implement authentication [ENG-456]"

# Linear automatically links PR to ticket
# Add PR URL to ticket
linear issue comment ENG-456 \
  --message "PR: https://github.com/org/repo/pull/123"
```

## Best Practices

1. **Consistent Naming**: Use prefixes like ARCH-, BUG-, SEC- for different ticket types
2. **Labels**: Use consistent labels across agents (e.g., "p0", "p1", "frontend", "backend")
3. **Estimates**: Use story points (1, 2, 3, 5, 8, 13)
4. **Priorities**: urgent > high > medium > low
5. **States**: To Do → In Progress → In Review → Done

## Linear API (Programmatic)

```typescript
// lib/skills/linear-client.ts
import { LinearClient } from '@linear/sdk';

const linearClient = new LinearClient({
  apiKey: process.env.LINEAR_API_KEY!,
});

export async function createTicket(params: {
  title: string;
  description: string;
  teamId: string;
  assigneeId?: string;
  labels?: string[];
  priority?: number;
  estimate?: number;
}) {
  const issue = await linearClient.createIssue({
    title: params.title,
    description: params.description,
    teamId: params.teamId,
    assigneeId: params.assigneeId,
    labelIds: params.labels,
    priority: params.priority,
    estimate: params.estimate,
  });

  return issue;
}

export async function updateTicket(
  issueId: string,
  updates: {
    stateId?: string;
    assigneeId?: string;
    priority?: number;
  }
) {
  await linearClient.updateIssue(issueId, updates);
}

export async function addComment(issueId: string, message: string) {
  await linearClient.createComment({
    issueId,
    body: message,
  });
}
```

## Collaboration

This skill enables seamless coordination between agents:

1. **Software Architect** creates tickets → assigns to developers
2. **Developers** update tickets → notify QA when done
3. **QA Engineer** tests → creates bug tickets if issues found
4. **Security Engineer** reviews → creates security tickets
5. **DevOps** deploys → closes tickets after successful deployment
