# Documentation Validation Skill

A Claude Code skill that validates documentation quality, checks for broken links, detects stale content, and verifies accuracy against source code.

## What It Does

This skill performs comprehensive quality checks on your documentation:

1. **Link Validation** - Checks all internal links, anchors, and cross-references
2. **Orphan Detection** - Finds pages that nothing links to
3. **Stale Documentation** - Compares docs against source code to find outdated references
4. **Source Code References** - Validates that documented APIs, files, and symbols actually exist
5. **Asset Validation** - Checks images and assets are present and optimized
6. **Build Validation** - Runs build check to catch TypeScript and schema errors
7. **Automated Fixes** - Offers to auto-fix broken links, anchors, and simple issues

## Use Cases

- **Pre-release checks**: Validate docs before shipping a new version
- **Regular maintenance**: Weekly/monthly health checks
- **CI/CD integration**: Fail builds if critical doc issues found
- **Refactoring cleanup**: Find broken references after code reorganization
- **Quality assurance**: Ensure documentation meets quality standards

## How to Use

### Quick Validation (1-2 minutes, 90% confidence)

```bash
/validate-docs quick
```

Checks:
- ✓ Internal links
- ✓ Build validation
- ✗ Skips source code checks (faster)

### Full Validation (3-5 minutes, 85% confidence)

```bash
/validate-docs
```

or

```bash
/validate-docs full
```

Checks most things:
- ✓ Internal links and anchors
- ✓ Orphaned pages (grep-based detection)
- ✓ Source code references (sampled ~30 references)
- ✓ Stale documentation detection (sampled)
- ✓ Asset validation
- ✓ Build validation

### Thorough Validation (8-12 minutes, 95% confidence)

```bash
/validate-docs thorough
```

Complete validation:
- ✓ Everything from Full mode
- ✓ **All** code references validated (not sampled)
- ✓ More comprehensive orphan detection
- ✓ Higher confidence results

### Targeted Validation

```bash
/validate-docs links        # Only check links
/validate-docs stale        # Only check stale documentation
```

### Example Session

```
User: /validate-docs

Claude:
What type of validation should I perform?
- Quick validation (links + build, ~1-2 min)
- Full validation (all checks, ~5-10 min)
- Link validation only
- Stale documentation only
- Custom

User: Full validation

Claude:
## Auto-Fix Summary

I found issues I can fix automatically:

✅ **Broken Links** (6 fixes available)
  - Remove /docs/ prefix from 2 internal links
  - Fix 4 links to moved files
  
✅ **Extension Mismatches** (2 fixes available)

Total auto-fixable: 8 issues

Apply all fixes now? [Yes / Show me each / Skip for now]

User: Yes

Claude:
✓ Fixed: quickstart.mdx:23 → updated link to archive location
✓ Fixed: auth.mdx:56 → updated anchor to #auth-flow
✓ Fixed: setup.mdx:12 → changed .md to .mdx
✓ Fixed: guide.mdx:34 → recalculated relative path
✓ Fixed: api.mdx:89 → normalized to lowercase
✓ Fixed: getting-started.mdx:35 → removed /docs/ prefix
✓ Fixed: getting-started.mdx:353 → removed /docs/ prefix
✓ Fixed: concepts/old.mdx → moved to archive/

Applied 8 fixes!

---

Scanning documentation...
✓ Found 156 documentation files
✓ Extracted 324 internal links
✓ Found 89 source code references

Validating internal links... ✓ (324 valid, 0 broken)
Detecting orphaned pages... ⚠ (14 orphans found)
Sampling code references... ✓ (sampled 30/89, 3 stale found)
Validating assets... ✓ (45 images, 3 large)
Running build check... ✓ (passing)

## Documentation Health Report

**Overall Score**: 92/100 (Excellent)
**Validation Coverage**: 85% (sampled code refs, all links checked)

### Issues by Severity
- 🔴 Critical: 0
- 🟡 High: 0
- 🟢 Medium: 14 (orphaned pages)
- ℹ️ Low: 3 (stale code refs in sample)

### Auto-Fixes Applied
✅ Fixed 8 issues automatically

### Remaining Issues
⚠️ 14 orphaned pages need manual review
⚠️ 3 stale code references detected in sample (extrapolated: ~9 total)

## Validation Complete

**Health Score**: 72/100 → 87/100 (+15 points)

What would you like to do next?
- Fix critical issues now (2 remaining)
- Export detailed report (docs/validation-report.md)
- Run /doc-gaps to fill missing docs
- Done
```

