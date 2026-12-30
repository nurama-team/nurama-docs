[**@nurama/sdk**](../index.md)

***

[@nurama/sdk](../index.md) / routes/knowledge

# routes/knowledge

## Interfaces

### CreateKnowledgeItemData

Data required to create a knowledge item.

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="content"></a> `content?` | `Partial`\<`KnowledgeContent`\> | The document and its Markdown rendition |
| <a id="knowledgeclass"></a> `knowledgeClass?` | `KnowledgeClass` | Defaults to `reference` |
| <a id="ownerid"></a> `ownerId?` | `string` | Defaults to the caller. Needs the right to verify. |
| <a id="projectid"></a> `projectId?` | `string` | The project the item belongs to. Send this or `workspaceId`, not both. |
| <a id="reviewby"></a> `reviewBy?` | `string` \| `null` | ISO date. Needs the right to verify. |
| <a id="sharedprojectids"></a> `sharedProjectIds?` | `string`[] | Workspace items only, with `shareMode: 'selected'`. The projects to share with; at least one. |
| <a id="sharemode"></a> `shareMode?` | `KnowledgeShareMode` | Workspace items only. Which projects hold a reference to the item. Defaults to `none`. |
| <a id="sharerequired"></a> `shareRequired?` | `boolean` | Workspace items only. When true, projects may not break their reference off. |
| <a id="status"></a> `status?` | `KnowledgeStatus` | Defaults to `draft`. Needs the right to verify. |
| <a id="title"></a> `title` | `string` | Item title. The item's permanent slug is derived from it. |
| <a id="visibility"></a> `visibility?` | `KnowledgeVisibility` | Defaults to `['creator']`. Must include `creator`. |
| <a id="workspaceid"></a> `workspaceId?` | `string` | The workspace the item belongs to, for workspace-level knowledge shared down to its projects. |

***

### GetKnowledgeParams

Filters for listing knowledge items.

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="knowledgeclass-1"></a> `knowledgeClass?` | `KnowledgeClass` | - |
| <a id="search"></a> `search?` | `string` | Matches the title and the Markdown body |
| <a id="status-1"></a> `status?` | `KnowledgeStatus` | - |
| <a id="tag"></a> `tag?` | `string` | Only the items carrying this tag |

***

### PromoteAssetToKnowledgeData

Data required to promote a document asset to a knowledge item.

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="assetid"></a> `assetId` | `string` | A project document with extracted text |
| <a id="primarydocument"></a> `primaryDocument?` | `"text"` \| `"file"` | The item's source of truth. `text` makes a living page: the file's text becomes the item's own, to edit and version, with the file beside it. `file` makes a static page. Left out, a file whose Markdown grades `high` becomes a living page. |
| <a id="scope"></a> `scope?` | `"project"` \| `"workspace"` | Where the item lives: the asset's project (default) or its workspace |
| <a id="status-2"></a> `status?` | `KnowledgeStatus` | Defaults to `draft`. Needs the right to verify. |
| <a id="title-1"></a> `title?` | `string` | Defaults to the asset's file name without its extension |
| <a id="visibility-1"></a> `visibility?` | `KnowledgeVisibility` | Defaults to `['creator']`. May include `reviewer` only when the asset's visibility does. |

## Type Aliases

### GetProjectKnowledgeParams

```ts
type GetProjectKnowledgeParams = GetKnowledgeParams;
```

Filters for listing a project's knowledge items.

***

### UpdateKnowledgeItemData

```ts
type UpdateKnowledgeItemData = Partial<Omit<CreateKnowledgeItemData, "projectId" | "workspaceId">> & {
  baseRevisionId?: string;
  detached?: true;
  discussionEnabled?: boolean;
  note?: string;
  primaryDocument?: "file" | "text";
};
```

Fields that can be changed on a knowledge item. At least one is required.

#### Type Declaration

| Name | Type | Description |
| ------ | ------ | ------ |
| `baseRevisionId?` | `string` | The item's `currentRevisionId` as the editor loaded it. A save made over a newer revision is refused (409 `knowledgeItemConflict`). |
| `detached?` | `true` | A reference only, and sent alone: break it off from its workspace original so the project can edit its own copy. |
| `discussionEnabled?` | `boolean` | An item that wraps a file: whether the original file is discussed in Knowledge. |
| `note?` | `string` | What changed, kept with the revision. |
| `primaryDocument?` | `"file"` \| `"text"` | An item that wraps a file: which rendition is the item for its readers. `text` needs the item to have text. Making the text primary turns discussion of the original off unless `discussionEnabled` is sent too. |

