# promote_asset_to_knowledge

> **Mutating** — this tool writes to Nurama.

Make a knowledge item from a document already uploaded to a project (a PDF, Word file, Markdown file and similar). WRITE OPERATION. The file stays where it is; the item wraps it. With `primaryDocument: text` the extracted text of the file becomes the item's own text to edit (a living page); with `file` the item mirrors the file (a static page). Refused when the document is already in Knowledge for that scope, or for a workspace item when it has no extracted text.

## Input

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `assetId` | string | yes | UUID of the project document asset. |
| `scope` | `"project"` \\| `"workspace"` | no | Where the item lives: the project of the asset (default) or its workspace. A workspace item is a copy of the text, so the file must have text. |
| `title` | string | no | Defaults to the file name without its extension. |
| `visibility` | array of `"creator"` \\| `"reviewer"` | no | Must include `creator`. May include `reviewer` only when the file is published to reviewers. Defaults to creator only. |
| `status` | `"draft"` \\| `"verified"` \\| `"needsReview"` | no | Defaults to `draft`. Any other value needs the right to verify. |
| `primaryDocument` | `"file"` \\| `"text"` | no | The source of truth. Left out, a file whose text converts cleanly becomes a living page. |

## Input schema

```json
{
  "type": "object",
  "properties": {
    "assetId": {
      "type": "string",
      "description": "UUID of the project document asset."
    },
    "scope": {
      "type": "string",
      "enum": [
        "project",
        "workspace"
      ],
      "description": "Where the item lives: the project of the asset (default) or its workspace. A workspace item is a copy of the text, so the file must have text."
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "description": "Defaults to the file name without its extension."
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
      "description": "Must include `creator`. May include `reviewer` only when the file is published to reviewers. Defaults to creator only."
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
    "primaryDocument": {
      "type": "string",
      "enum": [
        "file",
        "text"
      ],
      "description": "The source of truth. Left out, a file whose text converts cleanly becomes a living page."
    }
  },
  "required": [
    "assetId"
  ],
  "additionalProperties": false
}
```
