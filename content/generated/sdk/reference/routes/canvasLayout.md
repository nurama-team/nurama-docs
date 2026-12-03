[**@nurama/sdk**](../index.md)

***

[@nurama/sdk](../index.md) / routes/canvasLayout

# routes/canvasLayout

## Interfaces

### CanvasLayoutAssetsParams

Filters for a canvas's asset listing; the asset listing's own.

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="mediatypes"></a> `mediaTypes?` | `string`[] |
| <a id="namesearch"></a> `nameSearch?` | `string` |
| <a id="resourcetags"></a> `resourceTags?` | `string`[] |

***

### UpdateCanvasLayoutData

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="name"></a> `name?` | `string` \| `null` |
| <a id="settings"></a> `settings?` | `CanvasLayoutSettings` |

## Type Aliases

### CanvasLayoutAssetsResponse

```ts
type CanvasLayoutAssetsResponse = PaginatedResult | CursorPaginatedResult & {
  results: FileSystem[];
};
```

A page of a canvas's assets: the asset listing's own shape.

#### Type Declaration

| Name | Type |
| ------ | ------ |
| `results` | `FileSystem`[] |

## Functions

### default()

```ts
function default(client): {
  addCanvasLayoutAssets: Promise<AddCanvasLayoutAssetsResponse>;
  applyCanvasLayoutOps: Promise<CanvasLayoutOpsResponse>;
  clearCanvasLayoutPlaceholders: Promise<RemoveCanvasLayoutItemsResponse>;
  getCanvasLayout: Promise<CanvasLayoutResponse>;
  getCanvasLayoutAssets: Promise<CanvasLayoutAssetsResponse>;
  getProjectCanvasLayout: Promise<CanvasLayoutResponse>;
  removeCanvasLayoutAssets: Promise<RemoveCanvasLayoutItemsResponse>;
  updateCanvasLayout: Promise<{
     canvas: CanvasLayout;
  }>;
};
```

Canvas Layout methods: a project side's shared board (the Creator Canvas and
the Reviewer Canvas).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `client` | [`default`](../NuramaClient.md#default) | The NuramaClient instance. |

#### Returns

An object containing the canvas layout methods.

| Name | Type | Description |
| ------ | ------ | ------ |
| `addCanvasLayoutAssets()` | (`canvasLayoutId`, `data`) => `Promise`\<`AddCanvasLayoutAssetsResponse`\> | Puts assets on a canvas. Each gets a tile, placed as one block beside what is already there or at `at`. Anything not added is in `skipped`. |
| `applyCanvasLayoutOps()` | (`canvasLayoutId`, `ops`) => `Promise`\<`CanvasLayoutOpsResponse`\> | Applies a batch of layout changes: move, resize, restack, caption. |
| `clearCanvasLayoutPlaceholders()` | (`canvasLayoutId`, `itemIds?`) => `Promise`\<`RemoveCanvasLayoutItemsResponse`\> | Clears the placeholders left by assets deleted or unpublished elsewhere. |
| `getCanvasLayout()` | (`canvasLayoutId`) => `Promise`\<`CanvasLayoutResponse`\> | Gets a canvas and everything placed on it. |
| `getCanvasLayoutAssets()` | (`canvasLayoutId`, `params?`) => `Promise`\<[`CanvasLayoutAssetsResponse`](#canvaslayoutassetsresponse)\> | Lists every asset on a canvas, in the shape every asset listing returns. |
| `getProjectCanvasLayout()` | (`projectId`, `visibility`) => `Promise`\<`CanvasLayoutResponse`\> | Opens a project side's canvas, creating it the first time. |
| `removeCanvasLayoutAssets()` | (`canvasLayoutId`, `itemIds`) => `Promise`\<`RemoveCanvasLayoutItemsResponse`\> | Takes tiles off a canvas. The assets are untouched and no placeholder is left. |
| `updateCanvasLayout()` | (`canvasLayoutId`, `data`) => `Promise`\<\{ `canvas`: `CanvasLayout`; \}\> | Renames a canvas or changes its settings. |