## Functions

### default()

```ts
function default(client): {
  applyAiText: Promise<KnowledgeItem>;
  approveProposal: Promise<KnowledgeItemUpdateResult>;
  createItem: Promise<KnowledgeItem>;
  createMediaUploads: Promise<KnowledgeMediaUploadResult[]>;
  createRelease: Promise<KnowledgeItemRelease>;
  deleteItem: Promise<void>;
  followItem: Promise<KnowledgeItem>;
  generateAiBrief: Promise<KnowledgeAiBriefDraft>;
  getAiBrief: Promise<KnowledgeAiBriefState>;
  getAiTextEstimate: Promise<KnowledgeAiTextEstimate>;
  getImportPreview: Promise<KnowledgeImportPreview>;
  getItem: Promise<KnowledgeItem>;
  getItemChat: Promise<Chat>;
  getProjectContext: Promise<KnowledgeProjectContext>;
  getProjectItems: Promise<KnowledgeItemSummary[]>;
  getProposals: Promise<KnowledgeItemProposal[]>;
  getReleases: Promise<KnowledgeItemRelease[]>;
  getTemplate: Promise<KnowledgeTemplate>;
  getTemplates: Promise<KnowledgeTemplateSummary[]>;
  getWorkspaceItems: Promise<KnowledgeItemSummary[]>;
  importMarkdown: Promise<KnowledgeItem>;
  promoteAsset: Promise<KnowledgeItem>;
  rejectProposal: Promise<KnowledgeItemProposal>;
  removeAiBrief: Promise<KnowledgeItem>;
  runAiText: Promise<KnowledgeAiTextProposal>;
  saveAiBrief: Promise<KnowledgeItem>;
  tagItem: Promise<KnowledgeItem>;
  unfollowItem: Promise<KnowledgeItem>;
  untagItem: Promise<KnowledgeItem>;
  updateItem: Promise<KnowledgeItemUpdateResult>;
};
```

Creates the knowledge-base methods for the NuramaClient.

