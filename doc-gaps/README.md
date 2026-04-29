# Documentation Gap Analysis Skill

A Claude Code skill that analyzes source code repositories to identify and fill documentation gaps.

## What It Does

This skill helps keep documentation in sync with rapidly evolving source code by:

1. **Discovering** source repositories referenced in your documentation (or reading from `docs/sources.yaml`)
2. **Verifying** repository state - checks branch, commit, and whether code is up-to-date with remote/upstream
3. **Analyzing** what's implemented in the source code (APIs, features, configs, architecture, etc.)
4. **Comparing** against existing documentation to find gaps
5. **Generating** missing documentation following Diataxis principles and project conventions
6. **Saving** repository configuration for future runs (optional)

## Use Cases

- **New project setup**: Bootstrap comprehensive documentation from existing code
- **After major releases**: Document new APIs and features added in recent versions
- **Regular maintenance**: Periodically check for undocumented features
- **Onboarding**: Ensure all features are documented for new team members
- **API versioning**: Document changes between API versions (e.g., v1beta1 to v1beta2)

## How to Use

### Basic Usage

```bash
/doc-gaps
```

The skill will guide you through:
1. Discovering source repositories
2. Analyzing code and docs
3. Presenting gaps in a prioritized table
4. Generating documentation for selected gaps

### With Arguments

```bash
/doc-gaps analyze inventory-api
```

Focus the analysis on a specific repository.

### Example Session

```
User: /doc-gaps

Claude:
Discovering source repositories...
Found:
- project-kessel/inventory-api (gRPC API)
- project-kessel/relations-api (gRPC API)
- project-kessel/kessel-sdk-go (SDK)
- project-kessel/kessel-sdk-python (SDK)

Should we analyze all of these? [Yes / Custom selection]

User: Yes

Claude:
Accessing repositories...
✓ inventory-api found at ../inventory-api
✓ relations-api found at ../relations-api
? kessel-sdk-go not found locally. Clone or provide path? [Clone / Provide path / Skip]

User: Skip

Claude:
Verifying repository state...

Repository: inventory-api (../inventory-api)
- Branch: main
- Commit: abc1234 "Update consistency model" (1 day ago)
- Status: Up to date with origin/main ✓
- Working dir: Clean

Repository: relations-api (../relations-api)
- Branch: develop (⚠️ not main)
- Commit: def5678 "Add fencing tokens" (3 days ago)
- Status: 2 commits behind origin/main

⚠️ relations-api is not on main branch. Update to latest main? [Yes / No]

User: Yes

Claude:
Updated relations-api to origin/main@ghi9012

Analyzing source code...
Analyzing current documentation...

Found 15 documentation gaps:

| # | Gap | Type | Severity | Description |
|---|-----|------|----------|-------------|
| 1 | Consistency model | Conceptual | Critical | Stub page needs full explanation |
| 2 | CheckForUpdate method | API Reference | Critical | New method in v1beta2 not documented |
| 3 | Workspace hierarchy | How-to | High | Feature exists but no user guide |
| 4 | CDC pipeline architecture | Conceptual | High | Pattern implemented but not explained |
| 5 | metadata.last_modified field | API Reference | High | New field not in reference docs |
...

Which gaps should I fill? [All / Critical+High / Custom]

User: Critical+High

Claude:
Generating documentation for 4 gaps...
[Shows generated content for review]

Approve? [Yes / Edit / Skip]

User: Yes

Claude:
✓ Created: src/content/docs/contributing/client-api/check-for-update.mdx
✓ Created: src/content/docs/building-with-kessel/how-to/workspace-hierarchy.mdx
✓ Updated: src/content/docs/contributing/client-api/inventory-v1beta2.mdx

Documentation updated! Run `npm run build` to verify.
```

## What the Skill Analyzes

### Source Code

**API Repositories** (protobuf/gRPC):
- Service definitions and RPC methods
- Message types and fields
- Enums and constants
- Comments and annotations

**SDK Repositories**:
- Public classes and functions
- Method signatures
- Configuration options
- Code examples from tests

**Service Repositories**:
- Configuration schemas
- Deployment manifests
- Monitoring metrics
- Environment variables

### Documentation

Scans `src/content/docs/` for:
- API method documentation
- SDK function documentation
- Configuration references
- How-to guides
- Conceptual explanations
- Code examples

## Gap Types Detected

| Type | Example | Severity Criteria |
|------|---------|-------------------|
| **API Reference** | Undocumented gRPC method | Critical if core feature, High if new |
| **How-to Guide** | Feature with no user guide | High if common use case |
| **Conceptual** | Stub concept page or missing explanation | Critical if core system behavior, High if stub |
| **Configuration** | Undocumented config option | Medium if optional, High if required |
| **Code Example** | API with no example | Medium (improves usability) |
| **Operational** | Monitoring metric not listed | Low to Medium |

### Conceptual Gap Detection (New!)

The skill can now detect and fill **conceptual gaps** - high-level explanations of how the system works:

- **Stub pages** - concept pages with only frontmatter (e.g., `concepts/consistency.mdx`)
- **Architecture patterns** - implemented patterns not explained (e.g., CDC pipeline, outbox pattern)
- **System behavior** - how components interact (e.g., eventual consistency, replication)
- **Design decisions** - why certain trade-offs were made

For conceptual gaps, the skill:
1. Deeply analyzes source code implementation
2. Understands architectural patterns and design decisions
3. Generates comprehensive explanation documents (200-400 lines)
4. Includes Mermaid diagrams, comparison tables, and performance characteristics
5. Reviews for technical accuracy before presenting

## Generated Documentation

The skill generates documentation following:

