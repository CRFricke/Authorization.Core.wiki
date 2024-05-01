The Role Management page is the landing page for all Role management functions.

The default Area for the page is `Authorization`, however it can be changed by specifying a different 
value for the `options.FriendlyAreaName` property of the `AddAuthorizationCoreUI` clause 
as described in [Update Startup.cs](Installing-the-Authorization.Core.UI-package#update-startupcs-programcs-in-net-60).

Our sample web application specifies "Admin" for FriendlyAreaName. As a result, the application's Role 
Management page is located at `https://localhost:7214/Admin/Role/Index` (as seen in the screen capture 
below).

&nbsp;
![Role Management Page](images/RoleManagement.png)