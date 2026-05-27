# Security Logging Skill - Meta Instructions

When modifying this skill, follow these principles:

## Format & Style

**EOI-N format only, never #N:**
- Always use `EOI-N` (e.g., `EOI-1`, `EOI-8`) instead of `#N` format
- Prevents GitHub issue auto-linking in reports and commits
- Verify with: `grep " #[0-9]" SKILL.md README.md` should return nothing

## Content Organization

**Single source of truth:**
- Consolidate duplicated concepts into one authoritative section
- Use cross-references instead of copying content
- Examples: "See Security-safe error logging in Step 2" vs repeating examples
- Keep guidance DRY while preserving clarity

**Current single sources:**
- Security-safe error logging: Step 2 Implementation (lines 387-405)
- Multi-category coverage: EOI Categories section (lines 774-788)
- Authentication detection: Step 8 (lines 1169-1256)
- Required fields: General Logging Standards (lines 923-950)

## Scope Discipline

**What this skill DOES:**
- Implement SEC-MON-REQ-1 Events of Interest logging (9 applicable categories)
- Detect authentication code (EOI-6/EOI-7 applicability)
- Add required 5 fields: action, resource_type, resource_id, outcome, principal
- Verify compliance with independent agent

**What this skill does NOT do:**
- General security improvements unrelated to SEC-MON-REQ-1
- Refactor existing debug/operational logs
- Add observability metrics (duration_ms, count, etc.)
- Recommend changes to logging frameworks or infrastructure

## Field Strictness

**Only add these fields to NEW security logs:**
1. The 5 required SEC-MON-REQ-1 fields (action, resource_type, resource_id, outcome, principal)
2. Fields the service ALREADY logs consistently everywhere (trace_id, version, environment)
3. Nothing else

**Do NOT add:**
- Operational fields: count, duration, retention_days, deleted_count
- Contextual extras unless service already uses them universally
- "Nice to have" fields that seem useful but aren't required

## Conservative Defaults

**Authentication detection (EOI-6/EOI-7):**
- Default: Include unless code proves no authentication exists
- Search for: authn/ dirs, Authenticate functions, api.Deny returns
- If uncertain → mark "Applicable - Needs Review" (not excluded)

**EOI category exclusion:**
- Require grep evidence before excluding any category
- Document commands used and findings in report
- False positive (unnecessary logging) > false negative (missing audit trail)

## Quality Checks (Three Focused Updates)

When implementing logging, the skill performs these checks:

1. **Security-safe error logging:** Avoid `err.Error()` in auth/authz logs (use static reason strings)
2. **Extract helpers for duplication:** Detect patterns repeated 3+ times, suggest helpers
3. **Clean up obsolete logs:** Check ±10 lines for redundant logs before adding new ones

These prevent the skill from introducing security issues or code quality problems while fixing compliance gaps.

## Testing & Validation

**Before committing changes to the skill:**

1. **Format check:** `grep " #[0-9]" security-logging/SKILL.md security-logging/README.md` returns empty
2. **Test on real repository:** Run modified skill on inventory-api repository
3. **Verify report structure:** Generated report has all required sections
4. **Check cross-references:** References to other sections are accurate (line numbers may shift)

**Known test repositories:**
- `/home/josejulio/Documents/redhat/inventory-api` - Go service with complex auth (good for EOI-6/EOI-7 detection)

## Design Rationale & History

**Key decisions documented in:**
- `/home/josejulio/Documents/redhat/inventory-api/SKILL_ANALYSIS.md` - Why auth detection was added
- `/home/josejulio/Documents/redhat/inventory-api/SKILL_IMPROVEMENT_REPORT.md` - Gap analysis (95% compliance, quality issues found)

**Optimization history:**
- Top 5 optimizations applied (May 2026): Reduced 1535 → 1480 lines by consolidating duplicates
- Independent review agent identified areas for improvement without losing context

## When to Update This File

Update CLAUDE.md when:
- Adding new design principles or constraints
- Changing scope boundaries
- Discovering new edge cases or anti-patterns
- Making architectural changes to the skill workflow

This file ensures consistency across modifications and preserves design intent over time.
