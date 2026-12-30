[**@nurama/sdk**](../index.md)

***

[@nurama/sdk](../index.md) / routes/board

# routes/board

## Interfaces

### AddColumnData

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="color"></a> `color?` | `string` | - |
| <a id="description"></a> `description?` | `string` | - |
| <a id="isdefault"></a> `isDefault?` | `boolean` | - |
| <a id="name"></a> `name` | `string` | - |
| <a id="reviewerscancontribute"></a> `reviewersCanContribute?` | `boolean` | When true, reviewer-role users may create tasks in this column on a reviewer-visibility board. |
| <a id="sortorder"></a> `sortOrder?` | `number` | - |
| <a id="taskstatus"></a> `taskStatus?` | `"pending"` \| `"inProgress"` \| `"complete"` \| `"closed"` \| `null` | - |

***

### AddExistingTaskData

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="columnid"></a> `columnId?` | `string` |
| <a id="taskid"></a> `taskId` | `string` |

***

### CreateBoardData

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="columns"></a> `columns?` | \{ `color?`: `string`; `description?`: `string`; `isDefault?`: `boolean`; `name`: `string`; `sortOrder?`: `number`; `taskStatus?`: `"pending"` \| `"inProgress"` \| `"complete"` \| `"closed"` \| `null`; \}[] |
| <a id="description-1"></a> `description?` | `string` |
| <a id="name-1"></a> `name` | `string` |
| <a id="projectid"></a> `projectId` | `string` |
| <a id="visibility"></a> `visibility?` | (`"creator"` \| `"reviewer"`)[] |

***

### CreateBoardTaskData

What a new task's first message can carry: files to upload, and messages to quote.

#### Extends

