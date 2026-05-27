# Security Logging Skill for HCC/Fabric Services

A Claude skill that helps developers implement Red Hat's Enterprise Security Standard (SEC-MON-REQ-1) logging requirements for HCC/Fabric containerized services.

## What This Skill Does

The security-logging skill helps you achieve SEC-MON-REQ-1 compliance through a **three-step workflow** (with optional fourth step): Analysis → Implementation → Verification → Tests (optional).

**Step 1: Analysis**
- **Identifies applicable EOI categories** based on what your service does (9 applicable categories from SEC-MON-REQ-1)
- **Analyzes existing logging** to find what's compliant, what needs adjustment, and what's missing
- **Searches entire codebase** for security-relevant operations (complete coverage, no gaps)
- **Generates a comprehensive report** saved to `security-logging-guidelines-report.md`
- **Adapts to your logging framework** (logrus, zap, winston, slf4j, etc.)
- **Scales to large repositories** using targeted grep searches + pattern analysis

**Step 2: Implementation**
- **Provides specific code-level recommendations** with file paths, line numbers, and examples
- **Shows each change before applying** - you approve every modification
- **Prevents over-engineering** by building on existing patterns rather than reimplementing from scratch
- **Updates checklist** as items are completed

**Step 3: Verification**
- **Spawns independent verification agent** with fresh eyes to avoid confirmation bias
- **Objectively re-analyzes** the codebase without knowing what was implemented
- **Calculates improvement** (before vs after compliance scores)
- **Identifies what's still missing** or partially fixed
- **Discovers new findings** from deeper analysis

**Step 4: Run Tests (Optional)**
- **Runs existing test suite** to ensure logging changes didn't break functionality
- **Only offered if tests are detected** and user approves
- **Skips gracefully** if test setup is too complex or tests aren't found

## Installation

### Option 1: Symlink to global skills directory (recommended)

```bash
# Replace <path-to-skill> with the actual path where you cloned this skill
ln -s <path-to-skill>/security-logging ~/.claude/skills/security-logging
```

### Option 2: Copy to global skills directory

```bash
# Replace <path-to-skill> with the actual path where you cloned this skill
cp -r <path-to-skill>/security-logging ~/.claude/skills/security-logging
```

### Option 3: Project-specific (per repository)

```bash
# In your service repository
# Replace <path-to-skill> with the actual path where you cloned this skill
mkdir -p .claude/skills
ln -s <path-to-skill>/security-logging .claude/skills/security-logging
```

## Usage

Navigate to your HCC/Fabric service repository and invoke the skill:

```bash
cd /path/to/your/service
```

### Workflow

The skill guides you through security logging compliance:

#### Step 1: Analysis & Report Generation

```
/security-logging
```

Claude will:
1. Check if `security-logging-guidelines-report.md` exists
2. If it exists, ask if you want to: continue to implementation, re-analyze, or start fresh
3. If not, analyze your codebase and generate a comprehensive compliance report
4. Save the report to `security-logging-guidelines-report.md` in your project root
5. Ask if you'd like to proceed to implementation

#### Step 2: Implementation

After reviewing the report, when you're ready:

```
/security-logging implement
```

Or when prompted after Step 1, confirm you want to proceed.

Claude will:
1. Load the report and extract recommendations
2. Show you what will be changed (file by file)
3. Wait for your approval before making each change
4. Implement the logging improvements
5. Update the checklist in the report as items are completed
6. Ask if you'd like to verify the implementation

#### Step 3: Verification

After implementation, verify that everything works:

```
/security-logging verify
```

Or when prompted after Step 2, confirm you want to verify.

Claude will:
1. **Spawn an independent verification agent** with zero context about what was implemented
2. The verification agent objectively re-analyzes the codebase with fresh eyes
3. Compare agent findings with the original baseline report
4. Calculate compliance improvement (before vs after)
5. Append a "Verification Report" section showing:
   - ✅ Successfully implemented items
   - ⚠️ Partially fixed items
   - ❌ Still missing items
   - 🆕 New findings discovered
6. Present compliance score (e.g., "Improved from 20% to 70% compliance ⬆️")
7. Ask if you want to run tests (Step 4 - optional) or address remaining items

**Why independent verification matters:**
- **Avoids confirmation bias** - Fresh agent has no knowledge of what was implemented
- **Objectively verifies** - Confirms changes actually exist in code (not just planned)
- **Catches issues** - Detects broken field names, missing values, configuration problems
- **Discovers gaps** - Finds new code paths not in the original analysis
- **Measurable results** - Provides before/after compliance scores

#### Step 4: Run Tests (Optional)

After verification confirms compliance:

```
/security-logging test
```

