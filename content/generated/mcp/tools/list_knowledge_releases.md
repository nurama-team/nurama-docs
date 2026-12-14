# list_knowledge_releases

> Read-only.

List a knowledge item's numbered releases, newest first. A release is a stamped version of the item that its followers were told about. Use this to see how often an item has changed and what each release note said.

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
