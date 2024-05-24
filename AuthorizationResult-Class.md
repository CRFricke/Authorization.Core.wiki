The `AuthorizationResult` class represents the result of an authorization request.

## Properties
The `AuthorizationResult` class contains the following properties.

|Property|Type|Description|
|:---|:---|:---|
|Succeeded|bool|Indicates whether an [AuthorizeAsync](IAuthorizationManager-Interface#authorizeasync) request succeeded or not.|
|Failure|AuthorizationFailure?|If `Succeeded` is _false_, an [AuthorizationFailure](AuthorizationFailure-Class) object describing the failure; otherwise, _null_.|

## Methods
The following methods are contained in the AuthorizationResult class.

|Method|Description|
|:---|:---|
|[Success](#AuthorizationResultSuccess)|Returns an `AuthorizationResult` object indicating success.|
|[Failed](#AuthorizationResultFailed)|Returns an `AuthorizationResult` object that describes a specified failure.|
|[Elevation](#AuthorizationResultElevation)|Returns an `AuthorizationResult` object that describes an elevation failure.|
|[NoUserId](#AuthorizationResultNoUserid)|Returns an `AuthorizationResult` object that describes a no UserId failure.|
|[SystemObject](#AuthorizationResultSystemObject)|Returns an `AuthorizationResult` object that describes a system object failure.|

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

