---
name: validate-docs
description: Validate documentation quality, links, and accuracy against source code
---

Validate documentation for broken links, orphaned pages, stale content, source code accuracy, Diataxis compliance, and human readability. $ARGUMENTS

This skill performs comprehensive quality checks on documentation without generating new content. It identifies broken references, outdated information, structural issues, Diataxis violations, and LLM anti-patterns that hurt human readers. It then offers automated fixes where possible.

Whenever you need to ask the user a question, always use the AskUserQuestion tool — never ask as plain text.

## Step 1: Determine Validation Scope

Ask the user what type of validation to perform using AskUserQuestion:

**Validation modes:**
- **"Quick"** - Internal links, build check, Diataxis compliance (~2-3 min, 90% confidence)
- **"Full"** - Links, build, Diataxis, readability, sampled code references, orphan detection (~5-7 min, 85% confidence)
- **"Thorough"** - Everything including all code references validated (~10-15 min, 95% confidence)
- **"Links only"** - Just check internal links
- **"Stale only"** - Compare docs against source code
- **"Readability only"** - Diataxis compliance and human readability checks
- **"Custom"** - Let user select specific checks

Parse $ARGUMENTS for hints:
- If contains "links" → suggest links only
- If contains "stale" → suggest stale only
- If contains "readability" or "diataxis" or "human" → suggest readability only
- If contains "quick" or "fast" → suggest quick
- If contains "thorough" or "deep" → suggest thorough
- Otherwise → suggest full validation

**Show time and confidence estimates** for the suggested mode.

Wait for user selection before proceeding.

## Step 2: Scan Documentation Structure

Build a complete index of the documentation:

1. **Find all documentation files**:
   ```bash
   find src/content/docs -type f \( -name "*.md" -o -name "*.mdx" \)
   ```

2. **For each file, extract**:
   - File path (relative to project root)
   - Frontmatter (title, description, docType, sidebar.order)
   - All headings (for anchor validation)
   - All links (internal, external, anchors)
   - All code references (backtick-wrapped paths/symbols)
   - All image references

3. **Track documentation statistics**:
   - Total files: count
   - Total internal links: count
   - Total code references: count
   - Files modified in last 7 days (recent work)

This index will be used for all subsequent validation checks.

## Step 3: Validate Internal Links

Check all internal documentation links for correctness:

### 3a. Extract Internal Links

For each documentation file, find:
- Markdown links: `[text](/path/to/doc)`, `[text](../relative/path.mdx)`
- Anchor links: `[text](#heading)`, `[text](/path#heading)`
- Component links: `<LinkCard href="/path" />`, `<a href="/path">`

Use Grep patterns:
```bash
# Absolute internal links starting with /
grep -n '\[.*\](/' src/content/docs/ --include="*.md" --include="*.mdx"

# Relative links with ../
grep -n '\[.*\](\.\./' src/content/docs/ --include="*.md" --include="*.mdx"

# Anchor-only links
grep -n '\[.*\](#' src/content/docs/ --include="*.md" --include="*.mdx"
```

### 3b. Resolve and Validate Links

For each internal link:

1. **Resolve the target path**:
   - For absolute links (`/building-with-kessel/how-to/auth`):
     - Map to `src/content/docs/building-with-kessel/how-to/auth.mdx` (or `.md`)
     - Account for Astro's file extension handling
   
   - For relative links (`../concepts/consistency.mdx`):
     - Resolve relative to source file location
     - Example: `src/content/docs/how-to/auth.mdx` + `../concepts/consistency.mdx`
       → `src/content/docs/concepts/consistency.mdx`

2. **Check if target file exists**:
   - Try with `.mdx` extension first, then `.md`
   - If neither exists, mark as broken

3. **Validate anchors** (if link includes `#heading`):
   - Extract anchor from link (e.g., `#setup-credentials`)
   - Read target file and extract all headings
   - Convert heading to anchor format (lowercase, hyphens, no special chars)
   - Check if anchor exists in target's headings list
   - If not found, mark as broken anchor

4. **Check for common issues**:
   - **Incorrect base path**: Links using `/docs/` prefix when base is already configured
   - **Extension mismatch**: Link uses `.md` but file is `.mdx` (or vice versa)
   - **Case sensitivity**: Path differs only in case

5. **Assign confidence level**:
   - File not found: 95% confidence (broken)
   - Anchor not found: 85% confidence (heading may have been renamed)
   - Extension mismatch: 95% confidence (auto-fixable)
   - Base path issue: 90% confidence (pattern detection)

### 3c. Categorize and Prioritize Issues

For broken links, determine severity and fixability:

**Critical (breaks user experience)**:
- Link to deleted file → user gets 404
- Primary navigation link broken → major feature unreachable

**High (causes confusion)**:
- Link to moved file → user reaches wrong content
- Broken anchor → user doesn't land on expected section

**Medium (minor inconvenience)**:
- Extension mismatch → works in dev but may break in production
- Base path issue → may work in some contexts but not others

**Auto-fixable patterns**:
- File moved: suggest new path if similar name found
- Extension mismatch: suggest correct extension
- Base path: remove `/docs/` prefix if `base: "docs"` in config
- Renamed heading: suggest similar heading (Levenshtein distance < 3)

## Step 4: Detect Orphaned Pages

