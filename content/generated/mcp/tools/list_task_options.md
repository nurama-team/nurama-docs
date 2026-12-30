# list_task_options

> Read-only.

List a project's choices for the optional task fields priority and type: each option's id, label, colour and rank. Use the ids as `priorityOptionId` / `typeOptionId` when creating, updating or filtering tasks. For priority a higher rank is more urgent. A list is empty until the project turns the feature on in its settings.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | UUID of the project. |
| `field` | `"priority"` \\| `"type"` | no | Only this field's list. Both lists when omitted. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "projectId": {
      "type": "string",
      "description": "UUID of the project."
    },
    "field": {
      "type": "string",
      "enum": [
        "priority",
        "type"
      ],
      "description": "Only this field's list. Both lists when omitted."
    }
  },
  "required": [
    "projectId"
  ],
  "additionalProperties": false
}
```