- [`TaskFirstMessageInput`](#taskfirstmessageinput).[`TaskPlanningFields`](#taskplanningfields)

#### Properties

| Property | Type | Description | Inherited from |
| ------ | ------ | ------ | ------ |
| <a id="announce"></a> `announce?` | \{ `chatId`: `string`; `messageId`: `string`; \} | Optional announce flag. When supplied, after the task is created the server posts a Nu reply in `chatId` threaded under `messageId` with this task as a single taskCard and links them via TaskRelation. Mirrors the same flag on `tasks.bulkCreate`. | - |
| `announce.chatId` | `string` | - | - |
| `announce.messageId` | `string` | - | - |
| <a id="assignedtoid"></a> `assignedToId?` | `string` | - | - |
| <a id="attachmentannotations"></a> `attachmentAnnotations?` | \{ `annotations`: [`AttachmentAnnotation`](chat.md#attachmentannotation)[]; `assetId?`: `undefined`; `file`: `number`; \}[] | Marks on those files, posted with them in the first message. Each names its file by `id` in `attachments` (`{ file }`). Images only, `dot` and `path` marks. | [`TaskFirstMessageInput`](#taskfirstmessageinput).[`attachmentAnnotations`](#attachmentannotations-1) |
| <a id="attachments"></a> `attachments?` | [`FileAttachmentData`](chat.md#fileattachmentdata)[] | Files to attach while creating the task, posted as the first message in its chat. Up to 6, same shape as a chat message's attachments. | [`TaskFirstMessageInput`](#taskfirstmessageinput).[`attachments`](#attachments-1) |
| <a id="columnid-1"></a> `columnId?` | `string` | - | - |
| <a id="description-2"></a> `description?` | `string` | - | - |
| <a id="duedate"></a> `dueDate?` | `string` \| `null` | The day the task is due, YYYY-MM-DD. | [`TaskPlanningFields`](#taskplanningfields).[`dueDate`](#duedate-1) |
| <a id="priorityoptionid"></a> `priorityOptionId?` | `string` \| `null` | An option from the project's priority list (`board.getTaskOptions`). | [`TaskPlanningFields`](#taskplanningfields).[`priorityOptionId`](#priorityoptionid-1) |
| <a id="quotes"></a> `quotes?` | `string`[] | Messages to quote in that first message — typically the one the task was made from, so its files show with the task. Up to 3. | [`TaskFirstMessageInput`](#taskfirstmessageinput).[`quotes`](#quotes-1) |
| <a id="subject"></a> `subject` | `string` | - | - |
| <a id="typeoptionid"></a> `typeOptionId?` | `string` \| `null` | An option from the project's type list. | [`TaskPlanningFields`](#taskplanningfields).[`typeOptionId`](#typeoptionid-1) |

***

### CreateTaskOptionData

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="color-1"></a> `color` | `string` | One of the board column colours. |
| <a id="field"></a> `field` | `TaskOptionField` | - |
| <a id="label"></a> `label` | `string` | - |

***

### GetSimilarTasksParams

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="excludetaskid"></a> `excludeTaskId?` | `string` | A task to leave out of the results, e.g. the one whose title is being edited. |
| <a id="limit"></a> `limit?` | `number` | 1–20, default 5. |
| <a id="subject-1"></a> `subject` | `string` | The draft task title to compare against existing tasks. |

***

### LinkTaskData

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="linkedtaskid"></a> `linkedTaskId` | `string` |
| <a id="linktype"></a> `linkType?` | `"related"` \| `"blocks"` \| `"blockedBy"` \| `"duplicate"` |

***

### MoveTaskData

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="columnid-2"></a> `columnId?` | `string` | Required for same-board moves; optional when `targetBoardId` is set (server defaults to the target board's default column). |
| <a id="sortorder-1"></a> `sortOrder?` | `number` | - |
| <a id="targetboardid"></a> `targetBoardId?` | `string` | When supplied AND different from the URL `boardId`, the server performs a cross-board move — `boardId` and `columnId` are updated together. Omit for the original same-board move. |

***

### ReorderColumnsData

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="columns-1"></a> `columns` | \{ `id`: `string`; `sortOrder`: `number`; \}[] |

***

### SimilarTasksResponse

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="results"></a> `results` | `SimilarTask`[] | Best match first. Empty when nothing is close enough. |

***

### TaskFirstMessage

The first message in a new task's chat, carrying what was attached while
creating it. Present only when `attachments` or `quotes` were sent.

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="attachmentdata"></a> `attachmentData?` | \| \{ `asset?`: \{ `id`: `string`; \}; `signedUrlData?`: \{ `key`: `string`; `uploadId`: `string`; `urls`: `string`[]; \}; \}[] \| `null` | One entry per file sent, with its signed upload links (`signedUrlData`) and the asset created for it — the same shape `chat.createMessage` returns. Upload each with `asset.multipartUpload` and finish with `asset.completeUpload`. |
| <a id="error"></a> `error?` | \{ `code`: `string`; `message`: `string`; \} | The message could not be posted. The task exists. |
| `error.code` | `string` | - |
| `error.message` | `string` | - |
| <a id="messageid"></a> `messageId?` | `string` | - |
| <a id="skippedquotes"></a> `skippedQuotes?` | \{ `id`: `string`; `reason`: `string`; \}[] | Quotes left out because the quote rules did not allow them, and why. |

***

### TaskFirstMessageInput

What a new task's first message can carry: files to upload, and messages to quote.

#### Extended by

- [`CreateBoardTaskData`](#createboardtaskdata)
- [`BulkTaskDraft`](task.md#bulktaskdraft)

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="attachmentannotations-1"></a> `attachmentAnnotations?` | \{ `annotations`: [`AttachmentAnnotation`](chat.md#attachmentannotation)[]; `assetId?`: `undefined`; `file`: `number`; \}[] | Marks on those files, posted with them in the first message. Each names its file by `id` in `attachments` (`{ file }`). Images only, `dot` and `path` marks. |
| <a id="attachments-1"></a> `attachments?` | [`FileAttachmentData`](chat.md#fileattachmentdata)[] | Files to attach while creating the task, posted as the first message in its chat. Up to 6, same shape as a chat message's attachments. |
| <a id="quotes-1"></a> `quotes?` | `string`[] | Messages to quote in that first message — typically the one the task was made from, so its files show with the task. Up to 3. |

***

### TaskPlanningFields

Priority, type and due date on a task write. Each is refused unless the
project has its feature turned on (`taskPriorityEnabled`, `taskTypeEnabled`,
`taskDueDatesEnabled` in the project's settings). Null clears the value.

#### Extended by

- [`CreateBoardTaskData`](#createboardtaskdata)
- [`UpdateTaskDetailsData`](#updatetaskdetailsdata)
- [`BulkTaskDraft`](task.md#bulktaskdraft)

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="duedate-1"></a> `dueDate?` | `string` \| `null` | The day the task is due, YYYY-MM-DD. |
| <a id="priorityoptionid-1"></a> `priorityOptionId?` | `string` \| `null` | An option from the project's priority list (`board.getTaskOptions`). |
| <a id="typeoptionid-1"></a> `typeOptionId?` | `string` \| `null` | An option from the project's type list. |

***

### TaskPlanningFilters

Planning-field filters on a task list.

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="dueafter"></a> `dueAfter?` | `string` | Only tasks due on or after this day (YYYY-MM-DD). |
| <a id="duebefore"></a> `dueBefore?` | `string` | Only tasks due on or before this day (YYYY-MM-DD). |
| <a id="overdue"></a> `overdue?` | `boolean` | Only tasks due before `today` that are not complete or closed. |
| <a id="priorityoptionid-2"></a> `priorityOptionId?` | `string` | Only tasks with this priority option; 'none' for tasks with no priority. |
| <a id="today"></a> `today?` | `string` | The caller's current day (YYYY-MM-DD), for `overdue`. The server's UTC day when omitted. |
| <a id="typeoptionid-2"></a> `typeOptionId?` | `string` | Only tasks with this type option; 'none' for tasks with no type. |

***

### UpdateBoardData

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="cascade"></a> `cascade?` | `boolean` | When narrowing visibility, opt into automatic cleanup of dependent tasks, assignees, and relations. If omitted (or false) and dependents exist, the server returns 409 with a structured `errorData.blockers` payload. |
| <a id="description-3"></a> `description?` | `string` \| `null` | - |
| <a id="name-2"></a> `name?` | `string` | - |
| <a id="sortorder-2"></a> `sortOrder?` | `number` | - |
| <a id="status"></a> `status?` | `"active"` \| `"archived"` | - |
| <a id="visibility-1"></a> `visibility?` | (`"creator"` \| `"reviewer"`)[] | - |

***

### UpdateColumnData

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="color-2"></a> `color?` | `string` \| `null` | - |
| <a id="description-4"></a> `description?` | `string` \| `null` | - |
| <a id="isdefault-1"></a> `isDefault?` | `boolean` | - |
| <a id="name-3"></a> `name?` | `string` | - |
| <a id="reviewerscancontribute-1"></a> `reviewersCanContribute?` | `boolean` | When true, reviewer-role users may create tasks in this column on a reviewer-visibility board. |
| <a id="sortorder-3"></a> `sortOrder?` | `number` | - |
| <a id="taskstatus-1"></a> `taskStatus?` | `"pending"` \| `"inProgress"` \| `"complete"` \| `"closed"` \| `null` | - |

***

### UpdateTaskDetailsData

Priority, type and due date on a task write. Each is refused unless the
project has its feature turned on (`taskPriorityEnabled`, `taskTypeEnabled`,
`taskDueDatesEnabled` in the project's settings). Null clears the value.

#### Extends

- [`TaskPlanningFields`](#taskplanningfields)

#### Properties

| Property | Type | Description | Inherited from |
| ------ | ------ | ------ | ------ |
| <a id="assignedtoid-1"></a> `assignedToId?` | `string` \| `null` | - | - |
| <a id="description-5"></a> `description?` | `string` \| `null` | - | - |
| <a id="duedate-2"></a> `dueDate?` | `string` \| `null` | The day the task is due, YYYY-MM-DD. | [`TaskPlanningFields`](#taskplanningfields).[`dueDate`](#duedate-1) |
| <a id="priorityoptionid-3"></a> `priorityOptionId?` | `string` \| `null` | An option from the project's priority list (`board.getTaskOptions`). | [`TaskPlanningFields`](#taskplanningfields).[`priorityOptionId`](#priorityoptionid-1) |
| <a id="subject-2"></a> `subject?` | `string` | - | - |
| <a id="typeoptionid-3"></a> `typeOptionId?` | `string` \| `null` | An option from the project's type list. | [`TaskPlanningFields`](#taskplanningfields).[`typeOptionId`](#typeoptionid-1) |

***

### UpdateTaskOptionData

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="color-3"></a> `color?` | `string` |
| <a id="label-1"></a> `label?` | `string` |

## Type Aliases

### CreatedBoardTask

```ts
type CreatedBoardTask = Task & {
  firstMessage?: TaskFirstMessage;
  similarTasks?: SimilarTask[];
};
```

#### Type Declaration

| Name | Type |
| ------ | ------ |
| `firstMessage?` | [`TaskFirstMessage`](#taskfirstmessage) |
| `similarTasks?` | `SimilarTask`[] |

## Functions

### default()

```ts
function default(client): {
  addColumn: Promise<BoardColumn>;
  addExistingTaskToBoard: Promise<Task>;
  createBoard: Promise<Board>;
  createBoardTask: Promise<CreatedBoardTask>;
  createTaskOption: Promise<TaskFieldOption>;
  deleteBoard: Promise<{
     deletedTaskIds: string[];
     disposition: string;
     message: string;
     reassignedTaskIds: string[];
  }>;
  deleteColumn: Promise<void>;
  deleteTaskOption: Promise<{
     archived: boolean;
  }>;
  followBoard: Promise<Board>;
  getBoard: Promise<BoardWithTasks>;
  getBoardTasks: Promise<Task[]>;
  getProjectBoards: Promise<Board[]>;
  getProjectTasks: Promise<any>;
  getSimilarTasks: Promise<SimilarTasksResponse>;
  getTaskOptions: Promise<{
     results: TaskFieldOption[];
  }>;
  moveTask: Promise<Task>;
  removeTaskFromBoard: Promise<Task>;
  reorderColumns: Promise<BoardColumn[]>;
  reorderTaskOptions: Promise<{
     results: TaskFieldOption[];
  }>;
  tagBoard: Promise<Board>;
  unfollowBoard: Promise<Board>;
  untagBoard: Promise<Board>;
  updateBoard: Promise<Board>;
  updateColumn: Promise<BoardColumn>;
  updateTaskOption: Promise<TaskFieldOption>;
};
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `client` | [`default`](../NuramaClient.md#default) |

#### Returns

| Name | Type | Description |
| ------ | ------ | ------ |
| `addColumn()` | (`boardId`, `data`) => `Promise`\<`BoardColumn`\> | Add a column to a board. Appended at the end unless `sortOrder` is provided. |
| `addExistingTaskToBoard()` | (`boardId`, `data`) => `Promise`\<`Task`\> | Attach an existing project task to a board (no new task is created). |
| `createBoard()` | (`data`) => `Promise`\<`Board`\> | Create a new board inside a project. If `columns` are omitted the server seeds the standard four-column layout. |
| `createBoardTask()` | (`boardId`, `data`) => `Promise`\<[`CreatedBoardTask`](#createdboardtask)\> | Create a task directly on a board. When `announce` is supplied the server also posts a Nu reply in the named chat threaded under the given message, with this task linked via TaskRelation. The returned task carries `similarTasks`: existing tasks it looks like. To warn before creating, call `getSimilarTasks` first. |
| `createTaskOption()` | (`projectId`, `data`) => `Promise`\<`TaskFieldOption`\> | Add an option at the bottom of a field's list. A label that was removed earlier and is still shown on old tasks is brought back. |
| `deleteBoard()` | (`boardId`, `body?`) => `Promise`\<\{ `deletedTaskIds`: `string`[]; `disposition`: `string`; `message`: `string`; `reassignedTaskIds`: `string`[]; \}\> | Delete a board. `disposition` controls what happens to its tasks: `unassign` (default — tasks survive boardless), `delete`, or `reassign` to another board/column. |
| `deleteColumn()` | ( `boardId`, `columnId`, `targetColumnId?` ) => `Promise`\<`void`\> | Delete a column. If the column holds tasks, pass `targetColumnId` to move them; otherwise the call fails. |
| `deleteTaskOption()` | (`projectId`, `optionId`) => `Promise`\<\{ `archived`: `boolean`; \}\> | Remove an option from its list. One that tasks still use is archived (`archived: true` in the result) and stays on those tasks. |
| `followBoard()` | (`boardId`) => `Promise`\<`Board`\> | Follow a board to receive notifications about its tasks. |
| `getBoard()` | (`boardId`) => `Promise`\<`BoardWithTasks`\> | Fetch a board with its columns and tasks populated. |
| `getBoardTasks()` | (`boardId`, `params?`) => `Promise`\<`Task`[]\> | List tasks on a board, optionally narrowed by column / assignee / tag / status / search. |
| `getProjectBoards()` | (`projectId`, `params?`) => `Promise`\<`Board`[]\> | List boards in a project. Filters by visibility, free-text search, and tag ids. |
| `getProjectTasks()` | (`projectId`, `params?`) => `Promise`\<`any`\> | List every task in a project across all boards. Use `boardId: 'unassigned'` to fetch only tasks not yet placed on a board. |
| `getSimilarTasks()` | (`projectId`, `params`) => `Promise`\<[`SimilarTasksResponse`](#similartasksresponse)\> | Duplicate detection for task creation: the tasks already on the project's boards whose title looks like `subject`, best match first. Matches on stemmed words and spelling, with no AI. Searches every board the caller can see. Advisory — creating a task is never blocked. |
| `getTaskOptions()` | (`projectId`, `params?`) => `Promise`\<\{ `results`: `TaskFieldOption`[]; \}\> | A project's option lists for the optional task fields priority and type, in the order the team gave them. A list is filled from a default set the first time its feature is turned on in the project's settings. |
| `moveTask()` | ( `boardId`, `taskId`, `data` ) => `Promise`\<`Task`\> | Move a task to a different column on the same board. |
| `removeTaskFromBoard()` | (`boardId`, `taskId`) => `Promise`\<`Task`\> | Detach a task from a board. The task itself is preserved as boardless. |
| `reorderColumns()` | (`boardId`, `data`) => `Promise`\<`BoardColumn`[]\> | Reorder a board's columns. The request must include every column id. |
| `reorderTaskOptions()` | (`projectId`, `data`) => `Promise`\<\{ `results`: `TaskFieldOption`[]; \}\> | Put a field's list in a new order. `optionIds` names every option of the field that is not archived, top to bottom; for priority the top one is the most urgent. |
| `tagBoard()` | (`boardId`, `tagId`) => `Promise`\<`Board`\> | Attach a tag to a board. |
| `unfollowBoard()` | (`boardId`) => `Promise`\<`Board`\> | Stop following a board. |
| `untagBoard()` | (`boardId`, `tagId`) => `Promise`\<`Board`\> | Detach a tag from a board. |
| `updateBoard()` | (`boardId`, `data`) => `Promise`\<`Board`\> | Update a board's metadata. Set `cascade: true` to opt into automatic cleanup of dependent tasks when narrowing visibility; otherwise the server returns 409 with a `blockers` payload. |
| `updateColumn()` | ( `boardId`, `columnId`, `data` ) => `Promise`\<`BoardColumn`\> | Update column metadata (name, color, task-status mapping, etc.). |
| `updateTaskOption()` | ( `projectId`, `optionId`, `data` ) => `Promise`\<`TaskFieldOption`\> | Rename or recolour a task option. |
