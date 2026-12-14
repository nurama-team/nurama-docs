# create_knowledge_release

> **Mutating** — this tool writes to Nurama.

Stamp the current content of a knowledge item as its next numbered release. WRITE OPERATION. The project feed shows the release and the followers of the item are notified, so call it when an edit is finished, not after every save. Refused with 409 when nothing has changed since the last release.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgeItemId` | string | yes | UUID of the knowledge item. |
| `note` | string | no | What this release changes, shown to followers. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "knowledgeItemId": {
      "type": "string",
      "description": "UUID of the knowledge item."
    },
    "note": {
      "type": "string",
      "description": "What this release changes, shown to followers."
    }
  },
  "required": [
    "knowledgeItemId"
  ],
  "additionalProperties": false
}
```