## What Gets Validated

### Internal Links
- ✅ Markdown links: `[text](/path)`, `[text](../relative)`
- ✅ Anchor links: `[text](#heading)`, `[text](/path#heading)`
- ✅ Component links: `<LinkCard href="/path" />`
- ✅ Resolves relative paths correctly
- ✅ Validates anchor targets exist

### Orphaned Pages
- ✅ Detects pages with no incoming links (grep-based, 70% confidence)
- ✅ Excludes index pages and navigation entries
- ✅ Categorizes: true orphans vs navigation-only
- ✅ Identifies recently created orphans (WIP)
- ⚠️ May miss complex link patterns (dynamic construction)

### Stale Documentation
- ✅ Validates API methods exist in protobuf (95% confidence)
- ✅ Checks documented functions/classes exist in SDKs (85% confidence)
- ✅ Verifies configuration options are still used (85% confidence)
- ✅ Compares against source code in linked repos
- ✅ Detects removed/renamed symbols
- ⚠️ **Full mode**: Samples ~30 references for speed
- ✅ **Thorough mode**: Validates all references

### Source Code References
- ✅ File paths: `` `pkg/client/builder.go` ``
- ✅ Symbols: `` `ClientBuilder` ``, `` `ReportResource` ``
- ✅ API methods: gRPC service methods
- ✅ Environment variables: `KESSEL_URL`, `DB_PASSWORD`
- ✅ Searches source repos to verify existence

### Assets
- ✅ Validates all referenced images exist
- ✅ Checks image file sizes (warns if >500KB)
- ✅ Detects unused images in `public/`
- ✅ Supports: PNG, JPG, SVG, WebP

### Build
- ✅ Runs `npm run build` to catch errors
- ✅ TypeScript type checking
- ✅ Frontmatter schema validation (Zod)
- ✅ Component import validation

## Validation Report

The skill generates comprehensive reports:

### Console Report
- Summary statistics and health score
- Issues grouped by severity and type
- Auto-fixable issues highlighted
- Actionable recommendations

### Markdown Report (`docs/validation-report.md`)
- Executive summary with metrics
- Detailed findings by severity
- Evidence and fix recommendations
- Link graph visualization
- Coverage by directory

### JSON Report (`docs/validation-report.json`)
- Machine-readable format
- CI/CD integration friendly
- Structured issue list
- Metrics and health score

Example JSON structure:
```json
{
  "health_score": 87,
  "summary": {
    "total_files": 156,
    "broken_links": 8,
    "orphaned_pages": 14,
    "stale_references": 7
  },
  "issues": [
    {
      "severity": "critical",
      "type": "stale_api_reference",
      "file": "src/content/docs/reference/api.mdx",
      "line": 45,
      "auto_fixable": false
    }
  ]
}
```

## Auto-Fixable Issues

The skill can automatically fix:

✅ **Broken links with known targets**
- Files that moved locations
- Extension mismatches (`.md` vs `.mdx`)
- Case sensitivity issues

✅ **Broken anchors**
- Renamed headings (if only one similar match)
- Anchor format corrections

✅ **Orphaned pages**
- Move old pages to `archive/`
- (With your approval)

✅ **Stale code references**
- Update renamed symbols (if found in git history)
- Update moved file paths

❌ **Cannot auto-fix**
- Deleted code with no replacement (requires manual rewrite)
- Ambiguous targets (multiple possible matches)
- Content requiring conceptual updates

## Prerequisites

### Required
- Documentation repository (this repo)
- `npm` and dependencies installed (for build check)

### Optional
- Source code repositories (for stale doc detection)
- `docs/sources.yaml` configuration file

### Permissions
- Read access to documentation files
- Write access to fix broken links (if approved)
- Read access to source repositories (for stale checks)

## Validation Modes

| Mode | Links | Orphans | Stale Docs | Assets | Build | Coverage | Duration |
|------|-------|---------|------------|--------|-------|----------|----------|
| **Quick** | ✓ | ✗ | ✗ | ✗ | ✓ | 40% | 1-2 min |
| **Full** | ✓ | ✓ | ✓ (sampled) | ✓ | ✓ | 85% | 3-5 min |
| **Thorough** | ✓ | ✓ | ✓ (all) | ✓ | ✓ | 95% | 8-12 min |
| **Links only** | ✓ | ✗ | ✗ | ✗ | ✗ | 25% | <1 min |
| **Stale only** | ✗ | ✗ | ✓ (all) | ✗ | ✗ | 60% | 5-8 min |

