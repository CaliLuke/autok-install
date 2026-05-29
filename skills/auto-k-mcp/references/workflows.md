# Auto-K Workflow Skills

Use Auto-K as a graph-first product workflow. Documents and task briefings are views of the graph, not the source of truth.

Start every project or agent session with:

```text
read_content(uri="skills/autok-standard")
```

Auto-K Standard names the next skill to use. Load that skill from MCP instead of relying on older legacy workflows.

## Main Workflow

1. `grill-the-idea`: clarify a rough idea until the goal, actors, behavior, constraints, success signals, risks, and unknowns are clear.
2. `domain-mapper`: turn the approved idea brief into reusable domain concepts, personas, pains, goals, metrics, risks, and mitigations.
3. `behavior-builder`: create epics, user stories, acceptance criteria, and graph relations for product behavior.
4. `requirement-distiller`: extract atomic functional and non-functional requirements from stories, acceptance criteria, stakeholder limits, and edge cases.
5. `design-fragment-author`: create technical design fragments that bridge accepted behavior and requirements to implementation.
6. `agent-ready-task-planner`: create TDD-ready implementation tasks with linked context, done-when criteria, dependencies, and verification.

Do not skip forward unless the graph has enough prerequisite context. Run `graph_check` between phases.

## Quality Skills

Use these skills around the main workflow:

| Skill | Use |
| --- | --- |
| `gherkin-coach` | Tighten vague or untestable behavior into focused Gherkin scenarios. |
| `graph-completeness-audit` | Check graph coherence and coverage before moving phases. |
| `traceability-review` | Verify task-to-story-to-requirement traceability. |
| `task-spec-check` | Verify `get_task_spec` is complete enough for an implementation agent. |
| `tdd-loop` | Implement work through red, green, refactor from Auto-K task context. |
| `ask-one-question` | Resolve one blocking ambiguity before creating graph artifacts or code. |

## Useful Calls

```text
browse_content()
read_content(uri="skills/autok-standard")
read_content(uri="skills/gherkin-coach")
get_graph_summary()
search_graph(types=["user_story", "requirement", "design_fragment"], include_relations=true)
graph_check()
get_task_spec(task_id="TASK-...")
```
