[**@nurama/sdk**](../index.md)

***

[@nurama/sdk](../index.md) / routes/storage

# routes/storage

## Interfaces

### ChartDataEntry

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="averagesizeinbytes"></a> `averageSizeInBytes` | `number` |
| <a id="period"></a> `period` | `string` |

***

### GetStorageChartParams

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="aggregationperiod"></a> `aggregationPeriod?` | `"month"` \| `"year"` \| `"day"` \| `"week"` |
| <a id="enddate"></a> `endDate?` | `number` |
| <a id="startdate"></a> `startDate?` | `number` |

***

### StorageBreakdown

What a workspace's or project's storage is made of. The categories add up to `totalBytes`.

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="categories"></a> `categories` | [`StorageBreakdownCategory`](#storagebreakdowncategory)[] | Largest first; a category with nothing in it is left out. |
| <a id="otherprojects"></a> `otherProjects?` | \{ `bytes`: `number`; `count`: `number`; `projects`: `number`; \} | Workspace only: every project beyond those listed, as one figure. |
| `otherProjects.bytes` | `number` | - |
| `otherProjects.count` | `number` | - |
| `otherProjects.projects` | `number` | - |
| <a id="outsideprojects"></a> `outsideProjects?` | \{ `bytes`: `number`; `count`: `number`; \} | Workspace only: storage in no project, such as Team Chat attachments and recordings. |
| `outsideProjects.bytes` | `number` | - |
| `outsideProjects.count` | `number` | - |
| <a id="projects"></a> `projects?` | [`StorageBreakdownProject`](#storagebreakdownproject)[] | Workspace only: the projects holding the most, largest first. |
| <a id="resourceid"></a> `resourceId` | `string` | - |
| <a id="resourcetype"></a> `resourceType` | `"project"` \| `"workspace"` | - |
| <a id="totalbytes"></a> `totalBytes` | `number` | - |

***

### StorageBreakdownCategory

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="bytes"></a> `bytes` | `number` | - |
| <a id="count"></a> `count` | `number` | - |
| <a id="key"></a> `key` | [`StorageBreakdownCategoryKey`](#storagebreakdowncategorykey-1) | - |
| <a id="originalbytes"></a> `originalBytes` | `number` | The part that is original files: what pruning would free. |
| <a id="processedbytes"></a> `processedBytes` | `number` | The rest: streams, previews, thumbnails. |

***

### StorageBreakdownProject

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="bytes-1"></a> `bytes` | `number` |
| <a id="count-1"></a> `count` | `number` |
| <a id="id"></a> `id` | `string` |
| <a id="name"></a> `name` | `string` \| `null` |
| <a id="slug"></a> `slug` | `string` \| `null` |
| <a id="status"></a> `status` | `string` \| `null` |

***

### StorageFile

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="bytes-2"></a> `bytes` | `number` | - |
| <a id="category"></a> `category` | `string` | As in the breakdown: `video`, `image`, `attachment`, `convoRecording`… |
| <a id="createdat"></a> `createdAt` | `string` | - |
| <a id="creator"></a> `creator` | \| \{ `id`: `string`; `name`: `string` \| `null`; \} \| `null` | - |
| <a id="folder"></a> `folder` | `string` \| `null` | The folders the file is in; null at the top level or with no address. |
| <a id="id-1"></a> `id` | `string` | - |
| <a id="keeporiginal"></a> `keepOriginal` | `boolean` | Protected from pruning. |
| <a id="mediatype"></a> `mediaType` | `string` | - |
| <a id="name-1"></a> `name` | `string` | - |
| <a id="originalbytes-1"></a> `originalBytes` | `number` | The original file, where it is still stored: what pruning would free. |
| <a id="originalstate"></a> `originalState` | `string` | `stored`, `pruneRequested`, `pruning`, `pruned` or `restoring`. |
| <a id="processedbytes-1"></a> `processedBytes` | `number` | - |
| <a id="thumbnails"></a> `thumbnails` | \{ `functionType`: `"thumbnail"` \| `"customThumbnail"`; `id?`: `string`; `keyPath`: `string`; `meta?`: `Record`\<`string`, `unknown`\> \| `null`; `sizeInBytes?`: `number`; `status?`: `string`; \}[] | The file's active thumbnails, custom ones included, as the asset holds them. |
| <a id="visibility"></a> `visibility` | `string`[] | - |

***

### StorageFilePlace

Where a workspace's file is: a project, a Team Chat (`chat`), a member chat, or the workspace itself.

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="id-2"></a> `id` | `string` \| `null` | The project's or Team Chat's id; null otherwise. |
| <a id="kind"></a> `kind` | `"project"` \| `"workspace"` \| `"chat"` \| `"memberChat"` | - |
| <a id="name-2"></a> `name` | `string` \| `null` | - |
| <a id="private"></a> `private` | `boolean` | In a member chat the reader is not in: its name, pictures, folder and uploader are withheld. |

***

### StorageFiles

A project's files in the order asked for. `total` and `totalBytes` are of every file matching.

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="category-1"></a> `category` | `string` \| `null` |
| <a id="files"></a> `files` | [`StorageFile`](#storagefile)[] |
| <a id="original"></a> `original` | [`StorageFilesOriginal`](#storagefilesoriginal-1) \| `null` |
| <a id="resourceid-1"></a> `resourceId` | `string` |
| <a id="resourcetype-1"></a> `resourceType` | `"project"` |
| <a id="sort"></a> `sort` | [`StorageFilesSort`](#storagefilessort-1) |
| <a id="total"></a> `total` | `number` |
| <a id="totalbytes-1"></a> `totalBytes` | `number` |

***

### StorageFilesParams

#### Extended by

- [`WorkspaceStorageFilesParams`](#workspacestoragefilesparams)

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="category-2"></a> `category?` | `string` | Only files of this category, as the breakdown names them. |
| <a id="limit"></a> `limit?` | `number` | How many to return: 50 unless given, 200 at most. |
| <a id="original-1"></a> `original?` | [`StorageFilesOriginal`](#storagefilesoriginal-1) | Only files whose original is in this state. |
| <a id="sort-1"></a> `sort?` | [`StorageFilesSort`](#storagefilessort-1) | `size` (default) is everything stored for a file; `original` is what pruning would free. |

***

### StorageRecord

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="id-3"></a> `id` | `string` |
| <a id="resourceid-2"></a> `resourceId` | `string` |
| <a id="resourcetype-2"></a> `resourceType` | [`ResourceType`](#resourcetype-4) |
| <a id="sizeinbytes"></a> `sizeInBytes` | `number` |

***

### WorkspaceStorageFile

#### Extends

- `Omit`\<[`StorageFile`](#storagefile), `"name"`\>

#### Properties

| Property | Type | Description | Inherited from |
| ------ | ------ | ------ | ------ |
| <a id="bytes-3"></a> `bytes` | `number` | - | [`StorageFile`](#storagefile).[`bytes`](#bytes-2) |
| <a id="category-3"></a> `category` | `string` | As in the breakdown: `video`, `image`, `attachment`, `convoRecording`… | [`StorageFile`](#storagefile).[`category`](#category) |
| <a id="createdat-1"></a> `createdAt` | `string` | - | [`StorageFile`](#storagefile).[`createdAt`](#createdat) |
| <a id="creator-1"></a> `creator` | \| \{ `id`: `string`; `name`: `string` \| `null`; \} \| `null` | - | [`StorageFile`](#storagefile).[`creator`](#creator) |
| <a id="folder-1"></a> `folder` | `string` \| `null` | The folders the file is in; null at the top level or with no address. | [`StorageFile`](#storagefile).[`folder`](#folder) |
| <a id="id-4"></a> `id` | `string` | - | [`StorageFile`](#storagefile).[`id`](#id-1) |
| <a id="keeporiginal-1"></a> `keepOriginal` | `boolean` | Protected from pruning. | [`StorageFile`](#storagefile).[`keepOriginal`](#keeporiginal) |
| <a id="mediatype-1"></a> `mediaType` | `string` | - | [`StorageFile`](#storagefile).[`mediaType`](#mediatype) |
| <a id="name-3"></a> `name` | `string` \| `null` | Null for a file marked `private`. | - |
| <a id="originalbytes-2"></a> `originalBytes` | `number` | The original file, where it is still stored: what pruning would free. | [`StorageFile`](#storagefile).[`originalBytes`](#originalbytes-1) |
| <a id="originalstate-1"></a> `originalState` | `string` | `stored`, `pruneRequested`, `pruning`, `pruned` or `restoring`. | [`StorageFile`](#storagefile).[`originalState`](#originalstate) |
| <a id="place"></a> `place` | [`StorageFilePlace`](#storagefileplace) | - | - |
| <a id="processedbytes-2"></a> `processedBytes` | `number` | - | [`StorageFile`](#storagefile).[`processedBytes`](#processedbytes-1) |
| <a id="thumbnails-1"></a> `thumbnails` | \{ `functionType`: `"thumbnail"` \| `"customThumbnail"`; `id?`: `string`; `keyPath`: `string`; `meta?`: `Record`\<`string`, `unknown`\> \| `null`; `sizeInBytes?`: `number`; `status?`: `string`; \}[] | The file's active thumbnails, custom ones included, as the asset holds them. | [`StorageFile`](#storagefile).[`thumbnails`](#thumbnails) |
| <a id="visibility-1"></a> `visibility` | `string`[] | - | [`StorageFile`](#storagefile).[`visibility`](#visibility) |

***

### WorkspaceStorageFiles

A workspace's files in the order asked for. `total` and `totalBytes` are of every file matching.

#### Extends

- `Omit`\<[`StorageFiles`](#storagefiles), `"resourceType"` \| `"files"`\>

#### Properties

| Property | Type | Inherited from |
| ------ | ------ | ------ |
| <a id="category-4"></a> `category` | `string` \| `null` | [`StorageFiles`](#storagefiles).[`category`](#category-1) |
| <a id="files-1"></a> `files` | [`WorkspaceStorageFile`](#workspacestoragefile)[] | - |
| <a id="original-2"></a> `original` | [`StorageFilesOriginal`](#storagefilesoriginal-1) \| `null` | [`StorageFiles`](#storagefiles).[`original`](#original) |
| <a id="project"></a> `project` | `string` \| `null` | - |
| <a id="resourceid-3"></a> `resourceId` | `string` | [`StorageFiles`](#storagefiles).[`resourceId`](#resourceid-1) |
| <a id="resourcetype-3"></a> `resourceType` | `"workspace"` | - |
| <a id="sort-2"></a> `sort` | [`StorageFilesSort`](#storagefilessort-1) | [`StorageFiles`](#storagefiles).[`sort`](#sort) |
| <a id="total-1"></a> `total` | `number` | [`StorageFiles`](#storagefiles).[`total`](#total) |
| <a id="totalbytes-2"></a> `totalBytes` | `number` | [`StorageFiles`](#storagefiles).[`totalBytes`](#totalbytes-1) |

***

### WorkspaceStorageFilesParams

#### Extends

- [`StorageFilesParams`](#storagefilesparams)

#### Properties

| Property | Type | Description | Inherited from |
| ------ | ------ | ------ | ------ |
| <a id="category-5"></a> `category?` | `string` | Only files of this category, as the breakdown names them. | [`StorageFilesParams`](#storagefilesparams).[`category`](#category-2) |
| <a id="limit-1"></a> `limit?` | `number` | How many to return: 50 unless given, 200 at most. | [`StorageFilesParams`](#storagefilesparams).[`limit`](#limit) |
| <a id="original-3"></a> `original?` | [`StorageFilesOriginal`](#storagefilesoriginal-1) | Only files whose original is in this state. | [`StorageFilesParams`](#storagefilesparams).[`original`](#original-1) |
| <a id="project-1"></a> `project?` | `string` | Only one project's files (its id), or `outside` for those in no project. | - |
| <a id="sort-3"></a> `sort?` | [`StorageFilesSort`](#storagefilessort-1) | `size` (default) is everything stored for a file; `original` is what pruning would free. | [`StorageFilesParams`](#storagefilesparams).[`sort`](#sort-1) |

## Type Aliases

### ChartDataResponse

```ts
type ChartDataResponse = ChartDataEntry[];
```

***

### ResourceType

```ts
type ResourceType = "user" | "workspace" | "project" | "chat" | "asset";
```

***

### StorageBreakdownCategoryKey

```ts
type StorageBreakdownCategoryKey = 
  | "video"
  | "audio"
  | "image"
  | "document"
  | "3d"
  | "file"
  | "convoRecording"
  | "attachment"
  | "temporary"
  | "branding"
  | "other";
```

One kind of thing using storage.

***

### StorageFilesOriginal

```ts
type StorageFilesOriginal = "stored" | "protected" | "pruning" | "restoring" | "pruned" | "none";
```

What can be said of a file's original: `stored` is stored and free to prune; `none` is a file with no separate original.

***

### StorageFilesSort

```ts
type StorageFilesSort = "size" | "original" | "processed" | "newest" | "oldest";
```

***

### StorageMethods

```ts
type StorageMethods = ReturnType<typeof default>;
```

## Functions

### default()

```ts
function default(client): {
  getStorageBreakdown: Promise<StorageBreakdown>;
  getStorageChart: Promise<ChartDataResponse>;
  getStorageFiles: Promise<StorageFiles>;
  getStorageRecord: Promise<StorageRecord>;
  getWorkspaceStorageFiles: Promise<WorkspaceStorageFiles>;
};
```

Defines storage-related methods for the NuramaClient.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `client` | [`default`](../NuramaClient.md#default) | The NuramaClient instance. |

#### Returns

An object containing the storage-related methods.

| Name | Type | Description |
| ------ | ------ | ------ |
| `getStorageBreakdown()` | (`resourceType`, `resourceId`) => `Promise`\<[`StorageBreakdown`](#storagebreakdown)\> | What a workspace's or project's storage is made of, by category. The categories add up to the figure the storage quota is checked against. Requires `canGetWorkspaceStorage` or `canGetProjectStorage` on the resource. |
| `getStorageChart()` | ( `resourceType`, `resourceId`, `params?` ) => `Promise`\<[`ChartDataResponse`](#chartdataresponse)\> | Retrieves storage usage chart data for a specific resource. Requires authentication and permission. |
| `getStorageFiles()` | (`projectId`, `params?`) => `Promise`\<[`StorageFiles`](#storagefiles)\> | A project's files, largest first unless asked otherwise. Lists the assets the storage breakdown counts. At most 200 come back; `total` and `totalBytes` are of every file matching. Requires permission to read the project's storage. |
| `getStorageRecord()` | (`resourceType`, `resourceId`) => `Promise`\<[`StorageRecord`](#storagerecord)\> | Retrieves the latest storage record for a specific resource. Requires authentication and permission. |
| `getWorkspaceStorageFiles()` | (`workspaceId`, `params?`) => `Promise`\<[`WorkspaceStorageFiles`](#workspacestoragefiles)\> | A workspace's files across its projects and outside them, largest first unless asked otherwise. Each says where it is (`place`); `project` narrows the list to one project's or, with `outside`, to those in none. A file in a member chat the reader is not in is `private` and comes without its name. At most 200 come back. Requires permission to read the workspace's storage. |