- **Diataxis framework**: Tutorials, how-tos, explanations, references
- **Project conventions**: From AGENTS.md and existing docs
- **Code examples**: Extracted from tests or synthesized
- **Proper structure**: Frontmatter, headings, code blocks, links

All generated documentation is automatically reviewed by an AI agent that:
- Verifies technical accuracy against source code
- Validates code examples and API signatures
- Checks consistency with existing documentation
- Ensures Diataxis compliance
- Validates frontmatter and structure

### Documentation Types

**API Reference**:
- Method signatures
- Parameter tables
- Return values
- Error responses
- Code examples

**How-to Guides**:
- Problem statement
- Prerequisites
- Step-by-step instructions
- Code examples
- Troubleshooting

**Configuration Reference**:
- Parameter tables
- Defaults and valid values
- Environment variable mappings
- Example configurations

## Repository Configuration

The skill can use a `docs/sources.yaml` file to remember which source repositories are relevant for documentation. This file speeds up future runs by skipping the discovery step.

Example `docs/sources.yaml`:

```yaml
# Documentation Sources
# This file lists source repositories relevant for documentation generation.
repositories:
  - name: inventory-api
    type: api
    github: https://github.com/project-kessel/inventory-api
    description: Kessel Inventory API
    technologies:
      - Go
      - gRPC
      - PostgreSQL

  - name: kessel-sdk-go
    type: sdk
    github: https://github.com/project-kessel/kessel-sdk-go
    description: Go SDK for Kessel
    technologies:
      - Go
```

The skill will:
- Read this file if it exists (documented in AGENTS.md for discoverability)
- Search for repositories in common locations (parent/grandparent directories)
- Ask the user for paths if repositories aren't found automatically
- Ask if you want to add/remove repositories
- Optionally save updates back to the file

This is especially useful for projects with multiple source repositories. The file lives in `docs/` alongside other AI agent guidelines.

## Repository State Verification

Before analyzing source code, the skill verifies each repository's state:

**Checks performed:**
- ✅ Current branch (warns if not on main/master)
- ✅ Current commit and age
- ✅ Fork status (detects if analyzing a fork vs canonical repo)
- ✅ Commits behind/ahead of remote
- ✅ Working directory status (clean vs uncommitted changes)

**Example output:**
```
Repository: inventory-api (../inventory-api)
- Branch: feature-new-api (⚠️ not main)
- Commit: abc1234 "Add new feature" (2 hours ago)
- Remote: origin → https://github.com/yourfork/inventory-api (⚠️ fork)
- Status: 5 commits behind upstream/main
- Working dir: Clean

⚠️ This repository may not reflect the latest production code

Options:
1. Update to latest main (Recommended)
2. Update to upstream main (for forks)
3. Continue with current state
4. Specify different branch/commit
```

**Why this matters:**
- Documentation generated from outdated code will be incorrect
- Forks may not reflect the canonical repository
- Feature branches may have experimental/unreleased code
- The skill can update repos automatically (with your permission)

**Generated documentation includes metadata** showing which commit was analyzed:
```markdown
<!-- Generated from source analysis:
     - inventory-api: main@abc1234 (2024-04-09)
     - relations-api: main@def5678 (2024-04-09)
-->
```

## Prerequisites

### Required

- Access to source repositories (local clones or ability to clone)
- Claude Code with skill support
- Documentation repository (this repo)

### Optional but Recommended

- `docs/sources.yaml` configuration file (skill can create it)
- `buf` CLI for protobuf analysis
- `git` for repository access
- Build tools (`npm`, `go`, `python`) to verify examples

## Limitations

- **Requires source access**: Cannot analyze private repos without authentication
- **Best effort analysis**: May miss complex patterns or unconventional code structures
- **Human review required**: Generated docs should always be reviewed before committing
- **Language support**: Best support for Go, Python, protobuf; limited for others
- **Comment quality**: Documentation quality depends on source code comments

## Configuration

The skill adapts to different project structures automatically:

- **Detects documentation system**: Astro/Starlight, Docusaurus, MkDocs, plain Markdown
- **Follows project conventions**: Reads AGENTS.md for guidelines
- **Respects existing patterns**: Matches frontmatter structure, file organization

## Tips for Best Results

1. **Keep source repos updated**: The skill analyzes current state, so ensure repos are up to date
2. **Provide good source comments**: Better comments = better generated docs
3. **Review before committing**: Always review AI-generated content
4. **Run iteratively**: Fill critical gaps first, then revisit for medium/low priority
5. **Maintain AGENTS.md**: Keep project conventions documented for consistency

## Future Enhancements

Potential improvements:
- CI/CD integration for automated gap detection
- Version diff analysis (compare v1beta1 vs v1beta2)
- Link validation and broken reference detection
- Changelog generation from git history
- Documentation coverage metrics
- Multi-repository documentation projects

## Troubleshooting

**"Repository not found"**:
- Ensure repository is cloned locally or provide correct path
- Check network access if cloning

**"No gaps found"**:
- Verify source repositories are accessible
- Check that documentation is not already complete
- Try analyzing specific repositories

**"Generated docs don't match project style"**:
- Update AGENTS.md with clearer conventions
- Review and edit generated content
- Provide feedback to improve future generations

**"Build fails after adding docs"**:
- Run `npm run build` to see specific errors
- Check frontmatter syntax (YAML)
- Verify file paths and references
- Ensure code examples are valid

## Contributing

To improve this skill:
1. Test it on different documentation projects
2. Report issues with gap detection accuracy
3. Suggest new gap types to detect
4. Share examples of well-generated vs problematic docs
5. Contribute to the skill definition (SKILL.md)

## License

Same as the kessel-docs repository.
