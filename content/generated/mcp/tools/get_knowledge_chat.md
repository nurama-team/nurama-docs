# get_knowledge_chat

> Read-only.

Open the discussion attached to a knowledge item for one side of the project, and return the chat. Read it with `list_chat_messages` and post to it with `send_message`, using the returned chat's `id`. The chat is made the first time a side asks for it, so calling this on an item nobody has discussed creates an empty chat.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgeItemId` | string | yes | UUID of the knowledge item. |
| `visibility` | `"creator"` \\| `"reviewer"` | yes | Which side's discussion to open. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "knowledgeItemId": {
      "type": "string",
      "description": "UUID of the knowledge item."
    },
    "visibility": {
      "type": "string",
      "enum": [
        "creator",
        "reviewer"
      ],
      "description": "Which side's discussion to open."
    }
  },
  "required": [
    "knowledgeItemId",
    "visibility"
  ],
  "additionalProperties": false
}
```
