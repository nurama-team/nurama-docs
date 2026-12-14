# get_knowledge_item

> Read-only.

Fetch one knowledge item with its text. The text is in `content.markdown`; `content.blocks` is the editor's copy of the same thing and can be ignored. Also returns the item's status, owner, tags, `currentRevisionId` (pass it to `update_knowledge_item` as `baseRevisionId`) and, for an item made from a file, the file it wraps. An item whose `sourceItemId` is set and not detached follows a workspace original and cannot be edited from the project.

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
