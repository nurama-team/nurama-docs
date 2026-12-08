[**@nurama/sdk**](../index.md)

***

[@nurama/sdk](../index.md) / routes/tag

# routes/tag

## Interfaces

### CreateTagData

Data required to create a new tag

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="allowsimilar"></a> `allowSimilar?` | `boolean` | A name another tag of the same owner already has is always refused, with a `tagSlugExists` error (400) whose `errorData.existing` is that tag. Create the tag although one with a similar name exists. Without it such a name is refused with a `tagSimilarExists` error (409) whose `errorData.similar` lists the tags it resembles. |
| <a id="color"></a> `color?` | `string` | Optional hex color code for the tag. If not provided, a color will be assigned automatically |
| <a id="groupid"></a> `groupId?` | `string` | The group to file the tag under: one of the same owner's. |
| <a id="name"></a> `name` | `string` | The name of the tag |
| <a id="ownerresourceid"></a> `ownerResourceId` | `string` | The ID of the resource that will own this tag |
| <a id="ownerresourcetype"></a> `ownerResourceType` | `TagOwnerResourceType` | The type of resource that will own this tag |

***

### CreateTagGroupData

Data for creating a tag group

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="name-1"></a> `name` | `string` | - |
| <a id="ownerresourceid-1"></a> `ownerResourceId` | `string` | - |
| <a id="ownerresourcetype-1"></a> `ownerResourceType` | `TagOwnerResourceType` | 'workspace' or 'project': wherever a tag may be owned. |
| <a id="singletag"></a> `singleTag?` | `boolean` | Allow only one of the group's tags on an item. Off unless set. |
| <a id="usedon"></a> `usedOn?` | `TagKind`[] | The kinds of thing the group's tags may be put on. Leave out, or empty, for everything. |

***

### GetTagsParams

Parameters for getting tags for a resource

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="name-2"></a> `name?` | `string` | Filter tags by partial name match (case-insensitive) |
| <a id="sortby"></a> `sortBy?` | `"createdAt"` \| `"updatedAt"` \| `"name"` | Sort tags by field |

***

### UpdateTagData

Data for updating an existing tag

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="allowsimilar-1"></a> `allowSimilar?` | `boolean` | Keep the new name although a tag with a similar one exists. See `CreateTagData.allowSimilar`. |
| <a id="color-1"></a> `color?` | `string` | The new hex color code for the tag |
| <a id="groupid-1"></a> `groupId?` | `string` \| `null` | Another group of the same owner, or null to take the tag out of its group. |
| <a id="name-3"></a> `name?` | `string` | The new name for the tag |

***

### UpdateTagGroupData

Data for updating a tag group

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="name-4"></a> `name?` | `string` | - |
| <a id="position"></a> `position?` | `number` | Order among the owner's groups, lowest first. |
| <a id="singletag-1"></a> `singleTag?` | `boolean` | Allow only one of the group's tags on an item. Changes no item already tagged. |
| <a id="usedon-1"></a> `usedOn?` | `TagKind`[] | The kinds of thing the group's tags may be put on; empty for everything. Takes no tag off anything. |

## Type Aliases

### Tags

```ts
type Tags = Tag[];
```

Array of tags

## Functions

### default()

```ts
function default(client): {
  createTag: Promise<Tag>;
  createTagGroup: Promise<TagGroup>;
  deleteTag: Promise<Tag>;
  deleteTagGroup: Promise<TagGroup>;
  getTagGroups: Promise<TagGroup[]>;
  getTags: Promise<Tags>;
  updateTag: Promise<Tag>;
  updateTagGroup: Promise<TagGroup>;
};
```

Defines tag-related methods for the NuramaClient.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `client` | [`default`](../NuramaClient.md#default) | The NuramaClient instance. |

#### Returns

An object containing the tag-related methods.

| Name | Type | Description |
| ------ | ------ | ------ |
| `createTag()` | (`tagData`) => `Promise`\<`Tag`\> | Creates a new tag for a specific resource. |
| `createTagGroup()` | (`groupData`) => `Promise`\<`TagGroup`\> | Creates a tag group for a workspace or project, placed after its existing groups. |
| `deleteTag()` | (`tagId`) => `Promise`\<`Tag`\> | Deletes a tag permanently. |
| `deleteTagGroup()` | (`groupId`) => `Promise`\<`TagGroup`\> | Deletes a tag group. Its tags are kept and become ungrouped. |
| `getTagGroups()` | (`ownerResourceType`, `ownerResourceId`) => `Promise`\<`TagGroup`[]\> | Gets a workspace's or project's tag groups in display order, each with its tag count. Which group a tag is in is on the tag (`groupId`). |
| `getTags()` | ( `ownerResourceType`, `ownerResourceId`, `params?` ) => `Promise`\<[`Tags`](#tags)\> | Retrieves all tags for a specific resource. |
| `updateTag()` | (`tagId`, `updateData`) => `Promise`\<`Tag`\> | Updates an existing tag. |
| `updateTagGroup()` | (`groupId`, `updateData`) => `Promise`\<`TagGroup`\> | Renames a tag group or moves it among its owner's groups. |
