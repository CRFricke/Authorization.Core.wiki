Contains authorization context information for use by 
[IResourceAuthorizationHandler](IResourceAuthorizationHandler-Interface) implementations.

## Constructors
The `ResourceAuthorizationHandlerContext` class has the following constructor.

#### Syntax
```csharp
internal ResourceAuthorizationHandlerContext(
    IAuthorizationServices authorizationServices,
    IRequiresAuthorization resource,
    ClaimsPrincipal principal,
    AppClaimRequirement claimRequirements
    )
```

#### Parameters
|Parameter|Type|Description|
|:---|:---|:---|
|authorizationServices|[IAuthorizationServices](IAuthorizationServices-Interface)|The services exposed by the `AuthorizationManager`.|
|resource|[IRequiresAuthorization](IRequiresAuthorization-Interface)|The resource going through authorization.|
|principal|`ClaimsPrincipal`|Identifies the user attempting to access the resource.|
|claimRequirements|[AppClaimRequirement](AppClaimRequirement-Class)|The claims required for authorization.|

#### Returns
The new `ResourceAuthorizationHandlerContext` object.

## Properties
The `ResourceAuthorizationHandlerContext` class contains the following properties.

|Property|Type|Description|
|:---|:---|:---|
|AuthorizationServices|[IAuthorizationServices](IAuthorizationServices-Interface)|The services exposed by the `AuthorizationManager`.|
|Resource|[IRequiresAuthorization](IRequiresAuthorization-Interface)|The resource going through authorization.|
|Principal|`ClaimsPrincipal`|Identifies the user attempting to access the resource.|
|ClaimRequirements|[AppClaimRequirement](AppClaimRequirement-Class)|The claims required for authorization.|