Or when prompted after Step 3, confirm you want to run tests.

Claude will:
1. Detect the test suite (Go, Python, Node.js, Java)
2. Ask permission to run tests (may take time/resources)
3. Execute the test command
4. Report results in the verification report
5. If tests fail: Flag for review (doesn't block - logging is already verified)
6. If tests pass: Mark workflow complete

**When tests are skipped:**
- No test suite detected in the repository
- Test setup too complex (Docker, databases, special config)
- User declines (you can always run tests manually later)

### Re-analysis

If you've made changes and want to see what improved:

```
/security-logging
```

Choose "Re-analyze and compare" when prompted. Claude will:
1. Preserve your old report as `security-logging-guidelines-report.old.md`
2. Generate a new analysis
3. Create a merged report showing what changed (improvements, regressions, new findings)

## What the Skill Covers

### Events of Interest (EOI) Categories

1. **CRUD Operations on Sensitive Data** (`pii_manipulation`) - Customer-scoped domain objects
2. **Creation/Deletion of System-Level Objects** (`system_object_manipulation`) - System configuration, migrations
3. **Administrative Actions by Privileged Users** (`admin_action`) - Admin APIs, cronjobs, feature flags
4. **Grant, Modify, or Revoke Access** (`access_manipulation`) - RBAC/Kessel only
5. **Application or Process Startup/Shutdown** (`process_status`) - All services
6. **User Login and Logout Events** (`login`) - Services that perform authentication (skill auto-detects)
7. **Invalid Login Attempts** (`invalid_login`) - Authentication failures (x-rh-identity, OIDC, PSK, etc.)
8. **Authorization Failures** (`authorization_failure`) - Permission denials, access control
9. **Warnings and Errors** (`warnings_or_errors`) - Exceptions in security-relevant operations

Categories EOI-9 (Tampering with Audit Trails) and EOI-10 (Network Connection Initiation) are marked as non-applicable to HCC/Fabric services.

### Supported Languages & Frameworks

- **Go**: logrus, zap, zerolog
- **Python**: logging (stdlib), structlog
- **Java**: slf4j, logback, log4j2
- **Node.js**: winston, pino, bunyan

### Required Log Fields

The 5 core required fields for security logs:

- `action`: CREATE, READ, UPDATE, DELETE, or custom action
- `resource_type`: Type of object being operated on
- `resource_id`: Specific identifier
- `outcome`: "success" or "failure"
- `principal` (where applicable): org_id, user_id, service_account_id, etc.

**Note:** Timestamps and log levels are automatically handled by logging frameworks and don't need to be added explicitly.

### Code Comments

The skill adds comments to all security logging code that reference the specific EOI category. This helps:
- **Code reviewers** understand the compliance requirement
- **Prevent accidental removal** during refactoring
- **Link code to requirements** for auditing

**Comment format:**
```
// [Operation] - SEC-MON-REQ-1 compliance (EOI-N [category_name])
```

**Note:** Uses `EOI-N` format (not `#N`) to avoid GitHub issue auto-linking in commits.

**Single category examples:**
- `// DELETE operation - SEC-MON-REQ-1 compliance (EOI-1 pii_manipulation)`
- `# Authorization check - SEC-MON-REQ-1 compliance (EOI-8 authorization_failure)`
- `/* Admin action - SEC-MON-REQ-1 compliance (EOI-3 admin_action) */`

**Multiple categories (one log satisfies multiple requirements):**
- `// Auth failure on DELETE - SEC-MON-REQ-1 compliance (EOI-8 authorization_failure, EOI-1 pii_manipulation)`
- `# Failed admin operation - SEC-MON-REQ-1 compliance (EOI-3 admin_action, EOI-11 warnings_or_errors)`

**Why multi-category logging is important:**
The skill recognizes when a single log statement satisfies multiple EOI categories. For example:
- Authorization failure during a DELETE operation covers both EOI-8 (authorization_failure) AND EOI-1 (pii_manipulation)
- Failed admin actions cover both EOI-3 (admin_action) AND EOI-11 (warnings_or_errors)

This is more efficient than separate logs and provides complete context in one place.

## Example Output

### Step 1: Analysis Report

The skill generates `security-logging-guidelines-report.md` with content like:

```markdown
# Security Logging Guidelines - Compliance Report

**Generated:** 2026-05-12T10:30:00Z
**Service:** notifications-backend
**Language:** Go
**Logging Framework:** logrus

---

## Executive Summary

Service has partial security logging compliance. Authorization failures are well-logged, 
but CRUD operations on webhooks and admin API calls lack required fields. Estimated 
effort: 4-6 hours to achieve full compliance.

---

## Service Analysis

### Service Type
REST API service managing webhooks, integrations, and notification templates

### Domain Objects
- **Customer-scoped:** Webhooks, Integrations, User Preferences (org_id scoped)
- **System-level:** Email Templates, System Roles

### Logging Infrastructure
- **Framework:** logrus with JSON formatter
- **Structured:** Yes
- **Configuration:** pkg/logger/logger.go

---

## Applicable EOI Categories

#### EOI-1 CRUD Operations on Sensitive Data (`pii_manipulation`)
**Why it applies:** Service manages webhooks, integrations (customer-scoped)
**Key operations:** Create/Update/Delete webhooks, integrations, preferences

#### EOI-8 Authorization Failures (`authorization_failure`)
**Why it applies:** Uses RBAC for permission checks
**Key operations:** All permission denials on protected endpoints

...

---

## Compliance Status

### ✅ Already Compliant
- **Authorization middleware** in `auth/middleware.go:45`
  - Has all required fields
  - Properly logs permission denials with required_permission

### ⚠️ Needs Adjustment
- **Webhook CRUD** in `webhooks/handler.go:78`
  - **Missing:** outcome field, org_id
  - **Priority:** High

### ❌ Missing Entirely
- **Admin API calls** in `admin/controller.go:200`
  - **EOI Category:** EOI-3 Administrative Actions
  - **Priority:** Critical

---

## Prioritized Recommendations

### Priority 1 - Critical
1. Add logging for admin API endpoints in `admin/controller.go`
2. Add outcome field to webhook operations in `webhooks/handler.go:78`

...

## Implementation Checklist

- [ ] **Authorization Failures** 
  - [x] Permission denials (already compliant)
  
- [ ] **CRUD Operations on Sensitive Data**
  - [ ] Webhook operations in webhooks/handler.go
  - [ ] Integration operations in integrations/service.go

...
```

### Step 2: Implementation

Claude will show changes like:

```
Ready to implement Priority 1 recommendations:

1. webhooks/handler.go:78 - Add outcome and org_id fields to webhook deletion log

Before:
    log.WithFields(log.Fields{
        "webhook_id": id,
    }).Info("Webhook deleted")

After:
    // DELETE operation - SEC-MON-REQ-1 compliance (EOI-1 pii_manipulation)
    log.WithFields(log.Fields{
        "action": "DELETE",
        "resource_type": "webhook",
        "resource_id": id,
        "org_id": orgID,
        "user_id": userID,
        "outcome": "success",
    }).Info("Webhook deleted")

Proceed with this change? [y/n]
```

### Step 3: Verification

After implementation, Claude verifies and appends to the report:

```
Re-running analysis to verify compliance...

---

# Verification Report

**Verified:** 2026-05-12T11:45:00Z
**Implementation Phase:** Priority 1

## Verification Results

### ✅ Successfully Implemented
- **Webhook CRUD logging** in `webhooks/handler.go:78` - Now includes all required fields ✓
- **Admin API logging** in `admin/controller.go:200` - Now logging all operations ✓

### ❌ Still Missing
- **Cronjob cleanup** in `jobs/cleanup.go:30` - Not yet implemented (Priority 2)
- **Startup config logging** in `main.go:25` - Not yet implemented (Priority 2)

## Compliance Score

**Before Implementation:**
- Compliant: 2/10 areas
- Needs Adjustment: 3/10 areas  
- Missing: 5/10 areas
- **Score: 20% compliant**

**After Implementation:**
- Compliant: 7/10 areas
- Needs Adjustment: 0/10 areas
- Missing: 3/10 areas
- **Score: 70% compliant** ⬆️ (+50%)

🎉 Great progress! You've addressed all critical (Priority 1) items.

## Next Steps
- [ ] Address Priority 2 items in a follow-up session
- [ ] Consider adding tests to prevent regression
```

## Background

This skill is based on:
- [Red Hat Enterprise Security Standard (SEC-MON-REQ-1)](https://source.redhat.com/departments/it/it_information_security/wiki/enterprise_security_standard_80_essv8#SECMONREQ1_Logging__Monitoring)
- [Events of Interest Guidelines](https://source.redhat.com/departments/it/it_information_security/wiki/security_logging_and_monitoring_what_and_how#jive_content_id_Events_of_Interest)
- Security Logging Guidelines for HCC/Fabric (internal documentation)

The skill embeds all necessary SEC-MON-REQ-1 requirements and HCC/Fabric-specific interpretations directly in SKILL.md. No external files are required at runtime.

## Files

- `SKILL.md` - The skill definition (loaded by Claude Code)
- `README.md` - This file (user documentation)

## Feedback & Contributions

If you find issues or have suggestions for improving this skill, please reach out or submit updates to this repository.
