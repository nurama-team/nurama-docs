# untag_knowledge_item

> **Mutating** — this tool writes to Nurama.

Take a tag off a knowledge item. WRITE OPERATION. Does nothing when the item does not carry the tag. The tag itself is not deleted.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgeItemId` | string | yes | UUID of the knowledge item. |
| `tagId` | string | yes | UUID of the tag (from `list_tags`). |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "knowledgeItemId": {
      "type": "string",
      "description": "UUID of the knowledge item."
    },
    "tagId": {
      "type": "string",
      "description": "UUID of the tag (from `list_tags`)."
    }
  },
  "required": [
    "knowledgeItemId",
    "tagId"
  ],
  "additionalProperties": false
}
```
