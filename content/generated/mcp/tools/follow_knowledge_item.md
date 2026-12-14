# follow_knowledge_item

> **Mutating** — this tool writes to Nurama.

Follow a knowledge item as the calling identity, to be notified of its releases and changes. WRITE OPERATION. Whoever creates an item follows it already.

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