Find documentation pages with no incoming links using simplified grep-based approach:

### 4a. Simple Orphan Detection

For each documentation file:

1. **Extract filename without extension**:
   ```bash
   basename file.mdx .mdx
   # or
   basename file.md .md
   ```

2. **Count references across all docs**:
   ```bash
   grep -rl "filename" src/content/docs/ --include="*.md" --include="*.mdx" | wc -l
   ```
   
   Note: This counts files that mention the page name anywhere (links, text, etc.)

3. **Determine orphan status**:
   - **Count = 1**: Only the file itself mentions its name → **likely orphaned**
   - **Count = 0**: Not even self-referenced → **definitely orphaned** (unusual)
   - **Count ≥ 2**: Referenced elsewhere → **not orphaned**

4. **Exclude false positives**:
   - `index.mdx` files (entry points, expected to have fewer incoming links)
   - Files in `archive/` directory (expected to be orphaned)
   - Files modified < 7 days ago (work in progress)
   - Files in sidebar navigation (check astro.config.mjs or starlight config)

5. **Categorize orphans**:

   **True orphans** (count = 1, not in archive/, not recent):
   - Should be linked from somewhere OR archived
   - Example: `concepts/legacy-feature.mdx` with no references

   **Navigation-only** (in sidebar but not content-linked):
   - Accessible via navigation but not integrated into content flow
   - Example: `reference/error-codes.mdx` in sidebar but never referenced

   **Recently created** (orphaned, modified < 7 days ago):
   - Likely work in progress
   - Flag as "New page needs linking when ready"

   **Archive orphans** (in archive/ directory):
   - Expected to be orphaned
   - Status: OK, no action needed

6. **Confidence levels**:
   - True orphan: 70% confidence (grep may miss complex link patterns)
   - Navigation-only: 60% confidence (need to check sidebar config)
   - Recently created: 80% confidence (file timestamps are reliable)

### 4b. Report Orphaned Pages

```markdown
## Orphaned Pages (5)

| Page | Type | Last Modified | Confidence | Recommendation |
|------|------|---------------|------------|----------------|
| concepts/legacy-auth.mdx | True orphan | 90 days ago | 70% | Move to archive/ or link from migration guide |
| reference/grpc-errors.mdx | Navigation-only | 60 days ago | 60% | Link from error handling how-to |
| concepts/new-feature.mdx | Recently created | 3 days ago | 80% | WIP, link when ready |
```

Note: Lower confidence because grep-based detection can miss:
- Links constructed dynamically
- References in navigation config
- Mentions in non-standard formats

## Step 4c: Validate Diataxis Compliance

**Run if "Quick", "Full", "Thorough", or "Readability only" mode selected.**

Check that each documentation file follows Diataxis framework principles and serves human readers effectively.

### 4c-1. Identify Document Type from Location

For each documentation file, determine its intended Diataxis type:

**Location-based type mapping**:
```bash
# How-to guides (task-oriented)
src/content/docs/building-with-kessel/how-to/*.mdx → HOW_TO

# Explanations/Concepts (understanding-oriented)
src/content/docs/building-with-kessel/concepts/*.mdx → EXPLANATION
src/content/docs/running-kessel/*.mdx → EXPLANATION

# Reference (information-oriented)
src/content/docs/building-with-kessel/reference/*.mdx → REFERENCE
src/content/docs/contributing/client-api/*.mdx → REFERENCE

# Tutorials (learning-oriented)
src/content/docs/start-here/*.mdx → TUTORIAL
```

**Override**: If frontmatter includes `docType: client-package`, classify as REFERENCE.

### 4c-2. Check Type-Specific Requirements

For each file, validate it follows its type's principles:

#### For HOW_TO Guides (Task-Oriented)

Read the file and check for patterns using grep:

**Required patterns** (should be present):
```bash
# Task-focused title pattern
grep -i "^#.*how to\|^title:.*how to" file.mdx

# Step indicators (numbered lists, step headings)
grep -E "^(1\.|##.*(step|Step))" file.mdx

# Imperative verbs in headings
grep -E "^##.*(Configure|Set up|Create|Add|Install|Run|Test)" file.mdx

# Prerequisites section
grep -i "^##.*prerequisite" file.mdx
```

**Anti-patterns** (should NOT be present or minimal):
```bash
# Explanation language (concepts should be in separate docs)
grep -i "this section explains\|understanding how\|conceptually\|architecture of" file.mdx | wc -l
# Flag if >5 occurrences

# Extensive background (how-tos assume you know why)
# Check if first 20 lines contain action or just explanation
head -20 file.mdx | grep -E "^(1\.|##.*Step|Configure|Create|Run)" || FLAG
```

**Violations**:
- ❌ No clear task in title → "Missing 'How to' goal statement"
- ❌ >30% of content is explanatory → "Too much explanation, split into how-to + concept doc"
- ❌ No step-by-step structure → "Missing sequential steps"
- ❌ No prerequisites section → "Missing prerequisites"

**Confidence**: 75% (pattern-based detection)

#### For EXPLANATION Docs (Understanding-Oriented)

**Required patterns**:
```bash
# Explanation-focused headings
grep -E "^##.*(How.*work|Why|Architecture|Design|Model|Pattern)" file.mdx

# Diagrams (Mermaid blocks for architecture/flow)
grep -E "^```mermaid" file.mdx

