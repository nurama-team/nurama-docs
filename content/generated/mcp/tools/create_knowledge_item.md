# create_knowledge_item

> **Mutating** — this tool writes to Nurama.

Create a knowledge item in a project, or in a workspace when `workspaceId` is given instead of `projectId`. Send exactly one of the two. WRITE OPERATION. Write the text as Markdown in `markdown`. The item is created as a draft unless the caller may verify and sends another `status`. A workspace item reaches projects only when shared: set `shareMode` to `all`, or to `selected` with `sharedProjectIds`. Check `list_project_knowledge` first so the same subject is not written twice.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | no | UUID of the project the item belongs to. Send this or `workspaceId`, not both. |
| `workspaceId` | string | no | UUID of the workspace the item belongs to, for a workspace-level item. Needs the right to manage workspace knowledge. |
| `title` | string | yes | Item title. The permanent slug is derived from it. |
| `knowledgeClass` | `"instruction"` \\| `"reference"` | no | `instruction` for rules people and AI should follow, `reference` for background material. Defaults to `reference`. |
| `visibility` | array of `"creator"` \\| `"reviewer"` | no | Which sides of the project may read the item. Must include `creator`. Defaults to creator only. |
| `markdown` | string | no | The text as Markdown: headings, paragraphs, lists, tables, quotes and fenced code. An image can only be given as a web address. |
| `appliesTo` | array of string | no | Short free-form labels saying what the item applies to (for example `video`, `onboarding`). |
| `status` | `"draft"` \\| `"verified"` \\| `"needsReview"` | no | Defaults to `draft`. Any other value needs the right to verify. |
| `ownerId` | string | no | UUID of the user who answers for the item. Needs the right to verify. |
| `reviewBy` | string \\| null | no | ISO date by which the item should be reviewed again, or null to clear it. Needs the right to verify. |
| `shareMode` | `"all"` \\| `"selected"` \\| `"none"` | no | Workspace items only. Which projects receive the item as a reference. Defaults to `none`. |
| `sharedProjectIds` | array of string | no | Workspace items only, with `shareMode: selected`. The complete list of project UUIDs to share with; at least one. |
| `shareRequired` | boolean | no | Workspace items only. When true, projects may not break their reference off to edit a copy. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "projectId": {
      "type": "string",
      "description": "UUID of the project the item belongs to. Send this or `workspaceId`, not both."
    },
    "workspaceId": {
      "type": "string",
      "description": "UUID of the workspace the item belongs to, for a workspace-level item. Needs the right to manage workspace knowledge."
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "description": "Item title. The permanent slug is derived from it."
    },
    "knowledgeClass": {
      "type": "string",
      "enum": [
        "instruction",
        "reference"
      ],
      "description": "`instruction` for rules people and AI should follow, `reference` for background material. Defaults to `reference`."
    },
    "visibility": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": [
          "creator",
          "reviewer"
        ]
      },
      "minItems": 1,
      "uniqueItems": true,
      "description": "Which sides of the project may read the item. Must include `creator`. Defaults to creator only."
    },
    "markdown": {
      "type": "string",
      "description": "The text as Markdown: headings, paragraphs, lists, tables, quotes and fenced code. An image can only be given as a web address."
    },
    "appliesTo": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1
      },
      "uniqueItems": true,
      "description": "Short free-form labels saying what the item applies to (for example `video`, `onboarding`)."
    },
    "status": {
      "type": "string",
      "enum": [
        "draft",
        "verified",
        "needsReview"
      ],
      "description": "Defaults to `draft`. Any other value needs the right to verify."
    },
    "ownerId": {
      "type": "string",
      "description": "UUID of the user who answers for the item. Needs the right to verify."
    },
    "reviewBy": {
      "type": [
        "string",
        "null"
      ],
      "description": "ISO date by which the item should be reviewed again, or null to clear it. Needs the right to verify."
    },
    "shareMode": {
      "type": "string",
      "enum": [
        "all",
        "selected",
        "none"
      ],
      "description": "Workspace items only. Which projects receive the item as a reference. Defaults to `none`."
    },
    "sharedProjectIds": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true,
      "description": "Workspace items only, with `shareMode: selected`. The complete list of project UUIDs to share with; at least one."
    },
    "shareRequired": {
      "type": "boolean",
      "description": "Workspace items only. When true, projects may not break their reference off to edit a copy."
    }
  },
  "required": [
    "title"
  ],
  "additionalProperties": false
}
```