Knowledge is a dark feature: outside production it is open to anyone with
access to the project; in production the API answers 404
`featureNotAvailable` to everyone but Nurama staff.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `client` | [`default`](../NuramaClient.md#default) | The NuramaClient instance. |

#### Returns

An object containing the knowledge-related methods.

| Name | Type | Description |
| ------ | ------ | ------ |
| `applyAiText()` | (`knowledgeItemId`, `proposal`) => `Promise`\<`KnowledgeItem`\> | Makes a proposal from `runAiText` the item's text. |
| `approveProposal()` | ( `knowledgeItemId`, `proposalId`, `data?` ) => `Promise`\<`KnowledgeItemUpdateResult`\> | Approves a proposed change: it becomes the item's content. Only in a person's own session. |
| `createItem()` | (`data`) => `Promise`\<`KnowledgeItem`\> | Creates a knowledge item in a project, or in a workspace when `workspaceId` is given instead of `projectId`. |
| `createMediaUploads()` | (`knowledgeItemId`, `files`) => `Promise`\<`KnowledgeMediaUploadResult`[]\> | Starts uploading images into a project item's text. Each becomes a project file in the item's folder ("Knowledge/<title>"). Send the bytes with `asset.multipartUpload` and `asset.completeUpload`, then show the asset in an image block whose address is `knowledge-asset:<assetId>`. A result marked `referencesExistingAsset` needs no upload: the project already holds the image. |
| `createRelease()` | (`knowledgeItemId`, `data?`) => `Promise`\<`KnowledgeItemRelease`\> | Stamps the item's current content as its next numbered release. Its project's feed shows the release and its followers are told. Refused (409) when nothing has changed since the last release. |
| `deleteItem()` | (`knowledgeItemId`) => `Promise`\<`void`\> | Permanently deletes a knowledge item. |
| `followItem()` | (`knowledgeItemId`) => `Promise`\<`KnowledgeItem`\> | Follows an item: the caller is told when it is changed or released. |
| `generateAiBrief()` | (`knowledgeItemId`) => `Promise`\<`KnowledgeAiBriefDraft`\> | Has Nu draft an Instruction item's AI brief from its current text. Bills the workspace and stores nothing: pass the draft to `saveAiBrief`. |
| `getAiBrief()` | (`knowledgeItemId`) => `Promise`\<`KnowledgeAiBriefState`\> | Where an Instruction item's AI brief stands and what writing one would cost. The brief is the item's rules restated by Nu, loaded for assistants in the text's place until the text changes. Costs nothing. |
| `getAiTextEstimate()` | (`knowledgeItemId`, `source`) => `Promise`\<`KnowledgeAiTextEstimate`\> | What Nu would read, and the most it would cost in credits, to restructure an item's text as Markdown. Costs nothing. |
| `getImportPreview()` | (`knowledgeItemId`) => `Promise`\<`KnowledgeImportPreview`\> | What importing the Markdown rendition of the file an item wraps would do: the rendition, its grade and warnings, and what would be cut off. |
| `getItem()` | (`knowledgeItemId`) => `Promise`\<`KnowledgeItem`\> | Retrieves a knowledge item with its content. |
| `getItemChat()` | (`knowledgeItemId`, `visibility`) => `Promise`\<`Chat`\> | Opens an item's own discussion for one side: the chat is made the first time that side asks for it. Messages are then read and posted through the chat routes with the returned chat's id. It is a separate conversation from the chats of a file the item wraps. |
| `getProjectContext()` | (`projectId`, `params?`) => `Promise`\<`KnowledgeProjectContext`\> | What an assistant should know before working on a project, in one answer: the text of its standing instructions and an index of its reference items. Drafts are never included. |
| `getProjectItems()` | (`projectId`, `params?`) => `Promise`\<`KnowledgeItemSummary`[]\> | Lists the knowledge items the caller may read in a project, without their content. What the workspace shares with the project is among them, as reference items (`sourceItemId`). Instruction items come first. |
| `getProposals()` | (`knowledgeItemId`, `params?`) => `Promise`\<`KnowledgeItemProposal`[]\> | Lists the changes to an Instruction item that wait, or waited, for approval, newest first. |
| `getReleases()` | (`knowledgeItemId`) => `Promise`\<`KnowledgeItemRelease`[]\> | Lists an item's numbered releases, newest first. |
| `getTemplate()` | (`templateId`) => `Promise`\<`KnowledgeTemplate`\> | Retrieves a template with its text. To start an item from it, create the item with the template's title, class and `content: { markdown }`. |
| `getTemplates()` | () => `Promise`\<`KnowledgeTemplateSummary`[]\> | Lists the templates a new knowledge item can be started from, without their text. They are the same for every workspace. |
| `getWorkspaceItems()` | (`workspaceId`, `params?`) => `Promise`\<`KnowledgeItemSummary`[]\> | Lists a workspace's own knowledge items, without their content but with how each is shared. Only for those who manage the workspace's knowledge. |
| `importMarkdown()` | (`knowledgeItemId`, `options?`) => `Promise`\<`KnowledgeItem`\> | Replaces an item's text with the Markdown rendition of the file it wraps. |
| `promoteAsset()` | (`data`) => `Promise`\<`KnowledgeItem`\> | Promotes a project document to a Reference knowledge item that wraps it. The item carries the document's extracted text and follows the asset: its body cannot be edited, and is read again when the file is replaced. |
| `rejectProposal()` | ( `knowledgeItemId`, `proposalId`, `data?` ) => `Promise`\<`KnowledgeItemProposal`\> | Rejects a proposed change. The item is unchanged. Only in a person's own session. |
| `removeAiBrief()` | (`knowledgeItemId`) => `Promise`\<`KnowledgeItem`\> | Removes an item's AI brief: assistants load its text again. |
| `runAiText()` | (`knowledgeItemId`, `source`) => `Promise`\<`KnowledgeAiTextProposal`\> | Has Nu restructure an item's text as Markdown. Bills the workspace and returns a proposal; the item is not changed until it is applied. |
| `saveAiBrief()` | (`knowledgeItemId`, `brief`) => `Promise`\<`KnowledgeItem`\> | Makes a brief the item's: Nu's draft as it came or edited, or one a person wrote. No model call and no charge. |
| `tagItem()` | (`knowledgeItemId`, `tagId`) => `Promise`\<`KnowledgeItem`\> | Files an item under a tag: one of its project's tags, or of the workspace's for a workspace item. Tags are not content, so a verified item stays verified. |
| `unfollowItem()` | (`knowledgeItemId`) => `Promise`\<`KnowledgeItem`\> | Stops following an item. |
| `untagItem()` | (`knowledgeItemId`, `tagId`) => `Promise`\<`KnowledgeItem`\> | Takes a tag off an item. |
| `updateItem()` | (`knowledgeItemId`, `data`) => `Promise`\<`KnowledgeItemUpdateResult`\> | Updates a knowledge item. |
