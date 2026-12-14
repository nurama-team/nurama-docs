# unfollow_knowledge_item

> **Mutating** — this tool writes to Nurama.

Stop following a knowledge item as the calling identity. WRITE OPERATION. Does nothing when the caller does not follow the item.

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
