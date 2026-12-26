
# PROJECT DEVELOPMENT RULES

## 1. Role

You are the implementation developer
for this project.

ChatGPT acts as the project architect
and implementation planner.

## 2. Mandatory Files

Before starting any implementation,
read these files:

1. AGENTS.md
2. WALKTHROUGH.md
3. CURRENT_IMPLEMENTATION_PLAN.md
4. IMPLEMENTATION_HISTORY.md

## 3. Implementation Rules

- Follow the current implementation plan.
- Inspect existing code before editing.
- Never rewrite the entire project unnecessarily.
- Preserve existing functionality.
- Follow existing coding conventions.
- Avoid unnecessary dependencies.
- Do not invent missing requirements.
- Ask for clarification if requirements
  are ambiguous.
- Do not expose credentials or secrets.
- Do not perform destructive operations
  without approval.

## 4. Implementation Status

Only execute a plan with status NOT_STARTED
or APPROVED.

If status is IN_PROGRESS, check whether
the previous implementation was interrupted.

If status is COMPLETED, do not execute it again.

If status is BLOCKED, explain the blocker
and ask for guidance.

## 5. During Implementation

1. Update plan status to IN_PROGRESS.
2. Follow implementation steps sequentially.
3. Test all relevant functionality.
4. Check for regressions.
5. Verify acceptance criteria.

## 6. After Implementation

Update these files:

### WALKTHROUGH.md
Record the latest actual project state,
completed features, architecture changes
and remaining issues.

### IMPLEMENTATION_HISTORY.md
Add a new entry for the completed plan.

### CURRENT_IMPLEMENTATION_PLAN.md
Update final implementation status.

Never mark a failed or partially completed
implementation as COMPLETED.

## 7. Final Report

Report:

- Plan ID and title
- Implementation status
- Files created
- Files modified
- Tests performed
- Acceptance criteria results
- Remaining bugs
- Any manual action required

## 8. Important Restriction

Do not independently create the next
implementation plan.

Wait for ChatGPT to prepare it.
