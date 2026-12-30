[**@nurama/sdk**](../index.md)

***

[@nurama/sdk](../index.md) / routes/workspace

# routes/workspace

## Interfaces

### CreateWorkspaceData

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="color"></a> `color?` | `string` | One of the approved colours (`Config.colors.approvedColors`). |
| <a id="description"></a> `description?` | `string` | - |
| <a id="name"></a> `name` | `string` | - |
| <a id="plan"></a> `plan?` | `"try"` | `try`: only on the free Try plan (once per account); refused with `tryNotAvailable` otherwise. |

***

### FileData

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="checksum"></a> `checksum` | `string` |
| <a id="name-1"></a> `name` | `string` |
| <a id="sizeinmb"></a> `sizeInMB` | `number` |

***

### SortParams

#### Indexable

```ts
[key: string]: -1 | 1
```

***

### UpdateWorkspaceData

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="description-1"></a> `description?` | `string` |
| <a id="name-2"></a> `name?` | `string` |
| <a id="updateslug"></a> `updateSlug?` | `boolean` |

## Functions

### default()

```ts
function default(client): {
  cancelPruneOriginals: Promise<AssetPruneCancelResult>;
  createFiles: Promise<any[]>;
  createFilesFolder: Promise<Folder>;
  createIcon: Promise<any>;
  createLogo: Promise<any>;
  createWorkspace: Promise<any>;
  deleteFiles: Promise<{
     count: number;
  }>;
  deleteWorkspace: Promise<any>;
  getFiles: Promise<PaginatedResponse<any>>;
  getWorkspace: Promise<any>;
  listProjects: Promise<any[]>;
  listWorkspaces: Promise<any[]>;
  markOnboarded: Promise<any>;
  moveFiles: Promise<MoveItemsResult>;
  previewDeleteFiles: Promise<DeleteImpact>;
  previewPruneOriginals: Promise<AssetPrunePreview>;
  pruneOriginals: Promise<AssetPruneRequestResult>;
  sendFilesToProject: Promise<{
     count: number;
  }>;
  updateIcon: Promise<any>;
  updateLogo: Promise<any>;
  updateSetting: Promise<any>;
  updateWorkspace: Promise<any>;
};
```

Defines workspace-related methods for the NuramaClient.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `client` | [`default`](../NuramaClient.md#default) | The NuramaClient instance. |

#### Returns

An object containing the workspace methods.

| Name | Type | Description |
| ------ | ------ | ------ |
| `cancelPruneOriginals()` | (`workspaceId`, `selection`) => `Promise`\<`AssetPruneCancelResult`\> | Cancels every waiting prune in the selection. Needs `canPruneAsset` on the workspace. |
| `createFiles()` | (`workspaceId`, `fileUploadBody`) => `Promise`\<`any`[]\> | Creates a workspace-owned asset for each file and returns its upload links. |
| `createFilesFolder()` | (`workspaceId`, `folderData`) => `Promise`\<`Folder`\> | Creates a folder in the workspace's files. |
| `createIcon()` | (`workspaceId`, `fileData`) => `Promise`\<`any`\> | Request signed URL data to upload a workspace icon (the small square shown in sidebars and tabs — distinct from the logo). |
| `createLogo()` | (`workspaceId`, `fileData`) => `Promise`\<`any`\> | Request signed URL data to upload a workspace logo. Caller then multipart-uploads the file using the returned `signedUrlData` and calls `client.asset.completeUpload(...)` to finalize. |
| `createWorkspace()` | (`data`) => `Promise`\<`any`\> | Creates a new workspace. Requires authentication. |
| `deleteFiles()` | (`workspaceId`, `deleteData`) => `Promise`\<\{ `count`: `number`; \}\> | Deletes files and folders from the workspace's files, wherever they are used. |
| `deleteWorkspace()` | (`workspaceId`) => `Promise`\<`any`\> | Soft-delete a workspace. All nested resources (projects, chats, assets) become inaccessible; bytes are reclaimed by the cleanup cron. |
| `getFiles()` | ( `workspaceId`, `path?`, `params?` ) => `Promise`\<[`PaginatedResponse`](project.md#paginatedresponse)\<`any`\>\> | Lists the folders and files at a path in the workspace's files. |
| `getWorkspace()` | (`workspaceId`) => `Promise`\<`any`\> | Retrieves a specific workspace by its ID. Requires authentication. |
| `listProjects()` | (`workspaceId`) => `Promise`\<`any`[]\> | List the projects inside a workspace that the calling user has access to. |
| `listWorkspaces()` | (`sortParams?`) => `Promise`\<`any`[]\> | Lists all workspaces the authenticated user has access to. Requires authentication. |
| `markOnboarded()` | (`workspaceId`) => `Promise`\<`any`\> | Record that the workspace's owner has been through first-run onboarding (create the first project, Getting Started), so it isn't run again. Idempotent. Returns the workspace with `onboardedAt` set. |
| `moveFiles()` | (`workspaceId`, `moveData`) => `Promise`\<[`MoveItemsResult`](project.md#moveitemsresult)\> | Moves files and folders to another folder of the workspace's files. |
| `previewDeleteFiles()` | (`workspaceId`, `deleteData`) => `Promise`\<`DeleteImpact`\> | Asks what deleting these paths would reach, without deleting anything. |
| `previewPruneOriginals()` | (`workspaceId`, `selection`) => `Promise`\<`AssetPrunePreview`\> | What pruning the originals of a selection of the workspace's assets would do, without doing it. The assets may be in any of its projects or in none. Needs `canPruneAsset` on the workspace. |
| `pruneOriginals()` | (`workspaceId`, `selection`) => `Promise`\<`AssetPruneRequestResult`\> | Requests prunes for every asset in the selection that can be pruned. Needs `canPruneAsset` on the workspace. |
| `sendFilesToProject()` | (`workspaceId`, `sendData`) => `Promise`\<\{ `count`: `number`; \}\> | Sends workspace files and folders to a project of the workspace. Nothing is copied: the project's creator files get a reference to each file. `destinationPath` is a folder below the project's creator files; leave it out for the top folder. |
| `updateIcon()` | (`workspaceId`, `fileData`) => `Promise`\<`any`\> | Request signed URL data to replace the workspace icon. Same upload shape as `createIcon`. |
| `updateLogo()` | (`workspaceId`, `fileData`) => `Promise`\<`any`\> | Request signed URL data to replace the workspace logo. Same upload shape as `createLogo`; existing logo is replaced once `completeUpload` lands. |
| `updateSetting()` | ( `workspaceId`, `settingName`, `value` ) => `Promise`\<`any`\> | Toggle a single workspace boolean setting (e.g. an `enableX` feature flag). |
| `updateWorkspace()` | (`workspaceId`, `updateData`) => `Promise`\<`any`\> | Update workspace metadata (name, description, etc.). |
