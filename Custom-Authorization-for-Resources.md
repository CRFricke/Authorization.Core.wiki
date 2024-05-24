By default, the Authorization.Core package ensures that the current user has been granted the 
claim(s) specified in an [AuthorizeAsync](IAuthorizationManager-Interface#AuthorizeAsync) method call.
Sometimes additional requirements exist for a resource.

For example, the current user must not be allowed to assign an application claim they don't have 
to an application role.
This could lead to the current user having elevated privileges.

The following section describes how to add support for these additional authorization requirements.

# Implementing a custom resource authorization handler
Resources that require additional authorization checks must implement 
the [IRequiresAuthorization](IRequiresAuthorization-Interface) interface:

```csharp
/// <summary>
/// Base class for application roles.
/// </summary>
public class AuthRole : IdentityRole, IRequiresAuthorization
{ }
```

Next, create a custom class that implements the [IResourceAuthorizationHandler](IResourceAuthorizationHandler-Interface) 
interface for the resource type. 
Perform the additional authorization checks in the 
[HandleAsync](IResourceAuthorizationHandler-Interface#HandleAsync) method.
If all the checks succeed, return [AuthorizationResult.Success()](AuthorizationResult-Class#AuthorizationResultSuccess).
Otherwise return [AuthorizationResult.Failed()](AuthorizationResult-Class#AuthorizationResultFailed)
with the AppClaims that were not satisfied.

The code below is the `ResourceAuthorizationHandler` for `AuthRole` entity resources.

```csharp
public class RoleAuthorizationHandler<TRole> : IResourceAuthorizationHandler<TRole>
    where TRole : AuthRole, new()
{
    ///<inheritdoc/>
    public async Task<AuthorizationResult> HandleAsync(ResourceAuthorizationHandlerContext context)
    {
        ArgumentNullException.ThrowIfNull(context);

        if (context.ClaimRequirements.ClaimValues.Contains(SysClaims.Role.Delete))
        {
            // Nothing to check if the Role is being deleted (we've already 
            // checked that the user has the 'Role.Delete' claim).
            return AuthorizationResult.Success();
        }

        if (context.Resource is null || context.Resource is not TRole role)
        {
            return AuthorizationResult.Success();
        }

        // Principal.UserId() is verified before the ResourceAuthorizationHandler is called.
        var principalId = context.Principal.UserId()!;

        var principalRoles = await context.AuthorizationServices.GetUserRolesAsync(principalId);
        if (principalRoles.Contains(SysGuids.Role.Administrator))
        {
            return AuthorizationResult.Success();
        }

        var principalClaims = await context.AuthorizationServices.GetRoleClaimsAsync(principalRoles);
        var roleClaims = await context.AuthorizationServices.GetRoleClaimsAsync(role.Id);

        if (roleClaims.IsSubsetOf(principalClaims))
        {
            return AuthorizationResult.Success();
        }

        return AuthorizationResult.Elevation(
            roleClaims.Except(principalClaims)
            );
    }
}
```

Finally, you register the `ResourceAuthorizationHandler` in Startup.cs (Program.cs in .Net 6.0+)

```csharp
    var roleType = builder.RoleType ?? typeof(AuthRole);

    builder.Services.AddSingleton(
        typeof(IResourceAuthorizationHandler<>).MakeGenericType(roleType),
        typeof(RoleAuthorizationHandler<>).MakeGenericType(roleType)
        );
```