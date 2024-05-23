Classes that implement the `IResourceAuthorizationHandler` interface perform additional authorization checks for a specified resource.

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
|Parameter|Type|Description|
|:---|:---|:---|
|context|[ResourceAuthorizationHandlerContext](ResourceAuthorizationHandlerContext-Class)|Provides context for the authorization check.|

#### Returns
An [AuthorizationResult](AuthorizationResult-Class) object describing the result of the authorization check.

