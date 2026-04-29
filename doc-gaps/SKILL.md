---
name: doc-gaps
description: Analyze source repositories to find and fill documentation gaps
---

Analyze source code repositories to identify documentation gaps and generate missing documentation. $ARGUMENTS

This skill discovers what's implemented in source repositories, compares it to existing documentation, identifies gaps, and helps fill them with proper documentation following the Diataxis framework. All generated documentation undergoes dual review: technical accuracy verification and Diataxis compliance validation.

Whenever you need to ask the user a question, always use the AskUserQuestion tool — never ask as plain text.

## Step 1: Discover Source Repositories

First, check if a `docs/sources.yaml` file exists. If it exists, read it to get the list of known repositories with their local paths.

If the file exists:
- Present the repositories from the file to the user
- Ask if they want to add any additional repositories
- Ask if any should be excluded from this analysis

If the file does NOT exist:
- Scan the documentation to find referenced source repositories
- Look for common patterns in the documentation files:
  - GitHub repository URLs (e.g., `https://github.com/project-kessel/inventory-api`)
  - buf.build schema references (e.g., `buf.build/project-kessel/inventory-api`)
  - Package/module references in code examples
  - Links in astro.config.mjs (OpenAPI spec sources)
- Use Grep to search for these patterns across the `src/content/docs/` directory and configuration files

Build a list of discovered repositories and present them to the user in a table format:

```markdown
| Repository | Type | Local Path | Source |
|------------|------|------------|--------|
| inventory-api | gRPC API | ../inventory-api | GitHub |
| relations-api | gRPC API | ../relations-api | GitHub |
| kessel-sdk-go | SDK | ../kessel-sdk-go | GitHub |
...
```

Ask the user:
- Should we analyze all of these repositories?
- Are there any additional repositories to include?
- Are there any to exclude from the analysis?

Wait for confirmation before proceeding.

## Step 2: Access Source Repositories

For each confirmed repository, determine how to access it by searching common locations:

1. **Search for local clone**:
   - Check parent directory: `../repository-name/`
   - Check grandparent: `../../repository-name/`
   - For example, if looking for `inventory-api`, check `../inventory-api/`, `../../inventory-api/`

2. **Verify the repository** by checking for a `.git` directory or key files (e.g., `go.mod` for Go repos)

3. **If not found locally**: Ask the user if they want to:
   - Provide the exact local path
   - Clone the repository now (use the GitHub URL from `docs/sources.yaml`)
   - Skip this repository for this run

For each accessible repository, verify you can read its contents and note its location.

## Step 2a: Verify Repository State

For each found repository, check its git state to ensure we're analyzing the right code:

1. **Check current branch**:
   ```bash
   git branch --show-current
   ```
   
2. **Check current commit**:
   ```bash
   git rev-parse HEAD
   git log -1 --oneline
   ```

3. **Check if it's a fork**:
   ```bash
   git remote -v
   ```
   - Look for `origin` pointing to a fork vs the canonical repo (from `docs/sources.yaml`)
   - If it's a fork, check if there's an `upstream` remote

4. **Check status vs remote**:
   ```bash
   git fetch origin  # or upstream if fork
   git rev-list --left-right --count HEAD...origin/main  # (or master)
   ```
   - This shows commits behind/ahead

5. **Check working directory status**:
   ```bash
   git status --porcelain
   ```
   - Check for uncommitted changes

6. **Present repository state to user**:

   For each repository, show:
   ```
   Repository: inventory-api (../inventory-api)
   - Branch: feature-new-api (⚠️ not main)
   - Commit: abc1234 "Add new feature" (2 hours ago)
   - Remote: origin → https://github.com/yourfork/inventory-api (⚠️ fork)
   - Status: 5 commits behind upstream/main, 3 commits ahead
   - Working dir: Clean
   
   ⚠️ This repository may not reflect the latest production code
   ```

