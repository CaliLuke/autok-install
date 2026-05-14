# Auto-K Workflows

Use Auto-K as a graph-first product workflow. Documents and task briefings are views of the graph, not the source of truth.

## Pipeline

1. PRD generation: capture goals, personas, pains, stories, requirements, risks, and mitigations.
2. Technical design: create design fragments that bridge stories and requirements to implementation.
3. Project planning: create tasks, done-when criteria, milestones, and task dependencies.

Do not skip forward unless the graph has enough prerequisite context. Run `graph_check` between phases.

## PRD Generation

Use when starting from stakeholder notes, raw product context, research, or an empty project.

Recommended order:

1. Create project goals and metrics.
2. Create personas.
3. Create pains and user goals.
4. Create epics.
5. Create user stories.
6. Create acceptance criteria.
7. Create requirements.
8. Create risks and mitigations.

Core relations:

| From | Relation | To |
| --- | --- | --- |
| persona | suffers | pain |
| persona | aspiration | user_goal |
| persona | acts | user_story |
| epic | story_grouping | user_story |
| user_story | verifies | acceptance |
| user_story | satisfies | requirement |
| risk | threatens | project_goal or epic |
| mitigation | mitigates | risk |

Useful calls:

```text
get_graph_summary()
search_graph(types=["persona", "project_goal", "pain"], include_relations=true)
create_nodes(nodes=[...])
connect_nodes(action="upsert", edges=[...])
graph_check()
```

## Technical Design

Use after user stories and requirements exist.

First inspect:

```text
graph_check()
search_graph(types=["user_story", "requirement"], include_relations=true)
list_fragment_by_type()
```

Create design fragments for schema, API, screen, component, behavior, business logic, integration, infrastructure, security, and architecture concerns as needed. Link each design fragment to the stories and requirements it realizes.

Useful call:

```text
create_design_fragment(...)
```

## Project Planning

Use after design fragments exist.

Tasks must be small enough for an implementation agent and rich enough that `get_task_spec` is the full briefing.

For each task include:

- Goal and context
- Exact files to read, modify, or create
- Concrete implementation notes and code patterns
- Agent pitfalls
- Tests and verification steps
- Done-when criteria

Create `done_when` nodes and link them to tasks with `completes_when`. Link tasks to design fragments with `implemented_by`. Add dependencies through `task`.

Useful calls:

```text
search_graph(types=["task"], include_relations=true)
create_nodes(nodes=[...])
connect_nodes(action="upsert", edges=[...])
task(action="add_dep", predecessor_id="TASK-1", successor_id="TASK-2")
task(action="validate")
get_task_spec(task_id="TASK-1")
```
