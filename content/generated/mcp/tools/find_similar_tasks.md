# find_similar_tasks

> Read-only.

Find existing tasks whose title looks like a task you are about to create — duplicate detection. Call this BEFORE `create_task`: if it returns a close match, tell the user (or comment on / link to the existing task) instead of filing the same work twice. Matches on stemmed words and spelling across every board the bot can see in the project; no AI is involved. Each result has `score` (0.5–1, higher is closer), `status`, `isOpen`, and the board and column it sits in. An empty list means nothing was close.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | UUID of the project to search. |
| `subject` | string | yes | The title of the task you intend to create. |
| `excludeTaskId` | string | no | Optional UUID of a task to leave out of the results (e.g. one you just created). |
| `limit` | number | no | Maximum matches to return (1-20, default 5). |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "projectId": {
      "type": "string",
      "description": "UUID of the project to search."
    },
    "subject": {
      "type": "string",
      "minLength": 1,
      "maxLength": 500,
      "description": "The title of the task you intend to create."
    },
    "excludeTaskId": {
      "type": "string",
      "description": "Optional UUID of a task to leave out of the results (e.g. one you just created)."
    },
    "limit": {
      "type": "number",
      "minimum": 1,
      "maximum": 20,
      "description": "Maximum matches to return (1-20, default 5)."
    }
  },
  "required": [
    "projectId",
    "subject"
  ],
  "additionalProperties": false
}
```
