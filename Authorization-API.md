The Authorization.Core package exposes the following classes and interfaces for controlling access to the resources of your application.

|Class / Interface|Description|
|:---|:---|
|[AppClaimRequirement Class](AppClaimRequirement-Class)|Contains the claim requirements for an authorization request.|
|[AuthorizationFailure Class](AuthorizationFailure-Class)|Describes a failure of an authorization request.|
|[AuthorizationResult Class](AuthorizationResult-Class)|Represents the result of an authorization request.|
|[IAuthorizationManager Interface](IAuthorizationManager-Interface)|Defines the methods and properties exposed by the `AuthorizationManager`|
|[IAuthorizationServices Interface](IAuthorizationServices-Interface)|Defines the service methods exposed by the `AuthorizationManager` for use by [IResourceAuthorizationHandler](IResourceAuthorizationHandler-Interface) implementations.|
|[IRequiresAuthorization Interface](IRequiresAuthorization-Interface)|Identifies a resource that requires authorization.|
|[IResourceAuthorizationHandler Interface](IResourceAuthorizationHandler-Interface)|Classes that implement this interface perform additional authorization checks for a specific resource type.|
|[ResourceAuthorizationHandlerContext Class](ResourceAuthorizationHandlerContext-Class)|Contains authorization context information for use by [IResourceAuthorizationHandler](IResourceAuthorizationHandler-Interface) implementations.|
