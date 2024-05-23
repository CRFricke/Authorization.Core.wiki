By default, the Authorization.Core package ensures that the current user has been granted the claim(s) specified in an `AuthorizeAsync` method call.
Sometimes additional requirements exist for a resource.

For example, the current user must not be allowed to assign an application role they don't have to a different user.
This could lead to a user with both `User.Create` and `User.UpdateClaims` privileges being able to log in as a new user with elevated privileges.

The following sections describe how to add support for these additional authorization requirements.

* Ensure the resource implements the `IRequiresAuthorization` interface.
* 