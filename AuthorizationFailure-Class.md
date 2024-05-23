The `AuthorizationFailure` class describes the failure of an authorization request.

## Properties
The `AuthorizationFailure` class contains the following properties.

|Property|Type|Description|
|:---|:---|:---|
|FailureReason|string?|A code that describes the reason for the failure.|
|FailingClaims|string[]?|The missing claims that caused request to fail.|

## Methods
The following methods are contained in the AuthorizationFailure class.

|Method|Description|
|:---|:---|
|[NotAuthorized](#authorizationfailurenotauthorized)|Returns a `AuthorizationFailure` object with a failure reason of "NotAuthorized".|
|[Elevation](#authorizationfailureelevation)|Returns a `AuthorizationFailure` object with a failure reason of "Elevation".|
|[NoUserId](#authorizationfailurenouserid)|Returns a `AuthorizationFailure` object with a failure reason of "NoUserId".|
|[SystemObject](#authorizationfailuresystemobject)|Returns a `AuthorizationFailure` object with a failure reason of "SystemObject".|

### AuthorizationFailure.NotAuthorized
Returns an `AuthorizationFailure` object with a failure reason of "NotAuthorized".

#### Syntax
```csharp
public static AuthorizationFailure NotAuthorized(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of the required claims that were not met.|

#### Returns
An `AuthorizationResult` object that describes the NotAuthorized failure.

### AuthorizationFailure.Elevation
Returns an `AuthorizationFailure` object with a failure reason of "Elevation".

#### Syntax
```csharp
public static AuthorizationFailure Elevation(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of the claims that would elevate privileges.|

#### Returns
An `AuthorizationResult` object that describes the Elevation failure.

### AuthorizationFailure.NoUserId
Returns an `AuthorizationFailure` object with a failure reason of "NoUserId".

#### Syntax
```csharp
public static AuthorizationFailure NoUserId(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of of the requested claims.|

#### Returns
An `AuthorizationResult` object that describes the NoUserId failure.

### AuthorizationFailure.SystemObject
Returns an `AuthorizationFailure` object with a failure reason of "SystemObject".

#### Syntax
```csharp
public static AuthorizationFailure SystemObject(IEnumerable<string>? failingClaims = null);
```

#### Parameters
|Property|Type|Description|
|:---|:---|:---|
|failingClaims|IEnumerable\<string>?|An optional collection of of the requested claims.|

#### Returns
An `AuthorizationResult` object that describes the SystemObject failure.
