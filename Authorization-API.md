# IAuthorizationManager Interface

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
|resource|Optional. If specified, the resource being checked. The supplied resource must implement the [IRequiresAuthorization](#irequiresauthorization-interface) interface.|
|claimRequirement|An [AppClaimRequirement](#appclaimrequirement-class) object that contains the claims required to access the specified resource.|

#### Returns
An `AuthorizationResult` object that indicates whether the user met the claim requirements to access the resource.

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



# IAuthorizationServices Interface
Defines the service methods exposed by the `AuthorizationManager` class.

## Methods
The following methods are defined by the `IAuthorizationServices` interface.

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



# IRequiresAuthorization Interface
Identifies a resource that requires authorization.

## Properties
The IRequiresAuthorization interface contains the following properties.

|Property|Type|Description|
|:---|:---|:---|
|Id|string|The ID (database key) of the resource requiring authorization.|
|Name|string?|The name of the resource requiring authorization.|



# IResourceAuthorizationHandler Interface
Classes that implement this interface perform additional authorization checks for a specified resource.

## Methods
The following methods are defined by the `IResourceAuthorizationHandler` interface.

|Method|Description|
|:---|:---|
|[HandleAsync](#handleasync)|Called to handle any additional authorization checks required for a resource.|

### HandleAsync
Called to handle any additional authorization checks required for a resource.

#### Syntax
```csharp
Task<AuthorizationResult> HandleAsync(ResourceAuthorizationHandlerContext context);
```

#### Parameters
|Parameter|Description|
|:---|:---|
|context|A [ResourceAuthorizationHandlerContext](#ResourceAuthorizationHandlerContext-Class) object that provides context for the authorization check.|

#### Returns
An [AuthorizationResult](#AuthorizationResult-Class) object describing the result of the authorization check.



# AppClaimRequirement Class
Contains the claim requirements for an [AuthorizeAsync](#authorizeasync) request.

## Properties
The AppClaimRequirement class contains the following properties.

|Property|Type|Description|
|:---|:---|:---|
|ClaimValues|HashSet\<string>|The claim value(s) associated with the `AuthorizeAsync` request.|

## Constructors
The AppClaimRequirement class has the following constructors.

#### Syntax
```csharp
public AppClaimRequirement(params string[] claimValues)
```

#### Parameters
|Parameter|Type|Description|
|:---|:---|:---|
|claimValues|string[]|The required claim value(s).|

#### Returns
The new `AppClaimRequirement` object.



# AuthorizationResult Class
Represents the result of an authorization request.

## Properties
The AuthorizationResult class contains the following properties.

|Property|Type|Description|
|:---|:---|:---|
|Succeeded|bool|Indicates whether an [AuthorizeAsync](#authorizeasync) request succeeded or not.|
|Failure|AuthorizationFailure?|If `Succeeded` is _false_, an [AuthorizationFailure](#authorizationfailure-class) object describing the failure; otherwise, _null_.|

## Methods
The following methods are contained in the AuthorizationResult class.

|Method|Description|
|:---|:---|
|[Success](#authorizationresultsuccess)|Returns an `AuthorizationResult` object indicating success.|
|[Failed](#authorizationresultfailed)|Returns an `AuthorizationResult` object that describes a specified failure.|
|[Elevation](#authorizationresultelevation)|Returns an `AuthorizationResult` object that describes an elevation failure.|
|[NoUserId](#authorizationresultnouserid)|Returns an `AuthorizationResult` object that describes a no UserId failure.|
|[SystemObject](#authorizationresultsystemobject)|Returns an `AuthorizationResult` object that describes a system object failure.|

### AuthorizationResult.Success
Returns an `AuthorizationResult` object indicating success.

#### Syntax
```csharp
public static AuthorizationResult Success();
```

#### Parameters
None.

#### Returns
An `AuthorizationResult` object indicating success.

### AuthorizationResult.Failed
Returns an `AuthorizationResult` object that describes a specified failure.

#### Syntax
```csharp
public static AuthorizationResult Failed(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of the required claims that were not met.|

#### Returns
An `AuthorizationResult` object that describes the specified failure.

### AuthorizationResult.Elevation
Returns an `AuthorizationResult` object indicating an attempt to elevate privileges.

#### Syntax
```csharp
public static AuthorizationResult Elevation(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of the claims that would elevate privileges.|

#### Returns
An `AuthorizationResult` object that describes the Elevation failure.

### AuthorizationResult.NoUserId
Returns an `AuthorizationResult` object indicating a failure to determine the current user.

#### Syntax
```csharp
public static AuthorizationResult NoUserId(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of the requested claims.|

#### Returns
An `AuthorizationResult` object that describes the NoUserId failure.

### AuthorizationResult.SystemObject
Returns an `AuthorizationResult` object indicating an attempt to update a system object.

#### Syntax
```csharp
public static AuthorizationResult SystemObject(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of the requested claims.|

#### Returns
An `AuthorizationResult` object that describes the SystemObject failure.



# AuthorizationFailure Class
Describes the failure of an authorization request.

## Properties
The AuthorizationFailure class contains the following properties.

|Property|Type|Description|
|:---|:---|:---|
|FailureReason|string?|A code that describes the reason for the failure.|
|FailingClaims|string[]?|The missing claims that caused request to fail.|

## Methods
The following methods are contained in the AuthorizationFailure class.

|Method|Description|
|:---|:---|
|[NotAuthorized](#authorizationfailurenotauthorized)|Returns a `AuthorizationFailure` object with a failure reason of "NotAuthorized".|
|[Elevation](#authorizationfailureelevation)|Returns a `AuthorizationFailure` object with a failure reason of "Elevation".|
|[NoUserId](#authorizationfailurenouserid)|Returns a `AuthorizationFailure` object with a failure reason of "NoUserId".|
|[SystemObject](#authorizationfailuresystemobject)|Returns a `AuthorizationFailure` object with a failure reason of "SystemObject".|

### AuthorizationFailure.NotAuthorized
Returns an `AuthorizationFailure` object with a failure reason of "NotAuthorized".

#### Syntax
```csharp
public static AuthorizationFailure NotAuthorized(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of the required claims that were not met.|

#### Returns
An `AuthorizationResult` object that describes the NotAuthorized failure.

### AuthorizationFailure.Elevation
Returns an `AuthorizationFailure` object with a failure reason of "Elevation".

#### Syntax
```csharp
public static AuthorizationFailure Elevation(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of the claims that would elevate privileges.|

#### Returns
An `AuthorizationResult` object that describes the Elevation failure.

### AuthorizationFailure.NoUserId
Returns an `AuthorizationFailure` object with a failure reason of "NoUserId".

#### Syntax
```csharp
public static AuthorizationFailure NoUserId(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of of the requested claims.|

#### Returns
An `AuthorizationResult` object that describes the NoUserId failure.

### AuthorizationFailure.SystemObject
Returns an `AuthorizationFailure` object with a failure reason of "SystemObject".

#### Syntax
```csharp
public static AuthorizationFailure SystemObject(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of of the requested claims.|

#### Returns
An `AuthorizationResult` object that describes the SystemObject failure.



# ResourceAuthorizationHandlerContext Class