# Comparison/trade-off language
grep -i "compared to\|trade-off\|alternatively\|difference between\|when to use" file.mdx
```

**Anti-patterns**:
```bash
# Procedural language (belongs in how-to)
grep -E "^(1\.|##.*Step|First,|Next,|Finally,)" file.mdx | wc -l
# Flag if >3 occurrences

# Command snippets without context (reference material)
grep -E "^\`\`\`(bash|sh)" file.mdx | wc -l
# Flag if >2 code blocks without explanation
```

**Violations**:
- ❌ Contains step-by-step instructions → "Procedural steps belong in how-to guide"
- ❌ No 'why' or 'how it works' → "Missing conceptual explanation"
- ❌ Tells reader what to do → "Use understanding-focused language, not imperative"
- ❌ No diagrams for complex concepts → "Consider adding Mermaid diagram"

**Confidence**: 70% (harder to distinguish from tutorials)

#### For REFERENCE Docs (Information-Oriented)

**Required patterns**:
```bash
# API/parameter documentation
grep -E "^\|.*\|.*\|" file.mdx  # Tables
grep -E "^###.*(Method|Function|Parameter|Field|Property)" file.mdx

# Consistent structure
# Check if all ### headings follow same pattern (e.g., all method names)
```

**Anti-patterns**:
```bash
# Opinion/recommendation language
grep -i "you should\|we recommend\|best practice\|prefer.*over" file.mdx | wc -l
# Flag if >3 occurrences

# Tutorial/teaching language
grep -i "let's\|we'll\|you'll learn" file.mdx | wc -l
# Flag if >2 occurrences

# Long narrative sections
# Flag if any paragraph >200 words (reference should be concise)
```

**Violations**:
- ❌ Contains recommendations → "Reference should state facts, link to how-to for usage"
- ❌ Inconsistent structure → "Use consistent format for all entries"
- ❌ Teaching/explaining → "Keep factual, link to explanation docs"
- ❌ Missing return values/parameters → "Incomplete reference"

**Confidence**: 80% (structural patterns easier to detect)

#### For TUTORIAL Docs (Learning-Oriented)

**Required patterns**:
```bash
# Learning journey language
grep -i "you'll\|we'll\|let's\|by the end" file.mdx

# Step-by-step with explanation
grep -E "^(1\.|##.*Step)" file.mdx
grep -i "this.*because\|notice that\|you can see" file.mdx

# Success criteria
grep -i "you should see\|result\|output" file.mdx
```

**Anti-patterns**:
```bash
# Assumes prior knowledge
grep -i "as you know\|already familiar\|you should understand" file.mdx | wc -l
# Flag if >2 occurrences

# Branching/alternatives (confuses learners)
grep -i "alternatively\|or you can\|another option" file.mdx | wc -l
# Flag if >3 occurrences

