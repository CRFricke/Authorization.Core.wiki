The Authorization.Core package exposes the `IAuthorizationManager` interface which defines the following API methods and properties for controlling access to the resources of your application.

## Methods

|**Method**|**Description**|
|:---|:---|
|[AuthorizeAsync](#authorizeasync)|Returns an `AuthorizationResult` object that indicates whether the specified `ClaimsPrincipal` meets the specified claim requirements to access a specified resource.|
|IsAuthorizedAsync|Returns an indication of whether the specified `ClaimsPrincipal` meets the specified claim requirements.|
|RefreshUser|Removes the `UserRoleCache` entry of the specified user.|
|RefreshRole|Removes the `RoleClaimCache` entry of the specified role.|

## Properties

|**Property**|**Description**|
|:---|:---|
|DefinedClaims|Returns a list of all claims defined by the application.|
|DefinedGuids|Returns a list of all `Guids` defined by the application.|

# AuthorizeAsync

Returns an `AuthorizationResult` object that indicates whether the specified `ClaimsPrincipal` meets the specified claim requirements to access a specified resource. If no resource is specified, the method just verifies that the specified `ClaimsPrincipal` has been granted the specified claims.

## Syntax
```csharp
Task<AuthorizationResult> AuthorizeAsync(ClaimsPrincipal principal, AppClaimRequirement claimRequirement);
Task<AuthorizationResult> AuthorizeAsync(ClaimsPrincipal principal, object resource, AppClaimRequirement claimRequirement);
```
## Parameters
|Parameter|Description|
|:---|:---|
|principal|A `ClaimsPrincipal` object representing the authenticated user being checked.|
|resource|Optional. If specified, the resource being checked.|
|claimRequirement|An `AppClaimRequirement` object that contains the claims required to access the specified resource.|

## Returns
An `AuthorizationResult` object that indicates whether the user met the claim requirements to access the resource.

