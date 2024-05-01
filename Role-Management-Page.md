The Role Management page is the landing page for all Role management functions.

The default Area for the page is `Authorization`, however it can be changed by specifying a different 
value for the `options.FriendlyAreaName` property of the `AddAuthorizationCoreUI` clause 
as described in [Update Startup.cs](Installing-the-Authorization.Core.UI-package#update-startupcs-programcs-in-net-60).

Our sample web application specifies "Admin" for FriendlyAreaName. As a result, the application's Role 
Management page is located at `https://localhost:7214/Admin/Role/Index` (as seen in the screen capture 
below).

The following links are available on this page:

|**Link**|**Action**|
|---|---|
|Create New| Displays the Create Role page which is used to configure a new Role.|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Edit](images/pencil-square.svg)|Displays the Edit Role page which is used to edit the associated Role.|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![View](images/binoculars.svg)|Displays the Role Details page which is used to view the details of the associated Role.|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Delete](images/trash.svg)|Displays the Delete Role page which can be used to delete the associated Role.|

&nbsp;
![Role Management Page](images/RoleManagement.png)