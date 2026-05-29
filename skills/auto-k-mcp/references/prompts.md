# Auto-K MCP Prompts

Auto-K exposes backend-owned prompts through MCP. When the agent supports MCP prompts, call `prompts/list` and `prompts/get` instead of copying prompt text from this reference.

The canonical prompt catalog mirrors the Auto-K skill catalog surfaced by `browse_content()` and `read_content("skills/...")`.

## Prompt Catalog

| Prompt | Use |
| --- | --- |
| `autok-standard` | Start every Auto-K project or agent session and choose the next workflow skill. |
| `grill-the-idea` | Interview a rough idea until goals, actors, behavior, constraints, risks, and unknowns are clear. |
| `domain-mapper` | Formalize an approved idea brief into domain concepts, personas, pains, goals, metrics, risks, and mitigations. |
| `behavior-builder` | Turn domain language into epics, user stories, acceptance criteria, and graph relations. |
| `requirement-distiller` | Extract atomic functional and non-functional requirements from accepted behavior. |
| `design-fragment-author` | Turn accepted behavior and requirements into technical design fragments. |
| `agent-ready-task-planner` | Convert graph context and technical design into TDD-ready implementation tasks. |
| `graph-completeness-audit` | Verify graph coherence before approval, design, task planning, implementation, or documentation review. |
| `traceability-review` | Verify implementation work traces back to product intent. |
| `task-spec-check` | Check whether `get_task_spec` has enough context for test-first implementation. |
| `tdd-loop` | Implement Auto-K tasks through red, green, refactor. |
| `autok-to-code-sync` | Move accepted Auto-K artifacts into code, tests, or implementation tasks. |
| `code-to-autok-sync` | Inspect an existing codebase and propose graph updates for missing product knowledge. |
| `documentation-rot-scanner` | Find stale, contradicted, duplicated, or orphaned documentation. |
| `ask-one-question` | Ask one high-leverage question when ambiguity would create the wrong artifact, relation, task, test, or code change. |
| `gherkin-coach` | Turn vague behavior into focused Gherkin scenarios for Auto-K and TDD. |

## Prompt Workflow

Start with:

```text
prompts/get(name="autok-standard")
```

Then fetch the next prompt named by Auto-K Standard for the current phase. After using any prompt that mutates or plans graph content, run `graph_check`.