7. **Ask the user for each repository**:

   Use AskUserQuestion with options:
   - **"Update to latest main"** (Recommended) - Stash changes if dirty, checkout main, pull latest
   - **"Update to upstream main"** (if fork) - Add upstream remote if missing, fetch, checkout upstream/main
   - **"Continue with current state"** - Use current branch/commit as-is
   - **"Specify branch/commit"** - Let user specify exact ref to analyze
   - **"Skip this repository"** - Don't analyze this repo

8. **If user chooses to update**:
   - For dirty working directory: `git stash push -m "doc-gaps skill stash"`
   - `git checkout main` (or `master`)
   - `git pull origin main` (or `git pull upstream main` for forks)
   - Inform user if stash was created: "Stashed uncommitted changes. Restore with: `git stash pop`"

9. **Record the final state** for each repository:
   - Final branch/commit being analyzed
   - Whether it's up-to-date with remote
   - Include this in the documentation metadata as HTML comments:
     ```markdown
     <!-- Generated from source analysis:
          - inventory-api: main@abc1234 (2024-04-09)
          - relations-api: main@def5678 (2024-04-09)
     -->
     ```

10. **Handle edge cases**:
    - **No main/master branch**: Ask user which branch is canonical (e.g., `develop`, `trunk`)
    - **Detached HEAD**: Show commit and ask if this is intentional
    - **Multiple remotes**: Clarify which remote is canonical
    - **No remote configured**: Warn that we can't verify if code is up-to-date

## Step 2b: Save Repository Configuration (Optional)

If `docs/sources.yaml` does not exist OR if repositories were added/modified:

Ask the user if they want to save the repository configuration for future use.

If yes, create or update `docs/sources.yaml` with the following structure:

```yaml
# Documentation Sources
# This file lists source repositories relevant for documentation generation.
# See the file header for AI agent instructions on locating repositories locally.
repositories:
  - name: repository-name
    type: api|sdk|schema|service
    github: https://github.com/org/repo
    description: Brief description
    technologies:
      - Language/Tech1
      - Language/Tech2
```

This file will be used in future runs to skip discovery and immediately identify which repositories are relevant. It's documented in AGENTS.md for other AI agents to discover.

## Step 3: Analyze Source Code

Launch background agents to analyze each repository in parallel. Each agent should extract relevant information based on repository type:

### For API Repositories (inventory-api, relations-api)

Search for and parse:
- **Protobuf files** (`.proto`): Find all service definitions, RPC methods, message types, fields, enums
- **OpenAPI/Swagger specs**: If present, extract REST endpoints
- **Configuration files**: Find config options (YAML, TOML, env vars)
- **Error definitions**: Look for error codes, error types

Extract:
- Service names and their methods
- Request/response message structures
- Field names, types, and comments
- Configuration parameters and defaults

### For SDK Repositories (kessel-sdk-*)

Search for and parse:
- **Public API surface**: Exported functions, classes, methods
- **Test files**: Integration tests and examples
- **Configuration options**: Initialization parameters
- **README examples**: Code snippets showing usage

Extract:
- Class names and their methods
- Function signatures and parameters
- Example code from tests
- Configuration patterns

### For Service/Deployment Repositories

Search for:
- **Deployment manifests** (Dockerfile, k8s YAML)
- **Configuration schemas**
- **Monitoring/observability setup**
- **Environment variables**

Extract:
- Deployment options
- Configuration parameters
- Monitoring metrics
- Operational procedures

**For each repository**, the agent should return a structured summary of what was found (do NOT write files yet, just collect information).

## Step 4: Analyze Current Documentation

Scan the `src/content/docs/` directory to build an index of what's currently documented:

Use Glob to find all documentation files, then for each file:
- Extract the title and description from frontmatter
- Identify what topics are covered (API methods, features, config options)
- Note the doc type (tutorial, how-to, explanation, reference based on location)
- Build a searchable index of documented items

Create an index structure like:
```
Documented APIs:
  - ReportResource (v1beta2): src/content/docs/building-with-kessel/how-to/report-resources.mdx
  - Check: src/content/docs/start-here/getting-started.mdx

Documented SDK functions:
  - ClientBuilder: src/content/docs/contributing/client-api/inventory-v1beta2.mdx

Documented configs:
  - KESSEL_URL: src/content/docs/start-here/getting-started.mdx
```

