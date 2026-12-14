# delete_knowledge_item

> **Mutating** — this tool writes to Nurama.

Delete a knowledge item. DESTRUCTIVE WRITE. The item, its text and its history go; a file it wraps and any images it shows stay in the project. Deleting a workspace item withdraws it from every project it is shared with. A project item that still follows a workspace original cannot be deleted from the project. Confirm with the user before calling.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgeItemId` | string | yes | UUID of the knowledge item. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "knowledgeItemId": {
      "type": "string",
      "description": "UUID of the knowledge item."
    }
  },
  "required": [
    "knowledgeItemId"
  ],
  "additionalProperties": false
}
```
