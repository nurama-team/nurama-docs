# update_knowledge_item

> **Mutating** — this tool writes to Nurama.

Change a knowledge item: its title, text, class, visibility, status, owner, review date or, for a workspace item, how it is shared. Send only the fields to change; at least one is required. WRITE OPERATION. `markdown` replaces the whole text, so fetch the item with `get_knowledge_item` first and send back the full edited text, with its `currentRevisionId` as `baseRevisionId` so a save over a newer edit by someone else is refused. Editing the title or text of a verified item returns it to `needsReview` unless the caller may verify. An Instruction item that is not a draft is in effect for every assistant, so you cannot change it directly: send the new `title` or `markdown` on their own (with `note` and `baseRevisionId`) and the change is kept as a `proposal` for a person to approve. The result then shows the item unchanged with that `proposal`; tell the user it is waiting. Changing such an item's class, status or visibility, or putting a draft Instruction item into effect, is refused: a person does that in Nurama. An item that follows a workspace original is locked: the only change allowed is `detached: true`, sent alone. A static page made from a file takes no `markdown`; its text changes when the file is replaced.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgeItemId` | string | yes | UUID of the knowledge item. |
| `title` | string | no | New title. The item keeps its slug. |
| `knowledgeClass` | `"instruction"` \\| `"reference"` | no | `instruction` for rules people and AI should follow, `reference` for background material. |
| `visibility` | array of `"creator"` \\| `"reviewer"` | no | Which sides of the project may read the item. Must include `creator`. An item that wraps a file can include `reviewer` only when the file is published to reviewers. |
| `markdown` | string | no | The text as Markdown: headings, paragraphs, lists, tables, quotes and fenced code. Replaces the whole text. An image line already in the text must be sent back unchanged to keep the image. |
| `status` | `"draft"` \\| `"verified"` \\| `"needsReview"` | no | `verified` needs the right to verify. |
| `ownerId` | string | no | UUID of the user who answers for the item. Needs the right to verify. |
| `reviewBy` | string \\| null | no | ISO date by which the item should be reviewed again, or null to clear it. Needs the right to verify. |
| `note` | string | no | What changed, kept with the revision. |
| `baseRevisionId` | string | no | The `currentRevisionId` of the item as last read. A save made over a newer revision is refused with 409 `knowledgeItemConflict`. |
| `shareMode` | `"all"` \\| `"selected"` \\| `"none"` | no | Workspace items only. Which projects receive the item as a reference. |
| `sharedProjectIds` | array of string | no | Workspace items only, with `shareMode: selected`. The complete list of project UUIDs to share with; at least one. |
| `shareRequired` | boolean | no | Workspace items only. When true, projects may not break their reference off to edit a copy. |
| `primaryDocument` | `"file"` \\| `"text"` | no | An item that wraps a file only. `text` makes its text the item (a living page); `file` makes the file the item (a static page). |
| `discussionEnabled` | boolean | no | An item that wraps a file only. Whether the original file is discussed in Knowledge. |
| `detached` | `true` | no | A project item that follows a workspace original only, and sent alone: break it off so the project can edit its own copy. Refused when the original is marked required. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "knowledgeItemId": {
      "type": "string",
      "description": "UUID of the knowledge item."
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "description": "New title. The item keeps its slug."
    },
    "knowledgeClass": {
      "type": "string",
      "enum": [
        "instruction",
        "reference"
      ],
      "description": "`instruction` for rules people and AI should follow, `reference` for background material."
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
      "description": "Which sides of the project may read the item. Must include `creator`. An item that wraps a file can include `reviewer` only when the file is published to reviewers."
    },
    "markdown": {
      "type": "string",
      "description": "The text as Markdown: headings, paragraphs, lists, tables, quotes and fenced code. Replaces the whole text. An image line already in the text must be sent back unchanged to keep the image."
    },
    "status": {
      "type": "string",
      "enum": [
        "draft",
        "verified",
        "needsReview"
      ],
      "description": "`verified` needs the right to verify."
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
    "note": {
      "type": "string",
      "description": "What changed, kept with the revision."
    },
    "baseRevisionId": {
      "type": "string",
      "description": "The `currentRevisionId` of the item as last read. A save made over a newer revision is refused with 409 `knowledgeItemConflict`."
    },
    "shareMode": {
      "type": "string",
      "enum": [
        "all",
        "selected",
        "none"
      ],
      "description": "Workspace items only. Which projects receive the item as a reference."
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
    },
    "primaryDocument": {
      "type": "string",
      "enum": [
        "file",
        "text"
      ],
      "description": "An item that wraps a file only. `text` makes its text the item (a living page); `file` makes the file the item (a static page)."
    },
    "discussionEnabled": {
      "type": "boolean",
      "description": "An item that wraps a file only. Whether the original file is discussed in Knowledge."
    },
    "detached": {
      "type": "boolean",
      "enum": [
        true
      ],
      "description": "A project item that follows a workspace original only, and sent alone: break it off so the project can edit its own copy. Refused when the original is marked required."
    }
  },
  "required": [
    "knowledgeItemId"
  ],
  "additionalProperties": false
}
```
