# Auto-K MCP Tool Guide

Tool availability depends on the user's authenticated Auto-K MCP connection. Use `search_tools` for live discovery when the current client exposes it.

## Project and Sources

| Tool | Use |
| --- | --- |
| `project` | List, set active, get active, create, update, or delete projects. |
| `source` | List, get, create, or update source documents in the active project. |

Always select or create a project before project-scoped graph work.

## Schema Discovery

| Tool | Use |
| --- | --- |
| `list_schema` | List all node and relation types. |
| `describe_type` | Inspect one node or relation type before creating or linking that type. |
| `get_full_schema` | Fetch the complete schema in one call. |
| `search_tools` | Discover tools by category or search term. |

Use schema tools before mutating the graph. Avoid guessing node type names or relation names.

## Graph Querying

| Tool | Use |
| --- | --- |
| `search_graph` | Compact graph discovery, optionally filtered by type. |
| `get_node_details` | Full detail for one or more nodes. |
| `get_subgraph` | Nodes with neighbors grouped by relation type. |
| `get_graph_summary` | Project overview, counts, coverage issues, and recent nodes. |
| `get_traceability` | Trace task to story to requirement chains. |
| `get_duplicates` | Find possible duplicate artifacts. |

Prefer `search_graph` first, then `get_node_details` for the specific IDs that matter.

## Graph Mutation

| Tool | Use |
| --- | --- |
| `create_nodes` | Batch create up to 50 graph nodes. |
| `edit_node` | Edit an existing node. |
| `connect_nodes` | Create, delete, or upsert relations. |
| `merge_nodes` | Merge duplicate nodes of the same type. |
| `propose_status_change` | Propose an artifact status change. |
| `list_pending_status_changes` | Review status proposals. |

Prefer `connect_nodes(action="upsert")` when building graph relations to make repeated runs idempotent.

## Design, Planning, and Export

| Tool | Use |
| --- | --- |
| `create_design_fragment` | Create technical design fragments linked to stories and requirements. |
| `list_fragment_by_type` | Review design coverage. |
| `graph_check` | Run graph quality checks. |
| `list_check_rules` | See available quality rules. |
| `get_task_spec` | Get a complete implementation briefing for a task. |
| `task` | Manage task dependencies and validation. |
| `export_graph_visualization` | Export graph views as Mermaid. |
| `github_status` | Check GitHub integration status for the active project. |
| `export_to_github` | Export tasks to GitHub issues. |

## Content and Comments

| Tool | Use |
| --- | --- |
| `browse_content` | List workflows, templates, and guides. |
| `read_content` | Read one workflow, template, or guide. |
| `get_workflow` | Get a workflow document for graph construction. |
| `get_template` | Get a document template. |
| `comment` | Read, create, reply to, or resolve artifact comment threads. |

## Error Handling

If a tool says there is no active project, call `project(action="list")` and then `project(action="set", project_id="...")`.

If a mutation fails because a type or relation is invalid, call `describe_type` or `get_full_schema`, revise the payload, and retry once.

If a quality check reports gaps, prefer connecting existing nodes before creating duplicates.
