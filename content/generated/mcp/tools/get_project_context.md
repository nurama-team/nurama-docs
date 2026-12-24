# get_project_context

> Read-only.

Get what you should know before working on a project, in one call: the text of the team's standing instructions (brand voice, review criteria, formats) and an index of its reference material. Call this first, before answering a question about the project or producing work for it. Follow the instructions; where a project instruction and a workspace instruction disagree, the project's wins. Reference items are listed without their text: read one with `get_knowledge_item` when the work touches its subject. Always send `query`, a few words on what you are about to do, so the reference items that match are listed first. At most 50 are listed; when `referenceCount` is higher there are more, so find them with `list_project_knowledge` and its `search` rather than assuming the list is complete. Drafts are never included, and an item marked `needsReview` may be out of date.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | UUID of the project. |
| `tags` | array of string | no | Narrow the answer to what applies to the work at hand, by tag name or id (for example `video`). Items carrying one of these tags are kept, and so are items with no tag at all. |
| `query` | string | no | What you are about to work on, in a few words (for example `captions for a product video`). Reference items matching any of the words are listed first, best match first. |
| `full` | boolean | no | Load the text of every instruction, including ones too long for the default budget. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "projectId": {
      "type": "string",
      "description": "UUID of the project."
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "string",
        "minLength": 1,
        "maxLength": 100
      },
      "maxItems": 20,
      "description": "Narrow the answer to what applies to the work at hand, by tag name or id (for example `video`). Items carrying one of these tags are kept, and so are items with no tag at all."
    },
    "query": {
      "type": "string",
      "maxLength": 500,
      "description": "What you are about to work on, in a few words (for example `captions for a product video`). Reference items matching any of the words are listed first, best match first."
    },
    "full": {
      "type": "boolean",
      "description": "Load the text of every instruction, including ones too long for the default budget."
    }
  },
  "required": [
    "projectId"
  ],
  "additionalProperties": false
}
```
