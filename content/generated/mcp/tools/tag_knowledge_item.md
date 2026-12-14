# tag_knowledge_item

> **Mutating** — this tool writes to Nurama.

Put a tag on a knowledge item. WRITE OPERATION. A project item takes the tags of its project and a workspace item those of the workspace; find them with `list_tags`. The group of the tag may refuse knowledge items, or allow one of its tags per item, in which case this tag replaces the other. Tagging does not change the status of the item.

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
