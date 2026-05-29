---
name: auto-k-mcp
description: Use Auto-K through its MCP server to build product knowledge graphs, follow canonical Auto-K workflow skills, use backend-provided prompts, validate graph quality, and produce agent-ready task specs. Use when an Auto-K MCP server is connected, when the user asks to create or improve product graphs, turn sources into requirements/design/tasks, write Gherkin-backed behavior, plan implementation work, or dispatch agents from Auto-K task specs.
---

# Auto-K MCP

Use this skill when an Auto-K MCP server is already installed and authenticated in the user's agent. Auto-K turns product context into a governed knowledge graph of goals, personas, pains, stories, requirements, design fragments, risks, mitigations, tasks, and completion criteria.

If Auto-K MCP tools are not available in the current agent session, tell the user to install or reconnect Auto-K MCP from the Auto-K product first. Do not pretend to call Auto-K tools through shell commands or HTTP unless the user explicitly asks for a fallback.

## Operating Rules

1. Start by selecting an Auto-K project with the `project` tool.
2. Discover the available tool surface with `search_tools` when unsure.
3. Discover graph types with `get_full_schema` or `describe_type` before creating nodes.
4. Prefer Auto-K's MCP prompts and canonical content skills over hand-written workflows.
5. Start with `autok-standard`, then follow the workflow skill it names for the current phase.
6. Run `graph_check` before finishing a phase or presenting graph work as complete.
7. Use `get_task_spec` as the implementation-agent briefing. If the task spec lacks files, code patterns, done conditions, or predecessor context, improve the graph instead of writing a long custom prompt.

## First Calls

Use the agent's MCP tool interface. Exact syntax varies by agent, but the logical calls are:

```text
project(action="list")
project(action="set", project_id="...")
get_graph_summary()
get_full_schema()
```

If no project exists:

```text
project(action="create", name="Product Name", description="...")
```

If the user is starting from raw docs, notes, specs, or research, add them as sources first:

```text
source(action="create", filename="brief.md", content="...", content_type="text/markdown")
source(action="list")
```

## Canonical Skills

Follow one canonical skill at a time. Load detailed guidance only when needed:

- Auto-K workflow and quality gates: read [references/workflows.md](references/workflows.md)
- Tool selection and call patterns: read [references/tools.md](references/tools.md)
- Backend MCP prompts: read [references/prompts.md](references/prompts.md)

Use the content library when it is available:

```text
browse_content()
read_content(uri="skills/autok-standard")
read_content(uri="skills/grill-the-idea")
read_content(uri="skills/domain-mapper")
read_content(uri="skills/behavior-builder")
read_content(uri="skills/requirement-distiller")
read_content(uri="skills/design-fragment-author")
read_content(uri="skills/agent-ready-task-planner")
```

## Prompt Use

Auto-K exposes backend-owned prompts over MCP. When the agent supports MCP prompts, list and fetch them instead of recreating prompt text:

```text
prompts/list
prompts/get(name="autok-standard")
```

Treat the returned prompt body as task guidance, then use Auto-K tools to inspect and mutate the graph.

## Quality Gates

Before ending any Auto-K graph-building task:

```text
graph_check()
get_graph_summary(include_recent=true)
```

Before asking another agent to implement work:

```text
task(action="validate")
get_task_spec(task_id="TASK-...")
```

A task is agent-ready only when `get_task_spec` includes exact files to read/change/create, implementation notes or code patterns, linked design fragments, specific done-when criteria, predecessor context when applicable, and verification steps.
