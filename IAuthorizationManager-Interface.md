The Authorization.Core package exposes the `IAuthorizationManager` interface which defines the following API methods and properties for controlling access to the resources of your application.

## Properties
The following properties are defined by the `IAuthorizationManager` interface.

|Property|Type|Description|
|:---|:---|:---|
|DefinedClaims|List\<string>|Returns a list of all claims defined by the application.|
|DefinedGuids|List\<string>|Returns a list of all `Guids` defined by the application.|

## Methods
The following methods are defined by the `IAuthorizationManager` interface.

|Method|Description|
|:---|:---|
|[AuthorizeAsync](#authorizeasync)|Returns an `AuthorizationResult` object that indicates whether the specified user has the claims required to access a specified application resource.|
|[IsAuthorizedAsync](#isauthorizedasync)|Returns an indication of whether the specified user has been granted the specified claims.|
|[RefreshUser](#refreshuser)|Removes the `UserRoleCache` entry of the specified user.|
|[RefreshRole](#refreshrole)|Removes the `RoleClaimCache` entry of the specified role.|

### AuthorizeAsync
Returns an `AuthorizationResult` object that indicates whether the user associated with the specified `ClaimsPrincipal` has the claims required to access a specified application resource. If no resource is specified, the method just verifies that the specified `ClaimsPrincipal` has been granted the specified claims.

#### Syntax
```csharp
Task<AuthorizationResult> AuthorizeAsync(ClaimsPrincipal principal, AppClaimRequirement claimRequirement);
Task<AuthorizationResult> AuthorizeAsync(ClaimsPrincipal principal, object resource, AppClaimRequirement claimRequirement);
```
#### Parameters
|Parameter|Description|
|:---|:---|
|principal|A `ClaimsPrincipal` object representing the user being checked.|
|resource|Optional. If specified, the resource being checked. The supplied resource must implement the [IRequiresAuthorization](IRequiresAuthorization-Interface) interface.|
|claimRequirement|An [AppClaimRequirement](AppClaimRequirement-Class) object that contains the claims required to access the specified resource.|

#### Returns
An [AuthorizationResult](AuthorizationResult-Class) object that indicates whether the user met the claim requirements to access the resource.

### IsAuthorizedAsync
Returns an indication of whether the specified `ClaimsPrincipal` has been granted the specified claims.

#### Syntax
```csharp
Task<bool> IsAuthorizedAsync(ClaimsPrincipal principal, params string[] requiredClaims);
```

#### Parameters
|Parameter|Description|
|:---|:---|
|principal|A `ClaimsPrincipal` object representing the user being checked.|
|requiredClaims|The claims required for authorization to be granted.|

#### Returns
_true_, if the user has the required claims; otherwise, _false_.

### RefreshUser
Removes the `UserRoleCache` entry of the specified user. It will be reloaded the next time it is required.

#### Syntax
```csharp
void RefreshUser(string userId);
```

#### Parameters
|Parameter|Description|
|:---|:---|
|userId|The ID of the User whose `UserRoleCache` entry is to be removed.|

### RefreshRole
Removes the `RoleClaimCache` entry of the specified role. It will be reloaded the next time it is required.

#### Syntax
```csharp
void RefreshRole(string roleId);
```

#### Parameters
|Parameter|Description|
|:---|:---|
|roleId|The ID of the Role whose `RoleClaimCache` entry is to be removed.|
