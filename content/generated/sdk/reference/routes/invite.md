[**@nurama/sdk**](../index.md)

***

[@nurama/sdk](../index.md) / routes/invite

# routes/invite

## Interfaces

### GetInvitesToResourceParams

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="status"></a> `status?` | [`InviteStatus`](#invitestatus) \| [`InviteStatus`](#invitestatus)[] |

***

### GetUsersInvitesParams

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="invitetype"></a> `inviteType?` | `"all"` \| `"inviter"` \| `"invitee"` |
| <a id="status-1"></a> `status?` | [`InviteStatus`](#invitestatus) \| [`InviteStatus`](#invitestatus)[] |

***

### InviteUserToResourceData

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="additionalroles"></a> `additionalRoles?` | `string`[] | Optional workspace-level roles granted alongside the primary role (subset of the backend `additionalRoles`, e.g. workspaceChatMember, workspaceAdmin). Applied to the workspace membership on accept. |
| <a id="inviteeemail"></a> `inviteeEmail` | `string` | - |
| <a id="resourceid"></a> `resourceId` | `string` | - |
| <a id="resourcetype"></a> `resourceType` | `string` | - |
| <a id="role"></a> `role` | `string` | - |

***

### PublicInvite

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="additionalroles-1"></a> `additionalRoles` | `string`[] | - |
| <a id="createdat"></a> `createdAt?` | `number` | - |
| <a id="expired"></a> `expired` | `boolean` | An active invite past `expires` (status stays `active`). |
| <a id="expires"></a> `expires` | `string` | - |
| <a id="id"></a> `id` | `string` | - |
| <a id="inviteeemail-1"></a> `inviteeEmail` | `string` | - |
| <a id="inviter"></a> `inviter?` | \| `string` \| \{ `avatar?`: `unknown`; `color?`: `string`; `displayName?`: `string`; `firstName?`: `string`; `id`: `string`; `lastName?`: `string`; \} | The inviter's public profile (or their id if they've gone). |
| <a id="inviterid"></a> `inviterId` | `string` | - |
| <a id="resource"></a> `resource` | [`PublicInviteResource`](#publicinviteresource-1) \| `null` | - |
| <a id="resourceid-1"></a> `resourceId` | `string` | - |
| <a id="resourcetype-1"></a> `resourceType` | `"project"` \| `"workspace"` | - |
| <a id="role-1"></a> `role` | `string` | - |
| <a id="status-2"></a> `status` | `"active"` \| `"cancelled"` \| `"accepted"` | - |

***

### PublicInviteResource

What `getInviteById` returns: the invite as its link shows it, to anyone who has the link.

#### Properties

| Property | Type | Description |
| ------ | ------ | ------ |
| <a id="color"></a> `color?` | `string` | - |
| <a id="id-1"></a> `id` | `string` | - |
| <a id="logo"></a> `logo?` | `unknown` | - |
| <a id="name"></a> `name` | `string` | - |
| <a id="slug"></a> `slug?` | `string` | - |
| <a id="workspace"></a> `workspace?` | [`PublicInviteResource`](#publicinviteresource-1) \| `null` | - |
| <a id="workspaceid"></a> `workspaceId?` | `string` | A project's workspace. |

## Type Aliases

### AcceptInviteResponse

```ts
type AcceptInviteResponse = {
  invite: Invite;
  membership: Membership;
};
```

#### Properties

| Property | Type |
| ------ | ------ |
| <a id="invite"></a> `invite` | `Invite` |
| <a id="membership"></a> `membership` | `Membership` |

***

### InviteResponse

```ts
type InviteResponse = Invite;
```

***

### InviteStatus

```ts
type InviteStatus = "active" | "canceled" | "accepted";
```

***

### PaginatedInvitesResponse

```ts
type PaginatedInvitesResponse = 
  | PaginatedResponse<Invite>
  | {
  invitee: Invite[];
  inviter: Invite[];
}
  | Invite[];
```

***

### PaginatedResponse

```ts
type PaginatedResponse<T> = PaginatedResult | CursorPaginatedResult & {
  results?: T[];
};
```

#### Type Declaration

| Name | Type |
| ------ | ------ |
| `results?` | `T`[] |

#### Type Parameters

| Type Parameter |
| ------ |
| `T` |

## Functions

### default()

```ts
function default(client): {
  acceptInvite: Promise<AcceptInviteResponse>;
  cancelInvite: Promise<Invite>;
  getInviteById: Promise<Invite>;
  getInvites: Promise<PaginatedInvitesResponse>;
  getInvitesForResource: Promise<Invite[]>;
  inviteUser: Promise<Invite>;
  requestNewInvite: Promise<{
     kind: "renewal" | "address";
  }>;
  resendInvite: Promise<Invite>;
};
```

Defines invite-related methods for the NuramaClient.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `client` | [`default`](../NuramaClient.md#default) | The NuramaClient instance. |

#### Returns

An object containing the invite-related methods.

| Name | Type | Description |
| ------ | ------ | ------ |
| `acceptInvite()` | (`inviteId`) => `Promise`\<[`AcceptInviteResponse`](#acceptinviteresponse)\> | Accept an invite for the authenticated user. Creates the membership. |
| `cancelInvite()` | (`inviteId`) => `Promise`\<`Invite`\> | Revoke a pending invite. |
| `getInviteById()` | (`inviteId`) => `Promise`\<`Invite`\> | Look up an invite by id. Public — no auth — so the recipient can preview the invite (target resource, role, inviter) before signing up or logging in. |
| `getInvites()` | (`params?`) => `Promise`\<[`PaginatedInvitesResponse`](#paginatedinvitesresponse)\> | List invites the current user has issued (pending, accepted, expired). |
| `getInvitesForResource()` | (`resourceId`, `params?`) => `Promise`\<`Invite`[]\> | List pending invites attached to a workspace or project resource. |
| `inviteUser()` | (`data`) => `Promise`\<`Invite`\> | Invite a user (by email) to a workspace or project at a given role. Triggers an invitation email; the recipient accepts via the link. |
| `requestNewInvite()` | (`inviteId`) => `Promise`\<\{ `kind`: `"renewal"` \| `"address"`; \}\> | Ask the inviter for a new invite: this one expired (`renewal`), or the signed-in user has a different address (`address`). Public, so it works before signing in; sends the JWT when there is one. At most one email per invite a day. |
| `resendInvite()` | (`inviteId`) => `Promise`\<`Invite`\> | Re-send a pending invite email (does not extend or reissue the token). |