## Step 5: Gap Analysis

Compare the source code analysis (Step 3) with the documentation index (Step 4) to identify gaps.

For each item found in source code, check if it's documented:

### API Gaps
- gRPC method in .proto but not mentioned in any doc → Critical gap
- Method mentioned but no request/response example → Medium gap
- New fields in v1beta2 not documented → High gap

### SDK Gaps
- Public class/function with no documentation → High gap
- Function documented but no code example → Medium gap
- Configuration option not mentioned → Medium gap

### Feature Gaps
- Feature in code but no how-to guide → High gap
- Workflow implemented but not explained → Medium gap

### Configuration Gaps
- Config option in code but not in reference → Medium gap
- Environment variable used but not documented → High gap

### Operational Gaps
- Deployment option available but not documented → Medium gap
- Monitoring metric exported but not listed → Low gap

### Conceptual Gaps
- Core system behavior (like eventual consistency, CDC pipeline) not explained → Critical gap
- Stub concept pages (only frontmatter, no content) → High gap
- Architecture patterns implemented but not documented → High gap
- Design decisions or trade-offs not explained → Medium gap

**For Conceptual Gaps**, analyze the source code to understand:
- How the system works internally (e.g., CDC pipeline, consistency models)
- What architectural patterns are used (e.g., outbox pattern, circuit breakers)
- Performance characteristics and trade-offs
- Design rationale that users need to understand

Generate concept documentation by:
1. Deeply analyzing source code implementation
2. Understanding the "why" and "how it works"
3. Writing explanatory content (Diataxis explanation style)
4. Including diagrams where helpful (Mermaid)

Categorize each gap by:
- **Type**: API Reference, How-to, Conceptual, Configuration, Operational
- **Severity**: Critical, High, Medium, Low
- **Component**: Which repository/module

Note: "Conceptual" type maps to Diataxis "Explanation" documents.

## Step 6: Present Gaps and Prioritize

Present the gaps to the user in a prioritized table:

```markdown
## Documentation Gaps Found

| # | Gap | Type | Severity | Repository | Description |
|---|-----|------|----------|------------|-------------|
| 1 | ReportResource.representations.metadata.last_modified | API Reference | Critical | inventory-api | New field in v1beta2 not documented |
| 2 | Workspace hierarchy permissions | How-to | High | relations-api | Feature exists but no user guide |
| 3 | ClientBuilder.withTimeout() | API Reference | High | kessel-sdk-go | Method available but not documented |
| 4 | CDC consumer lag metric | Operational | Medium | inventory-api | Metric exported but not in monitoring guide |
...
```

Ask the user which gaps to fill:
- All gaps?
- Critical and High only?
- Specific gaps by number?
- Custom selection?

Wait for user selection before proceeding.

## Step 7: Fill Selected Gaps

For each selected gap, generate appropriate documentation:

### For API Reference Gaps

1. **Determine location**: 
   - If updating existing file, use that
   - If new, create in `src/content/docs/contributing/client-api/` for SDK
   - Or in `src/content/docs/building-with-kessel/reference/` for API reference

2. **Extract information** from source code:
   - Method signature
   - Parameters and types
   - Return types
   - Comments/docstrings
   - Example usage from tests

3. **Generate content**:
   - Clear description (from source comments)
   - Parameter documentation table
   - Return value documentation
   - Code example (from test or synthesized)
   - Error responses

4. **Format for doc system**:
   - Add proper frontmatter (title, description, sidebar.order)
   - Use CodeExamples component if multi-language
   - Add to client-package frontmatter if SDK documentation

### For How-to Guide Gaps

1. **Understand the feature** by reading:
   - Source code implementation
   - Related tests
   - README or comments
   - Related issues/PRs

2. **Create how-to structure**:
   - Title: "How to [accomplish task]"
   - Prerequisites section
   - Step-by-step instructions
   - Code examples
   - Common pitfalls/troubleshooting
   - Related docs links

3. **Place in correct location**:
   - `src/content/docs/building-with-kessel/how-to/`
   - Appropriate sidebar.order
   - .mdx format for components

