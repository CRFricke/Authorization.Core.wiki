By default, the Authorization.Core package ensures that the current user has been granted the 
claim(s) specified in an [AuthorizeAsync](IAuthorizationManager-Interface#AuthorizeAsync) method call.
Sometimes additional requirements exist for a resource.

For example, the current user must not be allowed to assign an application role they don't have 
to a different user.
This could lead to a user with both `User.Create` and `User.UpdateClaims` privileges being able 
to log in as a new user with elevated privileges.

The following section describes how to add support for these additional authorization requirements.

# Implementing a custom resource authorization handler
Resources that require additional authorization checks must implement 
the [IRequiresAuthorization](IRequiresAuthorization-Interface) interface:

```csharp
/// <summary>
/// Base class for application roles.
/// </summary>
public class AuthRole : IdentityRole, IRequiresAuthorization
{
    /// <summary>
    /// The claims that have been granted to this application role.
    /// </summary>
    public virtual ICollection<IdentityRoleClaim<string>> Claims { get; } = new List<IdentityRoleClaim<string>>();
}
```

Next, create a custom class that implements the [IResourceAuthorizationHandler](IResourceAuthorizationHandler-Interface) 
interface for the resource type. 
Perform the additional authorization checks in the 
[HandleAsync](IResourceAuthorizationHandler-Interface#HandleAsync) method.
If all the checks succeed, return [AuthorizationResult.Success()](AuthorizationResult-Class#AuthorizationResultSuccess).
Otherwise return [AuthorizationResult.Failed()](AuthorizationResult-Class#AuthorizationResultFailed)
with the AppClaims that were not satisfied.

The code below is the `ResourceAuthorizationHandler` for `AuthRoles`.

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

        // Principal.UserId() is verified before the ResourceHandler is called.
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