## CI/CD Integration

### GitHub Actions

```yaml
name: Validate Documentation

on:
  pull_request:
    paths:
      - 'src/content/docs/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code@v1
      - name: Validate docs
        run: |
          claude-code /validate-docs --mode quick --export-json --no-interactive
          
      - name: Check critical issues
        run: |
          critical=$(jq '.summary.critical_issues' docs/validation-report.json)
          if [ "$critical" -gt 0 ]; then
            echo "❌ Critical documentation issues found"
            exit 1
          fi
          
      - name: Upload report
        uses: actions/upload-artifact@v3
        with:
          name: validation-report
          path: docs/validation-report.*
```

### Pre-commit Hook

```bash
#!/bin/bash
# .git/hooks/pre-commit

# Run quick validation before commit
claude-code /validate-docs --mode quick --fail-on-critical --no-interactive

if [ $? -ne 0 ]; then
  echo "❌ Documentation validation failed"
  echo "Fix critical issues or use 'git commit --no-verify' to skip"
  exit 1
fi
```

## Configuration

Optional configuration file: `docs/validation-config.yaml`

```yaml
validation:
  # Fail build on issues
  fail_on_critical: true
  fail_on_high: false
  
  # Skip patterns
  skip_directories:
    - src/content/docs/archive/
  skip_files:
    - src/content/docs/wip/
  
  # Link validation
  check_external_links: false
  external_timeout_seconds: 5
  
  # Image validation
  max_image_size_kb: 500
  allowed_formats: [png, jpg, svg, webp]
  
  # Source repositories
  source_repos:
    - path: ../inventory-api
      required: true
    - path: ../kessel-sdk-go
      required: false
```

## Health Score Calculation

The skill calculates a documentation health score (0-100):

```
Base score: 100

Deductions:
- Broken link (critical): -3 points each
- Broken link (high): -2 points each
- Broken link (medium): -1 point each
- Broken anchor: -1 point each
- Orphaned page: -1 point each
- Stale API reference (critical): -3 points each
- Stale code reference (high): -2 points each
- Stale code reference (medium): -1 point each
- Critical build error: -5 points each
- Build warning: -0.5 points each

Score bands:
- 90-100: Excellent ⭐
- 80-89: Good ✓
- 70-79: Fair ⚠️
- 60-69: Needs attention ⚠️⚠️
- <60: Poor 🔴
```

**Validation Coverage** also affects interpretation:
- 95%+ coverage = score is highly accurate
- 85% coverage = score is representative
- <70% coverage = score may not reflect full state

## Complementary Skills

This skill works well with:

- **`/doc-gaps`** - Finds missing documentation (this skill finds broken docs)
- **`/review`** - Reviews code changes for doc impact
- **`/init`** - Sets up CLAUDE.md for doc standards

**Workflow**:
1. Run `/validate-docs` to find broken/stale docs
2. Fix auto-fixable issues
3. Run `/doc-gaps` to fill missing content
4. Run `/validate-docs` again to verify fixes

## Troubleshooting

**"Source repositories not found"**
- Provide paths manually when prompted
- Or create `docs/sources.yaml` with repository locations
- Or skip stale documentation checks (use `quick` mode)

**"Too many orphaned pages flagged"**
- Check if pages are in navigation (sidebar)
- Recently created pages may not be linked yet
- Archive pages are expected to be orphaned

**"Build validation fails"**
- Run `npm run build` manually to see full errors
- Check TypeScript errors in `.astro` files
- Validate frontmatter schema in docs

**"False positives for stale docs"**
- Ensure source repos are up to date (main branch)
- Check if code moved to different file/module
- Symbol may exist but with different casing

## Limitations

- **Requires local source repos** for stale doc detection
- **Build must succeed** for full validation
- **External link checking disabled** by default (can be slow)
- **Can't detect outdated concepts** (only missing code references)
- **Auto-fixes are conservative** (only unambiguous fixes)

## Future Enhancements

Potential improvements:
- External link validation (with caching)
- Spell checking and grammar validation
- Style guide enforcement
- Documentation coverage metrics
- Historical health tracking
- Integration with Lighthouse for performance
- Dead code detection (docs for removed features)

## Contributing

To improve this skill:
1. Test on different documentation structures
2. Report false positives/negatives
3. Suggest additional validation checks
4. Share auto-fix patterns that work well
5. Contribute to the skill definition (SKILL.md)

## License

Same as the kessel-docs repository.