### For Configuration Reference Gaps

1. **Extract config details**:
   - Parameter name
   - Type and default value
   - Description (from comments)
   - Valid values/range
   - Example usage

2. **Create or update reference**:
   - Table format for config options
   - Group by category
   - Include environment variable names
   - Link to related operational guides

3. **Place appropriately**:
   - Configuration reference page
   - Or operational documentation section

### For Conceptual Gaps

Conceptual gaps require deep source code analysis to understand system behavior and design decisions.

1. **Analyze implementation deeply**:
   - Use an Explore agent (Opus model) to deeply analyze the relevant source repositories
   - Understand the technical implementation (e.g., CDC pipeline flow, consistency mechanisms)
   - Identify architectural patterns (e.g., outbox pattern, circuit breakers)
   - Extract performance characteristics (latency numbers, throughput)
   - Find design decisions and trade-offs in code comments, ADRs, or implementation details

2. **Structure as Diataxis "Explanation"**:
   - Title: Conceptual topic (e.g., "Consistency model", "Event processing")
   - Introduction: Why this concept exists and why it matters
   - Main sections: How it works internally (with diagrams)
   - Comparisons: Different modes/strategies with trade-offs
   - Best practices: When to use what
   - Limitations: Constraints and edge cases
   - Next steps: Links to related docs

3. **Generate comprehensive content**:
   - Write 200-400 lines of explanatory content
   - Include Mermaid diagrams for flows/architecture
   - Add comparison tables for modes/strategies
   - Use Aside components for important notes
   - Include LinkCards to related documentation
   - Verify all technical claims against source code

4. **Review for accuracy**:
   - Launch a review agent (Sonnet model) to verify:
     - All technical claims match source code implementation
     - Performance numbers are accurate
     - Terminology is consistent with existing docs
     - No contradictions with architecture or other concept docs
   - Apply corrections from review before presenting to user

5. **Place in correct location**:
   - `src/content/docs/building-with-kessel/concepts/` for core concepts
   - `src/content/docs/running-kessel/` for operational concepts
   - Appropriate sidebar.order (check existing order values)
   - .mdx format for components

### For Code Example Gaps

1. **Extract from tests**:
   - Find integration test or unit test
   - Extract the relevant code
   - Simplify for documentation (remove test assertions)

2. **Create multi-language examples** if applicable:
   - Use existing examples as template
   - Add region markers
   - Follow language-specific idioms

3. **Integrate with CodeExamples component**:
   - Create in `src/examples/[topic]/`
   - Add region markers
   - Reference from documentation

## Step 8: Review Generated Documentation with Agent

For each piece of generated documentation, launch a review agent in the background using the Sonnet model. Each review agent must:

1. **Read the generated content** and the source files it was based on

2. **Verify technical accuracy**:
   - Check every claim against the actual source code using Grep and Glob
   - Verify file paths, class names, function names, configuration options exist
   - For architecture/flow descriptions, trace through source to confirm accuracy
   - Flag any claim that cannot be confirmed in the source

3. **Validate code examples** (if present):
   - Check syntax is valid for the language
   - Verify API signatures match source protobuf/code
   - Ensure examples are complete and runnable
   - Check region markers are properly placed

4. **Check consistency with existing documentation**:
   - Read related documentation files
   - Ensure terminology is consistent
   - Check for contradictions with existing content
   - Verify cross-references and links are valid

5. **Verify AGENTS.md conventions**:
   - Frontmatter structure is correct (title, description, sidebar.order)
   - File location follows repository structure
   - Markdown/MDX syntax is valid
   - Astro components are used correctly (Aside, CodeExamples, etc.)

6. **Return corrections and suggestions** as its result:
   - List of technical inaccuracies found with corrections
   - Missing or incomplete sections
   - Any other issues discovered

The review agent must NOT rewrite the entire document — it should only identify specific issues and provide targeted corrections.

Once all review agents complete, apply their corrections to the generated documentation.

## Step 8a: Diataxis Compliance Review

After applying technical review corrections, launch a dedicated Diataxis review agent using the Sonnet model for ALL generated documentation (regardless of type). This agent must:

1. **Understand the Diataxis framework**:
   - Read the Diataxis documentation at https://diataxis.fr/ to understand the four quadrants
   - Understand that documentation serves different purposes for different audiences
   - Know the key distinctions between tutorials, how-to guides, explanations, and reference

2. **Identify the intended document type** from location and frontmatter:
   - Files in `building-with-kessel/how-to/` should be **how-to guides**
   - Files in `building-with-kessel/concepts/` should be **explanations**
   - Files in `building-with-kessel/reference/` or `contributing/client-api/` should be **reference**
   - Files in `start-here/getting-started/` should be **tutorials**

3. **Verify the document follows its type's principles**:

   **For How-To Guides** (task-oriented):
   - ✅ Starts with a clear goal ("How to protect an endpoint", "How to report resources")
   - ✅ Provides step-by-step instructions
   - ✅ Focuses on practical tasks and outcomes
   - ✅ Assumes reader knows WHY they need this
   - ❌ Does NOT explain concepts in depth
   - ❌ Does NOT try to teach from scratch
   - ❌ Does NOT include exhaustive parameter lists (link to reference instead)

   **For Explanations/Concepts** (understanding-oriented):
   - ✅ Explains WHY and HOW things work
   - ✅ Provides context and background
   - ✅ Discusses alternatives, trade-offs, design decisions
   - ✅ Uses diagrams to clarify understanding
   - ❌ Does NOT tell the reader what to do
   - ❌ Does NOT include step-by-step instructions
   - ❌ Does NOT assume immediate application

   **For Reference** (information-oriented):
   - ✅ Accurate, complete, and up-to-date
   - ✅ Structured consistently (e.g., all methods documented the same way)
   - ✅ Covers all parameters, return values, errors
   - ✅ Includes examples of usage
   - ❌ Does NOT explain concepts (link to explanations)
   - ❌ Does NOT walk through tasks (link to how-tos)
   - ❌ Minimal narrative - focus on facts

   **For Tutorials** (learning-oriented):
   - ✅ Learning by doing - hands-on from the start
   - ✅ Provides a safe, successful learning experience
   - ✅ Teaches through concrete steps toward a meaningful result
   - ✅ Explains what's happening as you go
   - ❌ Does NOT assume prior knowledge
   - ❌ Does NOT skip steps or assume "obvious" things
   - ❌ Does NOT branch into alternative approaches

4. **Check for common Diataxis violations**:

   **Mixed types in one document**:
   - How-to that spends too much time explaining concepts → split into how-to + separate concept doc
   - Explanation that includes step-by-step instructions → split into explanation + separate how-to
   - Reference that tries to teach → keep reference factual, link to tutorial/how-to
   
   **Wrong location for document type**:
   - Task-oriented content in `concepts/` → move to `how-to/`
   - Conceptual explanation in `how-to/` → move to `concepts/`
   - Reference material scattered in how-tos → consolidate in `reference/`

   **Tone and language issues**:
   - How-to using "this section explains..." instead of "do this..."
   - Explanation using "you should..." instead of "the system does..."
   - Reference using "we recommend..." instead of stating facts

5. **Analyze cross-document structure**:
   - Check if how-to guides properly link to concept explanations
   - Check if reference docs link to how-to guides showing usage
   - Verify no duplication between how-to and concepts (same info in both)
   - Ensure clear separation of concerns

6. **Return detailed Diataxis review** as its result:
   - Document type classification (what it claims vs what it actually is)
   - List of Diataxis violations with specific examples and line numbers
   - Recommendations for fixes:
     - Content to remove (wrong type for this doc)
     - Content to rewrite (change tone/approach)
     - Content to move (should be in different doc type)
     - Missing links to other doc types
   - Suggested document splits if content mixes types
   - Overall assessment: "Compliant", "Minor issues", "Major revision needed"

