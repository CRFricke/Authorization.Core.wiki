The `IAuthorizationServices` interface defines the service methods exposed by the `AuthorizationManager` for use by 
[IResourceAuthorizationHandler](IResourceAuthorizationHandler-Interface) implementations.

## Methods
The following methods are defined by the.

|Method|Description|
|:---|:---|
|[GetRoleClaimsAsync](#getroleclaimsasync)|Returns the claims associated with the specified Roles.|
|[GetUserRolesAsync](#getuserrolesasync)|Returns the IDs of any Roles assigned to the specified user.|

### GetRoleClaimsAsync
Returns the claims associated with the specified Roles.

#### Syntax
```csharp
Task<HashSet<string>> GetRoleClaimsAsync(string roleId);
Task<HashSet<string>> GetRoleClaimsAsync(HashSet<string> roleIds);
```

#### Parameters
|Parameter|Description|
|:---|:---|
|roleId|The ID (database key) of the Role whose claims are to be retrieved.|
|roleIds|A `HashSet` containing the IDs of the Roles whose claims are to be retrieved.|

#### Returns
A `HashSet` containing the claims associated with the specified Roles.

### GetUserRolesAsync
Returns the IDs of any Roles assigned to the specified user.

#### Syntax
```csharp
Task<HashSet<string>> GetUserRolesAsync(string userId);
```

#### Parameters
|Parameter|Description|
|:---|:---|
|userId|The Id (database key) of the user whose Role IDs are to be returned.|

#### Returns
A `HashSet` containing the IDs of the Roles assigned to the specified user.

