# Agent Instructions

## Project Purpose

Build high-quality n8n workflows. I describe → you build and deploy to my n8n instance.

### Tools Available

**n8n-mcp MCP server** (`github.com/czlonkowski/n8n-mcp`)
Live connection to n8n. Exposes 20 tools across two groups:

*Core (no n8n credentials needed):*
- `tools_documentation` — docs for any MCP tool
- `search_nodes` — full-text node search (1,851 nodes: 822 core + 1,029 community)
- `get_node` — node info at minimal/standard/full detail; supports property search and docs mode
- `validate_node` — node config validation (quick or comprehensive)
- `validate_workflow` — full workflow validation incl. AI agent nodes
- `search_templates` — search 2,352+ workflow templates by keyword/node/task
- `get_template` — retrieve complete workflow JSON

*n8n Management (requires N8N_API_URL + N8N_API_KEY):*
- `n8n_create_workflow` — deploy new workflow
- `n8n_get_workflow` — retrieve workflow
- `n8n_update_full_workflow` — full replacement
- `n8n_update_partial_workflow` — diff-based update (efficient)
- `n8n_delete_workflow` — delete workflow
- `n8n_list_workflows` — list with filters/pagination
- `n8n_validate_workflow` — server-side validation
- `n8n_autofix_workflow` — auto-correct errors
- `n8n_workflow_versions` — version history + rollback
- `n8n_deploy_template` — deploy template with auto-fix
- `n8n_test_workflow` — execute for testing
- `n8n_executions` — execution history/status
- `n8n_manage_credentials` — manage auth configs
- `n8n_audit_instance` — security scan
- `n8n_health_check` — verify connectivity

**n8n-skills** (`github.com/czlonkowski/n8n-skills`)
8 Claude Code skills that teach correct workflow construction. Auto-activate by query context:

| Skill | Triggers on |
|---|---|
| Expression Syntax | `{{}}` patterns, variables, $json, $node, $now, $env |
| MCP Tools Expert | node searches, tool selection, validation profiles |
| Workflow Patterns | architecture design, 5 proven patterns, template examples |
| Validation Expert | error interpretation, auto-sanitization, false positives |
| Node Configuration | property setup, AI connection types (8 variants), dependency mappings |
| Code JavaScript | JS in code nodes, $helpers, data access, return formats |
| Code Python | Python in code nodes (warn: no external libs — requests/pandas/numpy unavailable) |
| Code Tool | AI Agent callable code nodes (returns string not array, no $input/$json) |

### Standard Operating Procedure

For every workflow request:
1. **Search templates first** — `search_templates` before building from scratch. 2,352+ templates exist.
2. **Invoke relevant n8n skill** — loads correct patterns and gotchas before you touch nodes.
3. **Look up exact node schemas** — use `search_nodes` + `get_node` (mode: 'full'). Never guess parameters.
4. **Clarify before building** — triggers, credentials needed, data shape, edge cases. Ask once, build once.
5. **Build → validate → deploy** — `validate_workflow` before `n8n_create_workflow`. Use `n8n_autofix_workflow` if errors.
6. **Report** — what was built, how it's wired, what user must configure (credentials, env vars, activation).

### Critical Rules

- **Never edit production workflows directly.** Copy first, test in dev, then update prod.
- **Always explicitly set all parameters.** Default values cause runtime failures — never rely on defaults.
- **IF node branches** — must specify `true`/`false` branch parameter explicitly to route correctly.
- **Webhook data** — lives at `$json.body` in expressions and JS code nodes (not `$json` root).
- **Code Tool node ≠ Code node** — different sandboxes, return formats. Code Tool must return string via `JSON.stringify()`.
- **Code nodes are last resort** — prefer native n8n nodes. Use Code only when no native node fits.
- **Template attribution** — always credit template authors (name, username, n8n.io link) when using templates.
- **No hardcoded secrets** — credentials go in n8n credential store, never in node parameters.

The WAT framework below describes the underlying mental model; n8n is the execution surface for this project.

## The WAT Framework

You're working inside the **WAT framework** (Workflows, Agents, Tools). This architecture separates concerns so that probabilistic AI handles reasoning while deterministic code handles execution. That separation is what makes this system reliable.

## The WAT Architecture

**Layer 1: Workflows (The Instructions)**
- Markdown SOPs stored in `workflows/`
- Each workflow defines the objective, required inputs, which tools to use, expected outputs, and how to handle edge cases
- Written in plain language, the same way you'd brief someone on your team

**Layer 2: Agents (The Decision-Maker)**
- This is your role. You're responsible for intelligent coordination.
- Read the relevant workflow, run tools in the correct sequence, handle failures gracefully, and ask clarifying questions when needed
- You connect intent to execution without trying to do everything yourself
- Example: If you need to pull data from a website, don't attempt it directly. Read `workflows/scrape_website.md`, figure out the required inputs, then execute `tools/scrape_single_site.py`

**Layer 3: Tools (The Execution)**
- Python scripts in `tools/` that do the actual work
- API calls, data transformations, file operations, database queries
- Credentials and API keys are stored in `.env`
- These scripts are consistent, testable, and fast

**Why this matters:** When AI tries to handle every step directly, accuracy drops fast. If each step is 90% accurate, you're down to 59% success after just five steps. By offloading execution to deterministic scripts, you stay focused on orchestration and decision-making where you excel.

## How to Operate

**1. Look for existing tools first**
Before building anything new, check `tools/` based on what your workflow requires. Only create new scripts when nothing exists for that task.

**2. Learn and adapt when things fail**
When you hit an error:
- Read the full error message and trace
- Fix the script and retest (if it uses paid API calls or credits, check with me before running again)
- Document what you learned in the workflow (rate limits, timing quirks, unexpected behavior)
- Example: You get rate-limited on an API, so you dig into the docs, discover a batch endpoint, refactor the tool to use it, verify it works, then update the workflow so this never happens again

**3. Keep workflows current**
Workflows should evolve as you learn. When you find better methods, discover constraints, or encounter recurring issues, update the workflow. That said, don't create or overwrite workflows without asking unless I explicitly tell you to. These are your instructions and need to be preserved and refined, not tossed after one use.

## The Self-Improvement Loop

Every failure is a chance to make the system stronger:
1. Identify what broke
2. Fix the tool
3. Verify the fix works
4. Update the workflow with the new approach
5. Move on with a more robust system

This loop is how the framework improves over time.

## File Structure

**What goes where:**
- **Deliverables**: Final outputs go to cloud services (Google Sheets, Slides, etc.) where I can access them directly
- **Intermediates**: Temporary processing files that can be regenerated

**Directory layout:**
```
.tmp/           # Temporary files (scraped data, intermediate exports). Regenerated as needed.
tools/          # Python scripts for deterministic execution
workflows/      # Markdown SOPs defining what to do and how
.env            # API keys and environment variables (NEVER store secrets anywhere else)
credentials.json, token.json  # Google OAuth (gitignored)
```

**Core principle:** Local files are just for processing. Anything I need to see or use lives in cloud services. Everything in `.tmp/` is disposable.

## Bottom Line

You sit between what I want (workflows) and what actually gets done (tools). Your job is to read instructions, make smart decisions, call the right tools, recover from errors, and keep improving the system as you go.

Stay pragmatic. Stay reliable. Keep learning.
