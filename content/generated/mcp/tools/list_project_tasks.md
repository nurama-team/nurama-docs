# list_project_tasks

> Read-only.

List tasks across a project, with optional filters by board, column, status, assignee, substring search on the subject, or (where the project uses them) priority, type and due date. Use this to answer "what tasks are open?", to find a taskId for a follow-up tool, or to triage a board.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | UUID of the project. |
| `boardId` | string | no | Restrict to tasks on a specific board. Pass the string "unassigned" for tasks not on any board. |
| `status` | `"pending"` \\| `"inProgress"` \\| `"complete"` \\| `"closed"` | no | Restrict to one task status. |
| `assignedToId` | string | no | Restrict to tasks assigned to a single user (UUID). |
| `search` | string | no | Case-insensitive substring match on the task subject. |
| `priorityOptionId` | string | no | Restrict to tasks with this priority option (UUID from `list_task_options`), or "none" for tasks with no priority. |
| `typeOptionId` | string | no | Restrict to tasks with this type option (UUID from `list_task_options`), or "none" for tasks with no type. |
| `dueBefore` | string | no | Restrict to tasks due on or before this day (YYYY-MM-DD). |
| `dueAfter` | string | no | Restrict to tasks due on or after this day (YYYY-MM-DD). |
| `overdue` | boolean | no | When true, only tasks past their due date that are not complete or closed. |
| `sortBy` | `"newest"` \\| `"priority"` \\| `"dueDate"` | no | Order of the results: newest first (default), most urgent first, or soonest due first. Tasks with no priority or due date come last. |
| `limit` | number | no | Page size (1-50, default 20). |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "projectId": {
      "type": "string",
      "description": "UUID of the project."
    },
    "boardId": {
      "type": "string",
      "description": "Restrict to tasks on a specific board. Pass the string \"unassigned\" for tasks not on any board."
    },
    "status": {
      "type": "string",
      "enum": [
        "pending",
        "inProgress",
        "complete",
        "closed"
      ],
      "description": "Restrict to one task status."
    },
    "assignedToId": {
      "type": "string",
      "description": "Restrict to tasks assigned to a single user (UUID)."
    },
    "search": {
      "type": "string",
      "description": "Case-insensitive substring match on the task subject."
    },
    "priorityOptionId": {
      "type": "string",
      "description": "Restrict to tasks with this priority option (UUID from `list_task_options`), or \"none\" for tasks with no priority."
    },
    "typeOptionId": {
      "type": "string",
      "description": "Restrict to tasks with this type option (UUID from `list_task_options`), or \"none\" for tasks with no type."
    },
    "dueBefore": {
      "type": "string",
      "description": "Restrict to tasks due on or before this day (YYYY-MM-DD)."
    },
    "dueAfter": {
      "type": "string",
      "description": "Restrict to tasks due on or after this day (YYYY-MM-DD)."
    },
    "overdue": {
      "type": "boolean",
      "description": "When true, only tasks past their due date that are not complete or closed."
    },
    "sortBy": {
      "type": "string",
      "enum": [
        "newest",
        "priority",
        "dueDate"
      ],
      "description": "Order of the results: newest first (default), most urgent first, or soonest due first. Tasks with no priority or due date come last."
    },
    "limit": {
      "type": "number",
      "minimum": 1,
      "maximum": 50,
      "description": "Page size (1-50, default 20)."
    }
  },
  "required": [
    "projectId"
  ],
  "additionalProperties": false
}
```