7. **Format the review clearly**:
   ```markdown
   ## Diataxis Review: [filename]
   
   **Intended Type**: How-To Guide
   **Actual Type**: Mixed (How-To + Explanation)
   **Assessment**: Minor issues
   
   **Violations Found**:
   1. Lines 45-67: Explanation of consistency model belongs in concepts/consistency.mdx
   2. Lines 120-135: Using "This explains..." instead of "To do X, follow these steps..."
   
   **Recommendations**:
   - Move lines 45-67 to concepts/consistency.mdx or link to existing concept doc
   - Rewrite lines 120-135 to be task-focused: "Configure consistency mode by..."
   - Add link to concepts/consistency.mdx in prerequisites section
   ```

The Diataxis review agent must NOT rewrite content — it should identify issues and suggest fixes that the main skill agent can apply.

Once the Diataxis review completes, apply its recommendations to the generated documentation before presenting to the user.

## Step 9: Present for User Review

Present the reviewed and corrected documentation to the user. Show:
- File path where it will be created/updated
- Full content (after technical and Diataxis review corrections applied)
- How it addresses the gap
- Summary of technical review corrections made (if any)
- Summary of Diataxis compliance review and corrections made (if any)
- Overall Diataxis compliance assessment for each document

Ask for approval before writing files.

## Step 10: Write Documentation Files

Once approved, for each piece of documentation:

1. **Create directory if needed**:
   ```bash
   mkdir -p src/content/docs/path/to/
   ```

2. **Write or update file**:
   - If updating existing, preserve structure and add new content
   - If creating new, use full template with frontmatter

3. **Update related files if needed**:
   - Add to navigation if new section
   - Update cross-references in related docs
   - Add to index pages if applicable

4. **Validate build**:
   - Suggest running `npm run build` to verify
   - Check for TypeScript errors
   - Verify no broken links

## Step 11: Summary and Next Steps

Present a summary of what was accomplished:

```markdown
## Documentation Updates Complete

**Gaps Filled**: 5

**Files Created**:
- src/content/docs/contributing/client-api/new-method.mdx
- src/content/docs/building-with-kessel/how-to/workspace-hierarchy.mdx

**Files Updated**:
- src/content/docs/contributing/client-api/inventory-v1beta2.mdx (added 3 methods)

**Remaining Gaps**: 10 (7 Medium, 3 Low priority)

**Next Steps**:
1. Run `npm run build` to verify the documentation builds
2. Review the generated content
3. Run this skill again to address remaining gaps
4. Consider running `/agent-readiness` if documentation conventions have changed
```

Ask if the user wants to:
- Address more gaps now
- Review and edit the generated docs
- Create a commit/PR with the changes
- Exit and review manually

## Rules and Best Practices

1. **Always verify source access** before attempting to analyze repositories
2. **Never make assumptions** about API behavior—read the actual source code
3. **Extract real examples** from test code when available—don't synthesize unless necessary
4. **Follow existing patterns** in the documentation for consistency
5. **Strictly follow Diataxis**—each document must serve ONE purpose (how-to, explanation, reference, or tutorial)
6. **One doc type per file**—don't mix how-to with explanation; split into separate docs if needed
7. **Link between doc types**—how-tos link to concepts, concepts link to reference, reference links to how-tos
8. **Be specific in gap descriptions**—include exact method names, file paths, line numbers
9. **Validate before writing**—show content to user for approval
10. **Use AskUserQuestion** for all decisions—never ask in plain text
11. **Adapt to project structure**—detect Astro/Starlight vs other doc systems
12. **Prioritize user needs**—critical gaps (core features) before nice-to-haves
13. **Run dual reviews**—technical accuracy first, then Diataxis compliance; both must pass

## Notes

- This skill is designed to be run iteratively—you may not fill all gaps in one session
- Source repositories must be accessible (either locally or via git clone)
- For protected/private repositories, ensure proper authentication is set up
- The skill can adapt to different documentation systems (Astro, Docusaurus, MkDocs) by detecting frontmatter patterns
- Generated documentation undergoes two-stage review: technical accuracy, then Diataxis compliance
- The Diataxis review agent ensures documentation follows the framework strictly (see https://diataxis.fr/)
- Generated documentation should always be reviewed by humans before committing—AI can miss context or make errors
- Diataxis compliance is NOT optional—documents that mix types must be split or rewritten
