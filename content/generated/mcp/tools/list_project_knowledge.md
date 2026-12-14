# list_project_knowledge

> Read-only.

List the knowledge items of a project that the caller may read: the project's own, and those its workspace shares with it. Returns summaries (id, title, class, status, visibility, tags) without the text; call `get_knowledge_item` for an item's text. Instruction items come first. Use this before answering a question about how the project works, its standards or its brief.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | UUID of the project. |
| `knowledgeClass` | `"instruction"` \\| `"reference"` | no | Only items of this class. `instruction` items are rules written for people and AI to follow; `reference` items are background material. |
| `status` | `"draft"` \\| `"verified"` \\| `"needsReview"` | no | Only items in this status. Drafts are returned only to callers who may write knowledge. |
| `tagId` | string | no | Only items carrying this tag (UUID from `list_tags`). |
| `search` | string | no | Matches the title and the Markdown body. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "projectId": {
      "type": "string",
      "description": "UUID of the project."
    },
    "knowledgeClass": {
      "type": "string",
      "enum": [
        "instruction",
        "reference"
      ],
      "description": "Only items of this class. `instruction` items are rules written for people and AI to follow; `reference` items are background material."
    },
    "status": {
      "type": "string",
      "enum": [
        "draft",
        "verified",
        "needsReview"
      ],
      "description": "Only items in this status. Drafts are returned only to callers who may write knowledge."
    },
    "tagId": {
      "type": "string",
      "description": "Only items carrying this tag (UUID from `list_tags`)."
    },
    "search": {
      "type": "string",
      "maxLength": 500,
      "description": "Matches the title and the Markdown body."
    }
  },
  "required": [
    "projectId"
  ],
  "additionalProperties": false
}
```
