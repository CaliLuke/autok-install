# Auto-K MCP Prompts

Auto-K exposes backend-owned prompts through MCP. When the agent supports MCP prompts, call `prompts/list` and `prompts/get` instead of copying prompt text from this reference.

The first backend prompt catalog is argument-free: fetch the prompt body, follow its instructions, and use Auto-K MCP tools for graph inspection and mutation.

## Prompt Catalog

| Prompt | Use |
| --- | --- |
| `chat.explain_workspace` | Explain current Auto-K workspace context for newcomers. |
| `chat.next_steps` | Turn current context into an action plan. |
| `chat.refine` | Make the previous assistant response sharper. |
| `chat.summarize` | Summarize artifacts with findings, risks, and actions. |
| `persona.deep_dive` | Generate rich personas with pains, goals, and graph relations. |
| `planning.pain_goal_bridge` | Transform feedback into graph-ready pain and user-goal pairs. |
| `planning.epic_story_architect` | Generate epic-to-story hierarchy with acceptance criteria. |
| `planning.stakeholder_interview` | Generate a stakeholder interview script for graph discovery. |
| `requirements.risk_scanner` | Identify risks and concrete mitigation strategies. |
| `requirements.prd_renderer` | Render a complete PRD from graph contents. |
| `review.graph_completeness_fixer` | Turn graph quality warnings into concrete fixes. |
| `design.schema_api` | Generate schema and API design fragments from stories. |
| `design.screen_behavior` | Generate screen layouts and behavior design fragments. |
| `design.security_auth` | Generate security design covering auth, permissions, and data protection. |
| `implementation.agent_ready_task_writer` | Generate tasks detailed enough for autonomous AI implementation. |
| `implementation.milestone_organizer` | Organize tasks into milestones with critical path awareness. |

## Prompt Workflow

Use prompts as workflow accelerators, not as replacements for graph validation.

Example:

```text
prompts/get(name="implementation.agent_ready_task_writer")
search_graph(types=["design_fragment", "user_story", "requirement"], include_relations=true)
create_nodes(nodes=[...])
connect_nodes(action="upsert", edges=[...])
graph_check()
get_task_spec(task_id="TASK-...")
```

After using any prompt that mutates or plans graph content, run `graph_check`.