# Skipped steps
# Check for unexplained jumps (harder to detect programmatically)
```

**Violations**:
- ❌ Assumes prior knowledge → "Tutorial should teach from scratch"
- ❌ No hands-on activity → "Add concrete steps to follow"
- ❌ Branches into alternatives → "Keep linear, single path"
- ❌ No success feedback → "Add 'you should see X' confirmations"

**Confidence**: 75% (learning progression hard to validate)

### 4c-3. Check for Mixed Document Types

Detect documents that try to serve multiple purposes:

**Common mixed-type patterns**:

1. **How-to + Explanation**:
   - File in `how-to/` with >40% explanation content
   - Detection: Count explanation paragraphs vs procedural steps
   - Fix: Split into separate how-to + concept doc

2. **Explanation + How-to**:
   - File in `concepts/` with numbered steps
   - Detection: Grep for `^(1\.|##.*Step)`
   - Fix: Move steps to how-to, keep concepts in explanation

3. **Reference + Tutorial**:
   - API reference that tries to teach
   - Detection: Teaching language in reference location
   - Fix: Keep reference factual, create tutorial separately

4. **Everything doc**:
   - Single file mixing all types
   - Detection: Has steps + explanations + parameter tables + learning language
   - Fix: Split into 3-4 separate documents

**Confidence**: 70% (requires content understanding)

### 4c-4. Validate Cross-Document Links

Check that documents link to other types appropriately:

**Expected link patterns**:
```bash
# How-tos should link to concepts (for understanding)
grep -l "concepts/" src/content/docs/building-with-kessel/how-to/*.mdx

# How-tos should link to reference (for details)
grep -l "reference/\|client-api/" src/content/docs/building-with-kessel/how-to/*.mdx

# Concepts should link to how-tos (for application)
grep -l "how-to/" src/content/docs/building-with-kessel/concepts/*.mdx

# Reference should link to how-tos (for usage examples)
grep -l "how-to/" src/content/docs/contributing/client-api/*.mdx
```

**Violations**:
- ❌ How-to never links to concepts → "Add links to background concepts"
- ❌ Concept never links to how-tos → "Add links to practical guides"
- ❌ Reference has no usage links → "Link to how-to showing usage"

**Confidence**: 85% (link presence is objective)

### 4c-5. Categorize and Report Diataxis Issues

For each violation found, assign severity:

**Critical** (fundamentally wrong document type):
- How-to with no steps (actually an explanation)
- Explanation with only steps (actually a how-to)
- Document in wrong directory for its actual type

**High** (major Diataxis violation):
- Mixed-type document (needs splitting)
- Wrong tone for type (imperative in explanation, passive in how-to)
- Missing essential elements (no steps in how-to, no 'why' in explanation)

**Medium** (minor violation):
- Missing cross-document links
- Some mixed content but <30% off-type
- Missing optional sections (diagrams, troubleshooting)

**Low** (style/polish):
- Inconsistent heading style
- Could use more examples
- Minor language improvements

## Step 4d: Check Human Readability Patterns

**Run if "Full", "Thorough", or "Readability only" mode selected.**

Detect LLM-specific anti-patterns that hurt human readability.

### 4d-1. Structural Readability Checks

For each documentation file, check structural patterns:

#### Missing Code Examples

```bash
# Count code blocks per file
grep -c "^```" file.mdx

# Categorize by file type
if [[ $(dirname file.mdx) == *"how-to"* ]]; then
  # How-to guides should have ≥1 code example
  if [ count -lt 1 ]; then FLAG "No code examples in how-to"; fi
fi
```

**Rules**:
- How-to with 0 code blocks → Flag "Missing practical examples"
- How-to >500 lines with <2 code blocks → Flag "Too abstract, add examples"
- Tutorial with 0 code blocks → Flag "Tutorial needs hands-on code"

**Confidence**: 90% (objective count)

#### Late First Action

Check how long before user can do something:

```bash
# Extract first 30 lines
head -30 file.mdx > intro.txt

# Check for actionable content
grep -E "^(1\.|##.*Step|Configure|Run|Install|Create|```)" intro.txt
```

**Rules**:
- How-to with >150 words before first action → Flag "Introduction too long"
- Tutorial with >200 words before hands-on → Flag "Get to action faster"

**Confidence**: 75% (word count is objective, but threshold is heuristic)

#### Missing Success Criteria

```bash
# Look for success indicators
grep -i "you should see\|output will\|result:\|success" file.mdx
```

**Rules**:
- How-to with no success criteria → Flag "How does user know it worked?"
- Tutorial with no checkpoints → Flag "Add 'you should see' confirmations"

**Confidence**: 70% (may express success differently)

#### Wall of Text

```bash
# Check for long sections without headings
awk '/^##/ {line=NR} END {print NR-line}' file.mdx
```

**Rules**:
- >300 lines without section heading → Flag "Break into sections"
- Paragraph >200 words → Flag "Break into shorter paragraphs"

**Confidence**: 90% (objective measurement)

### 4d-2. Language Quality Checks

Detect LLM writing patterns that hurt readability:

#### Passive Voice Overuse

```bash
# Count passive voice indicators
grep -io "is \w*ed\|are \w*ed\|was \w*ed\|were \w*ed\|be \w*ed\|been \w*ed\|can be\|should be\|will be" file.mdx | wc -l

# Count total sentences (approximate)
grep -o '\.' file.mdx | wc -l

# Calculate ratio
```

**Rules**:
- Passive voice >40% of sentences → Flag "Use active voice"
- How-to with >30% passive → Flag "Use imperative: 'Configure X', not 'X can be configured'"

**Confidence**: 65% (passive voice detection is imprecise with grep)

#### Qualifier/Hedge Word Overuse

```bash
# Count hedge words
grep -io "generally\|typically\|usually\|often\|sometimes\|may\|might\|could\|possibly\|perhaps" file.mdx | wc -l

# Per 100 words
total_words=$(wc -w < file.mdx)
qualifier_density=$((count * 100 / total_words))
```

**Rules**:
- Qualifier density >5 per 100 words → Flag "Too many qualifiers, be more direct"
- Reference doc with high qualifiers → Flag "Reference should state facts"

**Confidence**: 85% (objective count)

#### Generic/Vague Language

```bash
# Flag vague instructions
grep -i "configure correctly\|set up properly\|use appropriately\|as needed\|when necessary" file.mdx
```

**Rules**:
- Any instance → Flag "Be specific: what values? which settings?"

**Confidence**: 90% (exact phrase matching)

#### Average Sentence Length

```bash
# Rough sentence count
sentences=$(grep -o '\.' file.mdx | wc -l)
words=$(wc -w < file.mdx)
avg_length=$((words / sentences))
```

**Rules**:
- Average >25 words → Flag "Sentences too long, break into shorter ones"
- Average >30 words → Flag (High severity) "Overly complex sentences"

**Confidence**: 70% (. doesn't always end sentences)

### 4d-3. Code Example Quality

Check that code examples are complete and useful:

#### Incomplete Examples

For each code block, check for common completeness issues:

```bash
# Extract code blocks
awk '/^```/{flag=!flag; next} flag' file.mdx > code-block.txt

# Check for completeness markers
# Go: imports, error handling
if [[ lang == "go" ]]; then
  grep "import" code-block.txt || FLAG "Missing imports"
  grep "err" code-block.txt || FLAG "No error handling shown"
fi

# Python: imports, exception handling
if [[ lang == "python" ]]; then
  grep "import\|from" code-block.txt || FLAG "Missing imports"
  grep "except\|try" code-block.txt || FLAG "No exception handling"
fi
```

**Rules**:
- Code example with no imports → Flag "Show complete, runnable example"
- Only happy-path code (no error handling) → Flag "Include error handling"
- Placeholder values not explained → Flag "Explain what to replace"

**Confidence**: 75% (can detect presence, not correctness)

#### Region Marker Issues

```bash
# Check for region markers in examples/
grep -E "^//#region|^# region" src/examples/**/* 

# Check for region references in docs
grep -E 'regions="[^"]*"' src/content/docs/**/*.mdx
```

**Rules**:
- Code in `src/examples/` with no regions → Flag "Add region markers"
- Doc references non-existent region → Flag "Region name mismatch"

**Confidence**: 90% (exact pattern matching)

### 4d-4. Categorize and Report Readability Issues

**Critical readability issues**:
- Incomplete code examples (can't copy-paste)
- Vague instructions ("configure properly")
- How-to with no actionable steps

**High readability issues**:
- Missing code examples in how-to
- Introduction >150 words before action
- No success criteria
- Excessive passive voice (>40%)

**Medium readability issues**:
- Long paragraphs (>200 words)
- High qualifier density (>5 per 100 words)
- Average sentence >25 words
- Wall of text (>300 lines without heading)

**Low readability issues**:
- Could use more examples
- Minor language polish needed

## Step 5: Validate Source Code References

**Only if "Full", "Thorough", or "Stale only" mode selected.**

Check that documented code actually exists in source repositories:

### 5a. Discover Source Repositories

1. Check if `docs/sources.yaml` exists and read it
2. For each repository, check if accessible:
   ```bash
   ls ../repository-name/.git
   ```
3. Track which repositories are available for validation

If no repositories found or accessible, skip this step and note in report:
```
⚠️ Source code validation skipped - no source repositories accessible
  To enable: ensure source repos are cloned in parent directory
  Or create docs/sources.yaml with repository paths
```

### 5b. Sample or Validate Code References

**For "Full" mode** - Sample approach (faster):
1. Extract all backtick-wrapped code references
2. Randomly sample 20-30 references
3. Validate sample against source code
4. Extrapolate likely total issues

**For "Thorough" mode** - Complete validation (slower):
1. Extract all code references
2. Validate every single reference
3. Report all issues found

**Reference types to check**:

1. **File path references**:
   ```bash
   grep -rh '`[a-z_/]*/.*\.(go|py|proto|ts|java|rb)`' src/content/docs/
   ```
   Examples: `` `pkg/client/builder.go` ``, `` `api/v1beta2/inventory.proto` ``

2. **Symbol references** (struct/class/function names):
   ```bash
   grep -rh '`[A-Z][a-zA-Z0-9_]*`' src/content/docs/
   ```
   Examples: `` `ClientBuilder` ``, `` `ReportResource` ``, `` `OAuth2ClientCredentials` ``

3. **API method references**:
   - Pattern: mentioned in API documentation
   - Extract method names from docs
   - Search protobuf files for `rpc MethodName`

### 5c. Validate Against Source

For each reference:

**File paths**:
```bash
# Check if file exists in appropriate repository
ls ../inventory-api/pkg/client/builder.go
```
- ✅ Found: Valid reference
- ❌ Not found: Search for similar filename (may have moved)

**Symbols**:
```bash
# Search for type/class/struct definition
grep -r "type ClientBuilder\|class ClientBuilder\|struct ClientBuilder" ../kessel-sdk-go/
```
- ✅ Found: Valid reference (95% confidence)
- ❌ Not found: Stale reference or renamed (85% confidence)

**API methods**:
```bash
# Search protobuf for RPC definition
grep -r "rpc ReportResource" ../inventory-api/**/*.proto
```
- ✅ Found: Valid reference (95% confidence)
- ❌ Not found: Check archived versions (may be deprecated)

### 5d. Categorize Stale References

**Critical stale items** (95% confidence):
- Documented API methods that don't exist → misleads users
- Required configuration that doesn't work → breaks integrations
- Core symbols referenced but not found → documentation incorrect

**High priority stale items** (85% confidence):
- File paths to files that don't exist → broken references
- Symbols not found in expected location → may be moved/renamed
- Deprecated-then-removed features still documented as current

**Medium priority stale items** (70% confidence):
- Methods/functions with similar names found → likely renamed
- Files found in different paths → likely moved
- Optional configuration not found → may be removed or renamed

**Report stale references**:
```markdown
## Stale Code References (3)

| Reference | File | Line | Confidence | Issue |
|-----------|------|------|------------|-------|
| `CheckResource` method | reference/api.mdx | 45 | 95% | Method not found in v1beta2 proto |
| `pkg/auth/legacy.go` | how-to/auth.mdx | 78 | 95% | File does not exist |
| `OAuth2Config` | concepts/auth.mdx | 123 | 85% | Symbol not found (possibly renamed to OAuth2ClientCredentials) |
```

## Step 6: Validate Assets and Images

Check that all referenced images and assets exist:

1. **Extract image references**:
   ```bash
   # Markdown images
   grep -r '!\[.*\](' src/content/docs/ --include="*.md" --include="*.mdx"
   
   # HTML img tags
   grep -r '<img src=' src/content/docs/ --include="*.mdx"
   
   # Astro Image components
   grep -r '<Image src=' src/content/docs/ --include="*.mdx"
   ```

2. **For each image reference**:
   - Resolve path (relative to `public/` directory or source file)
   - Check if file exists
   - Track file size (warn if >500KB)

3. **Find unused assets** (optional, low priority):
   - List all files in `public/images/`
   - Cross-check against referenced images
   - Flag images that exist but aren't referenced anywhere

4. **Confidence**: 95% (file system checks are reliable)

## Step 7: Build Validation

Run a build check to catch issues the static site generator would flag:

1. **Run build**:
   ```bash
   npm run build 2>&1 | tee build-output.txt
   ```

2. **Parse build output** for errors:
   - TypeScript errors in `.astro` or `.mdx` files
   - Frontmatter schema validation errors (Zod)
   - Broken imports in components
   - Routing conflicts

3. **Categorize build issues**:
   - **Blocking errors**: Build fails, must fix (100% confidence)
   - **Warnings**: Build succeeds but issues present (varies)

Note: This step is always run regardless of validation mode (quick/full/thorough).

**Confidence**: 100% (build either passes or fails)

## Step 8: Present Quick Auto-Fix Summary

**Before showing full report**, present immediately fixable issues:

```markdown
## Auto-Fix Summary

I found issues I can fix automatically:

✅ **Broken Links** (2 fixes available)
  - Remove /docs/ prefix from 2 internal links
  
✅ **Extension Mismatches** (0 fixes available)

✅ **Broken Anchors** (0 fixes available)

Total auto-fixable: 2 issues

Apply all fixes now? [Yes / Show me each / Skip for now]
```

Wait for user response. If "Yes", proceed to Step 9. If "Show me each", present one by one. If "Skip", continue to full report.

## Step 9: Apply Automated Fixes (if approved)

For each auto-fixable issue approved by user:

### 9a. Auto-Fixable Issue Types

**Broken links with known target** (95% confidence):
- File moved: update to new path
- Extension mismatch: change `.md` ↔ `.mdx`
- Base path: remove `/docs/` prefix if `base: "docs"` in config

**Broken anchors** (85% confidence):
- Heading renamed: update to new anchor if only one similar heading
- Anchor format: fix format (e.g., spaces vs hyphens)

**Extension issues** (95% confidence):
- Link uses wrong extension but file exists with other extension

### 9b. Apply Fixes

For each approved fix:

1. **Read the file** containing the issue
2. **Apply the fix** using Edit tool
3. **Verify the fix** by re-checking the reference
4. **Track applied fixes** for summary

Example fix:
```diff
- [Guide](/docs/building-with-kessel/how-to/guide/)
+ [Guide](../../building-with-kessel/how-to/guide)
```

### 9c. Fixes That Need Manual Review

Issues that cannot be auto-fixed (flag for manual work):

- **Deleted code with no replacement**: User must decide what to document
- **Multiple possible targets**: Ambiguous which file/heading to link to
- **Content needs rewriting**: Stale docs need conceptual updates
- **Orphaned pages**: Need manual review to decide keep/archive/delete

## Step 10: Generate Validation Report

Compile all findings into a comprehensive report:

### 10a. Calculate Health Score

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
- Diataxis violation (critical): -3 points each
- Diataxis violation (high): -2 points each
- Diataxis violation (medium): -1 point each
- Readability issue (critical): -2 points each
- Readability issue (high): -1.5 points each
- Readability issue (medium): -0.5 points each

Score bands:
- 90-100: Excellent
- 80-89: Good
- 70-79: Fair
- 60-69: Needs attention
- <60: Poor
```

### 10b. Present Report

```markdown
## Documentation Health Report

**Overall Score**: 92/100 (Excellent)
**Validation Mode**: Full
**Validation Coverage**: 85% (sampled code references, all links checked)
**Duration**: 4m 32s

### Summary

- **Total files**: 44
- **Links checked**: 160
  - ✅ Valid: 158 (98.8%)
  - ❌ Broken: 2 (1.2%)
- **Pages**:
  - ✅ Well-linked: 39 (88.6%)
  - ⚠️ Orphaned: 5 (11.4%)
- **Diataxis compliance**:
  - ✅ Compliant: 38 (86.4%)
  - ⚠️ Violations: 6 (13.6%)
- **Readability**:
  - ✅ Good: 40 (90.9%)
  - ⚠️ Issues: 4 (9.1%)
- **Code references** (sampled):
  - ✅ Valid: 25/28 (89.3%)
  - ❌ Stale: 3/28 (10.7%)
- **Build**: ✅ Passing

### Issues by Severity

- 🔴 Critical: 0
- 🟡 High: 2 (broken links with incorrect prefix)
- 🟢 Medium: 5 (orphaned pages)
- ℹ️ Low: 0

### Auto-Fixes Applied

✅ Fixed 2 link prefix issues in getting-started.mdx

### Remaining Issues

⚠️ 5 orphaned pages need manual review
⚠️ 3 stale code references need updating (sampled)

---

## Detailed Findings

### High Priority Issues (2)

**1. Incorrect Link Prefix**
- File: `src/content/docs/start-here/getting-started.mdx:35`
- Confidence: 90%
- Issue: Link uses `/docs/` prefix
- Status: ✅ **FIXED**

**2. Incorrect Link Prefix**
- File: `src/content/docs/start-here/getting-started.mdx:353`
- Confidence: 90%
- Issue: Link uses `/docs/` prefix
- Status: ✅ **FIXED**

### Diataxis Violations (6)

**1. Mixed Document Type (High)**
- File: `src/content/docs/building-with-kessel/how-to/workspace-setup.mdx`
- Type: How-to guide (should be task-oriented)
- Confidence: 75%
- Issue: >40% of content explains concepts instead of giving steps
- Recommendation: Split into how-to + concept doc
  - Move lines 45-120 to `concepts/workspace-model.mdx`
  - Keep procedural steps in how-to

**2. Missing Essential Elements (High)**
- File: `src/content/docs/building-with-kessel/how-to/configure-auth.mdx`
- Type: How-to guide
- Confidence: 80%
- Issue: No prerequisites section
- Recommendation: Add prerequisites at the top

**3. Wrong Tone for Type (Medium)**
- File: `src/content/docs/building-with-kessel/concepts/rbac.mdx`
- Type: Explanation (should be understanding-oriented)
- Confidence: 70%
- Issue: Uses imperative verbs ("Configure roles", "Set permissions")
- Recommendation: Change to explanatory language ("Roles can be configured...", "The system determines permissions...")

**4. Missing Cross-Links (Medium)**
- File: `src/content/docs/building-with-kessel/how-to/protect-endpoint.mdx`
- Type: How-to guide
- Confidence: 85%
- Issue: No links to concept docs
- Recommendation: Link to `concepts/authorization.mdx` in introduction

**5. Incomplete Reference (High)**
- File: `src/content/docs/contributing/client-api/relations-v1beta2.mdx`
- Type: Reference
- Confidence: 80%
- Issue: Methods listed but missing return values
- Recommendation: Document return types for all methods

**6. Tutorial Assumes Knowledge (High)**
- File: `src/content/docs/start-here/getting-started.mdx`
- Type: Tutorial
- Confidence: 75%
- Issue: Mentions "workspace hierarchy" without explanation
- Recommendation: Explain concepts as you go, or link to concept doc

### Readability Issues (4)

**1. Incomplete Code Example (Critical)**
- File: `src/content/docs/building-with-kessel/how-to/report-resources.mdx`
- Line: 78
- Confidence: 90%
- Issue: Code example missing imports and error handling
- Recommendation: Show complete, runnable code

**2. Vague Instructions (Critical)**
- File: `src/content/docs/building-with-kessel/how-to/configure-tls.mdx`
- Line: 45
- Confidence: 90%
- Issue: Says "configure properly" without specifics
- Recommendation: Replace with specific values/steps

**3. No Success Criteria (High)**
- File: `src/content/docs/building-with-kessel/how-to/integrate-sdk.mdx`
- Confidence: 75%
- Issue: No "you should see" or output example
- Recommendation: Add expected output at end

**4. Excessive Passive Voice (High)**
- File: `src/content/docs/building-with-kessel/how-to/setup-monitoring.mdx`
- Confidence: 65%
- Issue: 45% passive voice ("metrics can be collected")
- Recommendation: Use active/imperative ("Collect metrics by...")

### Medium Priority Issues (5)

[Orphaned pages list with confidence levels...]

### Validation Coverage

This validation checked:
- ✅ 100% of internal links
- ✅ 100% of anchors
- ✅ 100% of Diataxis compliance
- ✅ 100% of readability patterns
- ✅ 100% of build process
- ⚠️ 64% of code references (28/44 sampled)
- ✅ 100% of images
- ❌ 0% of external links (not requested)

To improve coverage, run in "Thorough" mode.
```

### 10c. Track Trends (Optional)

If `docs/validation-history.json` exists, compare with previous run:

```markdown
### Trend

📈 Health score: 85 → 92 (+7 points)
📉 Broken links: 8 → 2 (-6 issues)
📊 Orphaned pages: 5 → 5 (no change)

You're making progress! Keep it up.
```

## Step 11: Offer Next Steps

Present options to user:

```markdown
## Next Steps

What would you like to do?

1. **Export detailed report** - Save to `docs/validation-report.md` and `.json`
2. **Fix remaining issues** - I can help with orphaned pages and stale refs
3. **Run in thorough mode** - Validate all code references (not just sample)
4. **Run /doc-gaps** - Fill missing documentation for stale API references
5. **Done** - Exit, I'll handle remaining issues manually

[User selects option]
```

Based on selection:
- Option 1: Export reports (markdown + JSON)
- Option 2: Guide user through manual fixes
- Option 3: Re-run with thorough mode
- Option 4: Launch doc-gaps skill
- Option 5: Complete and summarize

## Step 12: Export Validation Report (if requested)

Create comprehensive markdown and JSON reports:

### Markdown Report

**File**: `docs/validation-report.md`

```markdown
# Documentation Validation Report

**Generated**: 2026-04-17 10:30:00
**Validation Mode**: Full (sampled code references)
**Coverage**: 85%
**Duration**: 4m 32s

## Executive Summary

[Same content as Step 10 report]

## Detailed Findings

### High Priority Issues (2)
[Full details with file paths, line numbers, confidence, evidence]

### Medium Priority Issues (5)
[Full details...]

## Validation Methodology

**Checks performed**:
- ✅ Scanned 44 documentation files
- ✅ Validated 160 internal links
- ✅ Sampled 28 code references across 4 repositories
- ✅ Validated 1 image reference
- ✅ Ran build check (passed)
- ⚠️ Orphan detection (grep-based, 70% confidence)

**Source repositories checked**:
- inventory-api (../inventory-api) - commit abc1234
- relations-api (../relations-api) - commit def5678
- kessel-sdk-go (../kessel-sdk-go) - commit ghi9012
- kessel-sdk-py (../kessel-sdk-py) - commit jkl3456

**Confidence levels**:
- Link validation: 90-95%
- Build validation: 100%
- Code reference validation (sampled): 85%
- Orphan detection: 70%

## Recommendations

1. Fix critical issues immediately (0 found ✅)
2. Address high priority issues (2 auto-fixed ✅)
3. Review orphaned pages manually (5 pending)
4. Consider thorough mode for complete code validation
```

### JSON Report

**File**: `docs/validation-report.json`

```json
{
  "generated": "2026-04-17T10:30:00Z",
  "mode": "full",
  "coverage": 85,
  "duration_seconds": 272,
  "health_score": 92,
  "summary": {
    "total_files": 44,
    "total_links": 160,
    "broken_links": 2,
    "orphaned_pages": 5,
    "stale_references": 3,
    "build_status": "passing",
    "auto_fixes_applied": 2
  },
  "issues": [
    {
      "id": 1,
      "severity": "high",
      "type": "broken_link_prefix",
      "file": "src/content/docs/start-here/getting-started.mdx",
      "line": 35,
      "confidence": 90,
      "description": "Link uses /docs/ prefix",
      "auto_fixable": true,
      "status": "fixed",
      "evidence": "Link: /docs/building-with-kessel/..., base configured as 'docs'"
    }
  ],
  "validation_coverage": {
    "links": 100,
    "anchors": 100,
    "code_references": 64,
    "images": 100,
    "build": 100,
    "external_links": 0
  }
}
```

### Update History

Append to `docs/validation-history.json`:

```json
{
  "validations": [
    {
      "timestamp": "2026-04-17T10:30:00Z",
      "mode": "full",
      "health_score": 92,
      "issues_found": 7,
      "issues_fixed": 2
    },
    {
      "timestamp": "2026-04-10T14:15:00Z",
      "mode": "quick",
      "health_score": 85,
      "issues_found": 10,
      "issues_fixed": 0
    }
  ]
}
```

This allows trend tracking over time.

## Rules and Best Practices

1. **Always show confidence levels** - some checks are more reliable than others
2. **Prioritize auto-fixes** - show fixable issues first
3. **Sample when appropriate** - full validation is slow, sampling is often sufficient
4. **Track validation coverage** - tell user what % was checked vs skipped
5. **Be specific in reports** - include file path, line number, confidence, evidence
6. **Don't modify without approval** - show diffs before applying fixes
7. **Use grep-based detection for orphans** - complex graph algorithms are overkill
8. **Validate build first** - if build fails, many other checks are moot
9. **Skip source validation gracefully** - if repos unavailable, note and continue
10. **Export reports by default** - useful for tracking and CI/CD
11. **Provide time estimates** - users need to know how long validation will take
12. **Track trends** - comparing with previous runs shows progress
13. **Validate for humans first** - Diataxis and readability checks ensure docs serve human needs, not just technical correctness
14. **Flag LLM anti-patterns** - passive voice, qualifiers, vague instructions are red flags for AI-generated docs
15. **Document type must be clear** - every doc should fit exactly one Diataxis category; mixed-type docs confuse readers
16. **Complete examples only** - code snippets must be runnable; incomplete examples frustrate users
17. **Separate validation from fixing** - identify issues first, then present fixes for approval

## Configuration

Optional configuration file at `docs/validation-config.yaml`:

```yaml
# Validation Configuration
validation:
  # Modes
  default_mode: full  # quick, full, thorough
  
  # Thresholds
  fail_on_critical: true
  min_health_score: 80
  
  # Sampling (for full mode)
  code_reference_sample_size: 30
  
  # Skip patterns
  skip_directories:
    - src/content/docs/archive/
  skip_files:
    - src/content/docs/wip/
  
  # Confidence thresholds
  min_confidence_auto_fix: 90
  min_confidence_report: 70
  
  # Image validation
  max_image_size_kb: 500
  
  # Report output
  export_reports: true
  export_formats: [markdown, json]
  track_history: true
```

## Notes

- Complementary to `/doc-gaps` - validation finds broken docs, doc-gaps finds missing docs
- Run periodically (weekly recommended) to maintain documentation health
- Lower confidence for orphan detection due to grep limitations
- Sampling approach balances speed vs thoroughness for code references
- Build validation is authoritative - if build passes, routing is correct
- Trend tracking helps teams see improvement over time
- **Human-centered validation is critical** - technical correctness doesn't guarantee human usability
- **Diataxis compliance prevents confused readers** - each document type serves a different need
- **Readability checks catch LLM-generated problems** - AI often produces formally correct but unhelpful docs
- **Pattern-based detection has limits** - human review is still essential for final quality
- Read more about Diataxis framework at https://diataxis.fr/
