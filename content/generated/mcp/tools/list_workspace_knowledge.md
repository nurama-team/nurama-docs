# list_workspace_knowledge

> Read-only.

List a workspace's own knowledge items, drafts included: the standards a workspace keeps and shares down to its projects. Only those who manage workspace knowledge may call this; everyone else reads what is shared with a project through `list_project_knowledge`. Returns summaries without the text; call `get_knowledge_item` for an item's text.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | UUID of the workspace. |
| `knowledgeClass` | `"instruction"` \\| `"reference"` | no | Only items of this class. `instruction` items are rules written for people and AI to follow; `reference` items are background material. |
| `status` | `"draft"` \\| `"verified"` \\| `"needsReview"` | no | Only items in this status. Drafts are returned only to callers who may write knowledge. |
| `tagId` | string | no | Only items carrying this tag (UUID from `list_tags`). |
| `search` | string | no | Matches the title and the Markdown body. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "workspaceId": {
      "type": "string",
      "description": "UUID of the workspace."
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
    "workspaceId"
  ],
  "additionalProperties": false
}
```
