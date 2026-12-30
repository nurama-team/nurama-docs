[**@nurama/sdk**](../index.md)

***

[@nurama/sdk](../index.md) / routes/instance

# routes/instance

## Functions

### default()

```ts
function default(client): {
  addApprovedEmail: Promise<InstanceApprovedEmail>;
  addOwner: Promise<InstanceOwner>;
  getAccess: Promise<InstanceAccess>;
  getApprovedEmails: Promise<{
     results: InstanceApprovedEmail[];
  }>;
  getAuditLog: Promise<InstanceAuditLogPage>;
  getOverview: Promise<InstanceOverview>;
  getOwnerCandidates: Promise<{
     results: InstanceOwnerCandidate[];
  }>;
  getOwners: Promise<InstanceOwnerList>;
  getSettings: Promise<InstanceSettings>;
  getStorage: Promise<InstanceStorage>;
  getUser: Promise<InstanceUserDetail>;
  getUsers: Promise<InstancePage<InstanceUser>>;
  getWorkspaces: Promise<InstancePage<InstanceWorkspace>>;
  lockUser: Promise<InstanceUser>;
  refreshLicence: Promise<{
     licence: InstanceLicenceDetail | null;
  }>;
  removeApprovedEmail: Promise<void>;
  removeOwner: Promise<void>;
  resendUserVerification: Promise<InstanceUser>;
  resetUserMfa: Promise<InstanceUser>;
  signOutUser: Promise<InstanceUser>;
  unlockUser: Promise<InstanceUser>;
  updateSettings: Promise<InstanceSettings>;
};
```

Running a dedicated or self-hosted instance. Everything except `getAccess`
is for an owner of the instance with two-factor authentication on, in their
own session; an API key or a connected app is refused. On Nurama Prime these
answer 404.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `client` | [`default`](../NuramaClient.md#default) | The NuramaClient instance. |

#### Returns

| Name | Type | Description |
| ------ | ------ | ------ |
| `addApprovedEmail()` | (`value`) => `Promise`\<`InstanceApprovedEmail`\> | Adds an address, or a domain such as example.com. |
| `addOwner()` | (`email`) => `Promise`\<`InstanceOwner`\> | Makes the account with this email an owner. The account must already exist. |
| `getAccess()` | () => `Promise`\<`InstanceAccess`\> | Whether the signed-in person owns this instance. Always `owner: false` on Nurama Prime. |
| `getApprovedEmails()` | () => `Promise`\<\{ `results`: `InstanceApprovedEmail`[]; \}\> | The addresses and domains that may register while registration is `approved`. |
| `getAuditLog()` | (`params?`) => `Promise`\<`InstanceAuditLogPage`\> | What owners have done, newest first. Pass the last id shown as `before` for the next page. |
| `getOverview()` | () => `Promise`\<`InstanceOverview`\> | What the instance is, its licence, plan, usage and health. |
| `getOwnerCandidates()` | (`params?`) => `Promise`\<\{ `results`: `InstanceOwnerCandidate`[]; \}\> | Accounts that could be made an owner: active people who are not one already. |
| `getOwners()` | () => `Promise`\<`InstanceOwnerList`\> | - |
| `getSettings()` | () => `Promise`\<`InstanceSettings`\> | - |
| `getStorage()` | () => `Promise`\<`InstanceStorage`\> | What the instance's storage is made of, the workspaces holding the most, and what each bucket should hold. No file is named. |
| `getUser()` | (`userId`) => `Promise`\<`InstanceUserDetail`\> | One account, with the workspaces and projects it belongs to. |
| `getUsers()` | (`params?`) => `Promise`\<`InstancePage`\<`InstanceUser`\>\> | The people with an account on the instance, newest first. Bots are left out. |
| `getWorkspaces()` | (`params?`) => `Promise`\<`InstancePage`\<`InstanceWorkspace`\>\> | The workspaces on the instance, with owners, counts and size. |
| `lockUser()` | (`userId`) => `Promise`\<`InstanceUser`\> | Signs the account out everywhere and stops it signing in. Refused for your own account and for an owner. |
| `refreshLicence()` | () => `Promise`\<\{ `licence`: `InstanceLicenceDetail` \| `null`; \}\> | Fetches the instance's licence from Nurama now. Rejects when it could not be fetched. |
| `removeApprovedEmail()` | (`approvedEmailId`) => `Promise`\<`void`\> | - |
| `removeOwner()` | (`userId`) => `Promise`\<`void`\> | Refused for an owner the operator named, and for the last owner. |
| `resendUserVerification()` | (`userId`) => `Promise`\<`InstanceUser`\> | Sends the account's verification email again. Refused once the address is verified. |
| `resetUserMfa()` | (`userId`) => `Promise`\<`InstanceUser`\> | Clears the account's two-factor authentication so it can be set up again. Refused for your own account. |
| `signOutUser()` | (`userId`) => `Promise`\<`InstanceUser`\> | Signs the account out on every device; it can sign in again at once. Refused for your own account. |
| `unlockUser()` | (`userId`) => `Promise`\<`InstanceUser`\> | - |
| `updateSettings()` | (`body`) => `Promise`\<`InstanceSettings`\> | - |
