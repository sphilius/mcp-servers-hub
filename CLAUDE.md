# CLAUDE.md - AI Assistant Guide for MCP Servers Hub

**Repository:** sphilius/mcp-servers-hub
**Purpose:** Guidance for AI assistants (Claude, GPT, etc.) working with this repository
**Last Updated:** 2025-11-17

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Concepts](#key-concepts)
4. [Development Workflows](#development-workflows)
5. [Important Conventions](#important-conventions)
6. [Common Tasks](#common-tasks)
7. [Data Format Specifications](#data-format-specifications)
8. [Automation Details](#automation-details)
9. [Quality Standards](#quality-standards)
10. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### What This Repository Is

**MCP Servers Hub** is a **data-only repository** containing a comprehensive catalog of Model Context Protocol (MCP) servers. It is **NOT** a traditional software project with source code.

**Key Characteristics:**
- 📊 **Type:** Data catalog/directory
- 🤖 **Maintenance:** Automated (GitHub Actions)
- 📝 **Format:** Single Markdown file (README.md)
- 🌐 **Frontend:** Separate website (https://mcp-servers-hub-website.pages.dev)
- 👥 **Community:** Reddit (r/mcp) + Discord

### What This Repository Is NOT

- ❌ Not an application with source code
- ❌ Not a package or library
- ❌ Not meant for manual editing of the catalog
- ❌ Not a traditional development project
- ❌ Not where the automation code lives

### Critical Understanding

**When working with this repository, understand:**
1. The README.md is **auto-generated** - manual edits will be overwritten
2. The automation system is **external** - you won't find it here
3. Your contributions should focus on **documentation and tooling**, not the catalog itself
4. The catalog contains **4,778 servers** - it's massive and will grow

---

## Codebase Structure

### Current File Structure

```
mcp-servers-hub/
├── .git/                    # Git version control
├── README.md                # The entire catalog (4,778 lines, 1.3MB)
├── UPDATES.md               # Repository status report (NEW)
└── CLAUDE.md                # This file - AI assistant guidance (NEW)
```

### File Descriptions

#### README.md
- **Purpose:** Main catalog of all MCP servers
- **Size:** ~1.3MB, 4,778 lines
- **Format:** Markdown with table structure
- **Update:** Automated (do not manually edit)
- **Structure:**
  ```markdown
  # MCP Servers Hub

  [Introduction]

  ## What is MCP?
  [Explanation]

  ## MCP Servers
  | MCP Server | Description | Stars | Last Updated |
  |------------|-------------|-------|--------------|
  | [Name] | [Desc] | ⭐ count | timestamp |
  ```

#### UPDATES.md (New)
- **Purpose:** Repository status and progress tracking
- **Audience:** Developers, maintainers, AI assistants
- **Update:** Manual (when significant changes occur)
- **Contents:** Purpose, progress, issues, roadmap

#### CLAUDE.md (This File)
- **Purpose:** AI assistant onboarding and guidance
- **Audience:** Claude, GPT, and other AI assistants
- **Update:** When conventions or structure change
- **Contents:** How to work effectively with this repo

---

## Key Concepts

### Model Context Protocol (MCP)

**Definition:** An open protocol enabling seamless integration between LLM applications and external data sources/tools.

**Purpose:**
- Connect LLMs with real-world context
- Standardize tool integration
- Enable AI-powered workflows

**Use Cases:**
- AI-powered IDEs
- Enhanced chat interfaces
- Custom AI workflows
- Data integration for LLMs

### MCP Server

**What it is:**
- A service implementing the MCP protocol
- Provides specific capabilities to LLMs
- Can access external systems, APIs, databases, etc.

**Examples in this catalog:**
- GitHub integration servers
- Database connection servers
- API bridges (Slack, Zoom, etc.)
- Specialized tools (3D printing, music production)

### This Repository's Role

**Position in Ecosystem:**
```
MCP Servers (thousands)
    ↓ (discovered by automation)
This Repository (catalog)
    ↓ (synced to)
Website (user interface)
    ↓ (used by)
Developers/Users (discovery)
```

---

## Development Workflows

### Workflow 1: Adding Documentation

**When:** Creating new documentation files (like this one)

**Steps:**
1. Create documentation in repository root or `/docs` folder
2. Use Markdown format
3. Follow naming conventions (UPPERCASE.md for major docs)
4. Update this CLAUDE.md if adding new conventions
5. Commit with clear message
6. Push to feature branch (must start with `claude/`)

**Example:**
```bash
# Create new documentation
# (Use Write tool for new files)

# Commit changes
git add NEWFILE.md
git commit -m "docs: Add NEWFILE.md documentation"

# Push to feature branch (name must match session ID)
git push -u origin claude/document-repo-status-019qoy14P8k9ivWwMniEh8wr
```

### Workflow 2: Analyzing the Catalog

**When:** Need to understand catalog contents or extract insights

**Steps:**
1. Read README.md strategically (it's 4,778 lines!)
   - Use offset/limit parameters
   - Sample different sections
   - Don't read entire file at once
2. Extract patterns using grep/search
3. Generate statistics or reports
4. Document findings in UPDATES.md or separate report

**Example:**
```bash
# Count servers in specific category
grep -i "blockchain" README.md | wc -l

# Find highly starred servers
grep "⭐ [5-9][0-9][0-9]" README.md
```

### Workflow 3: Researching MCP Servers

**When:** User asks about specific MCP server functionality

**Steps:**
1. Search README.md for server name
2. Extract GitHub link
3. Visit repository for detailed info (if needed)
4. Provide comprehensive answer with citation

**Example Pattern:**
```markdown
The **Ableton MCP** server enables control of Ableton Live music
production software. It's located at https://github.com/ahujasid/ableton-mcp
and has ⭐ 1560 stars as of the last update.

Key features include:
- Track creation
- MIDI editing
- Playback control
- Instrument loading
```

### Workflow 4: Updating Repository Status

**When:** Significant changes or quarterly reviews

**Steps:**
1. Read current UPDATES.md
2. Assess what's changed
3. Update relevant sections
4. Maintain existing structure
5. Update "Last Updated" timestamp
6. Commit and push

---

## Important Conventions

### File Naming

- **Documentation:** UPPERCASE.md (README.md, UPDATES.md, CLAUDE.md)
- **Scripts:** lowercase-with-dashes.sh (if any are added)
- **Data:** lowercase.json, lowercase.yaml (if structured data added)

### Branch Naming

**Feature branches MUST:**
- Start with `claude/`
- End with matching session ID
- Format: `claude/description-{sessionID}`

**Example:**
```
claude/document-repo-status-019qoy14P8k9ivWwMniEh8wr
```

### Commit Messages

Follow conventional commits:

```
type(scope): Brief description

Extended description if needed.
```

**Types:**
- `docs`: Documentation changes
- `feat`: New features (rare for this repo)
- `fix`: Bug fixes
- `chore`: Maintenance tasks
- `refactor`: Code reorganization

**Examples:**
```
docs: Add CLAUDE.md for AI assistant guidance
docs(updates): Update repository status for Q4 2025
chore: Update .gitignore for temp files
```

### Markdown Formatting

**Headers:**
- Use ATX-style headers (`#`, `##`, `###`)
- No header level skipping
- Blank line before and after headers

**Lists:**
- Use `-` for unordered lists
- Use `1.` for ordered lists (auto-numbering)
- Indent nested lists with 2 spaces

**Code:**
- Inline code: `` `code` ``
- Code blocks: ````markdown` with language
- Shell commands: Use `bash` or `sh` language tag

**Links:**
- Use inline links: `[Text](URL)`
- No reference-style links (for consistency)

### Documentation Standards

**Every documentation file should have:**
1. Title header
2. Metadata section (purpose, date, etc.)
3. Table of contents (for long documents)
4. Clear section headers
5. Last updated date

**Tone:**
- Professional but approachable
- Clear and concise
- Example-driven
- Assume technical audience

---

## Common Tasks

### Task 1: Find a Specific MCP Server

**Goal:** Locate information about a specific server

**Method:**
```bash
# Search by name
grep -i "server-name" README.md

# Search by author
grep "author-name" README.md

# Search by keyword in description
grep -i "keyword" README.md
```

**AI Assistant Approach:**
- Use Grep tool with pattern
- Extract full table row
- Parse and present information cleanly
- Include GitHub link

### Task 2: Count Servers by Category

**Goal:** Determine how many servers relate to a topic

**Method:**
```bash
# Count blockchain servers
grep -i "blockchain\|crypto\|bitcoin\|ethereum" README.md | wc -l

# Count database servers
grep -i "database\|sql\|postgres\|mysql" README.md | wc -l
```

**AI Assistant Approach:**
- Use Grep to find matches
- Count results
- Provide breakdown by subtypes if relevant
- Consider overlap (servers may fit multiple categories)

### Task 3: Identify Trending Servers

**Goal:** Find most popular or recently updated servers

**Method:**
```bash
# High star counts (1000+)
grep "⭐ [1-9][0-9][0-9][0-9]" README.md

# Very recent updates (May 2025)
grep "2025-05-" README.md
```

**AI Assistant Approach:**
- Extract star counts from table
- Sort by stars or dates
- Present top N results
- Include links and descriptions

### Task 4: Generate Category Report

**Goal:** Create overview of servers in a specific domain

**Method:**
1. Search for category keywords
2. Extract all matches
3. Format as organized list
4. Include statistics
5. Save to separate report file

**AI Assistant Approach:**
```markdown
# Healthcare MCP Servers Report

**Generated:** 2025-11-17
**Total Servers:** 15

## Servers

1. **Agentcare MCP** (⭐ 43)
   - Description: Healthcare tools for FHIR data
   - Link: https://github.com/kartha-ai/agentcare-mcp

[... continue for all matches ...]

## Statistics
- Average stars: 28
- Most recent update: 2025-05-13
- Primary use cases: EMR integration, FHIR data
```

### Task 5: Add Supporting Documentation

**Goal:** Create new documentation to help users/developers

**Method:**
1. Identify documentation need
2. Create new .md file
3. Follow formatting conventions
4. Link from README if appropriate
5. Update CLAUDE.md to mention it
6. Commit and push

**AI Assistant Approach:**
- Ask user for approval before creating files
- Use Write tool for new files
- Follow existing documentation patterns
- Keep consistent with repository style

---

## Data Format Specifications

### README.md Table Structure

**Column Definitions:**

| Column | Format | Description | Example |
|--------|--------|-------------|---------|
| MCP Server | `**[Name (@author)](<url>)**` | Server name with GitHub link | `**[Ableton Mcp (@ahujasid)](<https://github.com/ahujasid/ableton-mcp>)**` |
| Description | Plain text | Brief capability description | `Enables control of Ableton Live...` |
| Stars | `⭐ {number}` or `N/A` | GitHub star count | `⭐ 1560` |
| Last Updated | ISO 8601 timestamp or `N/A` | Last commit/update time | `2025-05-16T12:37:54Z` |

**Row Format:**
```markdown
| **[Name (@author)](<url>)** | Description text | ⭐ count | YYYY-MM-DDTHH:MM:SSZ |
```

**Parsing Pattern:**
```regex
\| \*\*\[(.*?) \(@(.*?)\)\]\(<(.*?)>\)\*\* \| (.*?) \| ⭐ (\d+|N/A) \| (.*?) \|
```

**Captured Groups:**
1. Server name
2. Author
3. GitHub URL
4. Description
5. Star count
6. Timestamp

### Expected Data Types

```typescript
interface MCPServer {
  name: string;              // Server name
  author: string;            // GitHub username
  url: string;               // GitHub repository URL
  description: string;       // Capability description
  stars: number | null;      // Star count (null if N/A)
  lastUpdated: string | null; // ISO 8601 timestamp (null if N/A)
}
```

### Sorting Order

**Current:** Alphabetical by server name (case-insensitive)
- "100ms Spl Token Sniper" comes before "1panel"
- Numbers sort before letters
- Case is ignored

**Note:** No category grouping currently exists

---

## Automation Details

### What We Know

**Update Mechanism:**
- **Actor:** `github-actions[bot]`
- **Email:** `actions@github.com`
- **Frequency:** Regular (appears daily)
- **Commit Message:** "Auto-update README.md with latest MCP server data"
- **Last Update:** 2025-05-16T14:23:53Z

**Update Pattern:**
```bash
# Recent commits all show:
git log --oneline | head -5
# 2891919 Auto-update README.md with latest MCP server data
# bdd5e0b Auto-update README.md with latest MCP server data
# 66f75ec Auto-update README.md with latest MCP server data
# 3915133 Auto-update README.md with latest MCP server data
# ecdd111 Auto-update README.md with latest MCP server data
```

### What We Don't Know

**Unknown Elements:**
- ❓ Source code location of automation
- ❓ Discovery mechanism (how new servers are found)
- ❓ Vetting process (quality control)
- ❓ Update triggers (time-based? event-based?)
- ❓ Data sources (just GitHub? other APIs?)
- ❓ Deduplication logic
- ❓ Removal criteria (when servers are delisted)

### Implications for AI Assistants

**DO:**
- ✅ Respect that README.md is auto-generated
- ✅ Advise users not to manually edit the catalog
- ✅ Focus contributions on documentation/tooling
- ✅ Acknowledge the automation is external

**DON'T:**
- ❌ Attempt to manually add servers to README.md
- ❌ Modify the table structure
- ❌ Promise that manual additions will persist
- ❌ Assume you can control update timing

### Working With Automation

**If users want to add a server:**
1. Check if it already exists (search README.md)
2. Explain the automation will likely discover it automatically
3. Suggest checking back in 24-48 hours
4. Direct to community Discord/Reddit for manual submission if urgent

**If users report issues with the catalog:**
1. Verify the issue (check current README.md)
2. Note it in UPDATES.md if it's a systemic issue
3. Suggest reporting in community channels
4. Document in GitHub Issues if appropriate

---

## Quality Standards

### Documentation Quality

**All documentation should be:**
- ✅ **Clear:** No jargon without explanation
- ✅ **Complete:** All sections filled out
- ✅ **Correct:** Factually accurate
- ✅ **Consistent:** Follows established patterns
- ✅ **Current:** Up-to-date information

**Specific Standards:**
- Spell-check before committing
- No broken links
- Code examples that work
- Proper Markdown formatting
- Clear section hierarchy

### Code Quality (If Scripts Added)

**If automation scripts are added to this repo:**
- Use shellcheck for shell scripts
- Use ESLint/Prettier for JavaScript
- Include error handling
- Add comments for complex logic
- Provide usage examples

### Data Quality (Catalog Insights)

**When analyzing the catalog:**
- Verify information against source repositories
- Note when data might be stale
- Cross-reference multiple sources
- Flag obvious errors or anomalies

---

## Troubleshooting

### Common Issues

#### Issue 1: Cannot Push to Branch

**Symptom:**
```
remote: Permission denied
fatal: unable to access '...': HTTP 403
```

**Cause:** Branch name doesn't match required format

**Solution:**
```bash
# Branch MUST start with 'claude/' and end with session ID
# Correct format:
git checkout -b claude/description-019qoy14P8k9ivWwMniEh8wr

# Push with upstream tracking
git push -u origin claude/description-019qoy14P8k9ivWwMniEh8wr
```

#### Issue 2: README.md Too Large to Read

**Symptom:** Memory/token limit issues when reading README.md

**Solution:**
```python
# Use offset and limit parameters
# Read first 100 lines:
Read(file_path="/home/user/mcp-servers-hub/README.md", offset=1, limit=100)

# Read middle section:
Read(file_path="/home/user/mcp-servers-hub/README.md", offset=2000, limit=100)

# Use Grep instead for searches:
Grep(pattern="search-term", path="/home/user/mcp-servers-hub/README.md")
```

#### Issue 3: Finding Specific Server Information

**Symptom:** Need details about one server among 4,778

**Solution:**
```bash
# Use precise grep
grep -i "exact-server-name" README.md

# Or search by author
grep "@username" README.md

# Get context lines
grep -A 0 -B 0 "server-name" README.md
```

#### Issue 4: Conflicting with Automation

**Symptom:** Manual edits to README.md being overwritten

**Solution:**
- Don't manually edit README.md
- All catalog changes come from automation
- Focus on separate documentation files
- Use UPDATES.md to track needed catalog changes

---

## Working Effectively as an AI Assistant

### Best Practices

#### 1. Understand the Repository Type

**Before starting work:**
- ✅ Recognize this is data-only, not code
- ✅ Know README.md is off-limits for manual edits
- ✅ Focus on documentation and analysis tasks
- ✅ Respect the automation system

#### 2. Search Strategically

**When searching the catalog:**
- Use Grep tool for keyword searches
- Read README.md in sections with offset/limit
- Generate focused reports rather than full reads
- Cache common queries if possible

#### 3. Provide Context

**When answering questions:**
- Cite line numbers from README.md
- Include direct links to GitHub repos
- Mention last updated timestamps
- Note if information might be stale

#### 4. Document Your Work

**When making changes:**
- Update UPDATES.md if relevant
- Update CLAUDE.md if adding conventions
- Write clear commit messages
- Keep documentation in sync

#### 5. Respect Boundaries

**What you can do:**
- ✅ Create documentation
- ✅ Analyze the catalog
- ✅ Generate reports
- ✅ Answer questions about servers
- ✅ Suggest improvements

**What you cannot do:**
- ❌ Modify the server catalog directly
- ❌ Change automation behavior
- ❌ Add servers manually (they won't persist)
- ❌ Alter the update schedule

### Helpful Patterns

#### Pattern 1: Server Lookup

```markdown
User: "Tell me about the Slack MCP server"

Assistant Response:
I found multiple Slack-related MCP servers in the catalog:

1. **Slack MCP Server** by @abhiz123
   - ⭐ 45 stars
   - Description: Integrates with Slack API for message sending,
     channel management, and user operations
   - Repository: https://github.com/abhiz123/slack-mcp-server
   - Last Updated: 2025-05-14

2. **Slack Bot MCP** by @another-author
   [... additional servers ...]

Which one interests you most?
```

#### Pattern 2: Category Analysis

```markdown
User: "What blockchain servers are available?"

Assistant Response:
I found approximately 85 blockchain-related MCP servers.
Here are the top ones by popularity:

**Top Blockchain MCP Servers:**
1. Solana Agent Kit (⭐ 1,492)
2. Ethereum Node Connector (⭐ 856)
[... continue ...]

**Breakdown by Platform:**
- Solana: 23 servers
- Ethereum: 31 servers
- Bitcoin/Lightning: 12 servers
- Multi-chain: 19 servers

Would you like details on any specific category?
```

#### Pattern 3: Trend Analysis

```markdown
User: "What's new in the MCP ecosystem?"

Assistant Response:
Based on recent updates to the catalog:

**Recently Updated (Last 7 Days):**
- 143 servers updated in the past week
- Most active categories: Development Tools, Cloud Services

**New High-Star Servers:**
- Several servers crossed 100+ stars recently
- Growing interest in AI/ML integration servers

**Emerging Categories:**
- Healthcare/FHIR integrations gaining traction
- Music production tools (Ableton) very popular
- Blockchain trading automation expanding

See UPDATES.md for detailed ecosystem analysis.
```

---

## Advanced Topics

### Generating Structured Data

**Goal:** Create JSON/YAML from README.md

**Approach:**
1. Read README.md in chunks
2. Parse table rows with regex
3. Build structured objects
4. Export to JSON/YAML
5. Save as separate file

**Example Script Concept:**
```python
# Pseudocode for conversion
def parse_readme_to_json():
    servers = []
    for line in readme_lines:
        if match := parse_table_row(line):
            servers.append({
                'name': match.group(1),
                'author': match.group(2),
                'url': match.group(3),
                'description': match.group(4),
                'stars': int(match.group(5)) if match.group(5) != 'N/A' else None,
                'lastUpdated': match.group(6) if match.group(6) != 'N/A' else None
            })
    return servers
```

### Building Analytics

**Goal:** Generate insights from catalog data

**Metrics to Track:**
- Total server count over time
- Servers by category
- Average stars per category
- Update frequency patterns
- Growth rate of ecosystem

**Storage:**
- Can create `/analytics` folder
- Store monthly snapshots
- Generate trend reports
- Create visualizations (if adding charts)

### Creating Tools

**Goal:** Build utilities for working with catalog

**Potential Tools:**
- CLI search tool
- API wrapper
- Category tagger
- Duplicate detector
- Link checker

**Implementation:**
- Create `/tools` directory
- Use Python/JavaScript/Bash
- Document usage in each tool
- Reference from main README if useful

---

## Quick Reference

### Essential Commands

```bash
# Search catalog
grep -i "keyword" README.md

# Count matches
grep -i "keyword" README.md | wc -l

# Find high-star servers
grep "⭐ [5-9][0-9][0-9]" README.md

# Check git status
git status

# Create feature branch
git checkout -b claude/description-{sessionID}

# Commit changes
git add .
git commit -m "type: description"

# Push to feature branch
git push -u origin claude/branch-name
```

### Essential Files

| File | Purpose | Edit? |
|------|---------|-------|
| README.md | Server catalog | ❌ No (auto-generated) |
| UPDATES.md | Status report | ✅ Yes (manual updates) |
| CLAUDE.md | AI guidance | ✅ Yes (when needed) |

### Essential Links

- **Repository:** https://github.com/sphilius/mcp-servers-hub
- **Website:** https://mcp-servers-hub-website.pages.dev
- **Discord:** https://glama.ai/mcp/discord
- **Reddit:** r/mcp

### Essential Concepts

- **MCP:** Model Context Protocol
- **MCP Server:** Service implementing MCP for specific functionality
- **Auto-update:** Automated catalog maintenance (external system)
- **Feature Branch:** Must start with `claude/` and end with session ID

---

## Conclusion

### Key Takeaways for AI Assistants

1. **This is a data repository** - Focus on documentation and analysis, not code development

2. **README.md is sacred** - Auto-generated, don't manually edit the catalog

3. **Use tools strategically** - Grep for searches, Read with offset/limit for browsing

4. **Document everything** - Keep UPDATES.md and CLAUDE.md current

5. **Respect automation** - The system works, don't try to replace it

6. **Provide value** - Analysis, reports, documentation, and user support

### Success Metrics for AI Assistant Work

**You're doing well if:**
- ✅ Users can find servers quickly through your help
- ✅ Documentation is clear and helpful
- ✅ No manual edits to auto-generated content
- ✅ Reports and analysis provide genuine insights
- ✅ Contributions enhance the repository value

**Red flags:**
- ❌ Manually editing README.md
- ❌ Promising catalog changes you can't deliver
- ❌ Creating confusion about automation
- ❌ Adding files without clear purpose
- ❌ Ignoring existing conventions

### Getting Help

**If you're unsure:**
1. Read this CLAUDE.md thoroughly
2. Check UPDATES.md for current status
3. Search existing documentation
4. Make conservative choices
5. Ask the user for clarification
6. Document your decisions

### Continuous Improvement

**This document should evolve:**
- Update when conventions change
- Add new patterns as they emerge
- Remove outdated information
- Incorporate lessons learned
- Keep examples current

---

**Prepared by:** Claude (AI Assistant)
**For:** Future AI assistants working with this repository
**Philosophy:** Clear guidance enables better assistance
**Next Update:** When structure or conventions change significantly

---

*May your assistance be swift, your documentation clear, and your grep queries precise.* 🚀
