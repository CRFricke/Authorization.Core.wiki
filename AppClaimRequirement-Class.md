The `AppClaimRequirement` class contains the claim requirements for an [AuthorizeAsync](IAuthorizationManager-Interface#AuthorizeAsync) request.

## Properties
The `AppClaimRequirement` class contains the following properties.

|Property|Type|Description|
|:---|:---|:---|
|ClaimValues|HashSet\<string>|The claim value(s) associated with the [AuthorizeAsync](IAuthorizationManager-Interface#AuthorizeAsync) request.|

## Constructors
The AppClaimRequirement class has the following constructors.

#### Syntax
```csharp
public AppClaimRequirement(params string[] claimValues)
```

#### Parameters
|Parameter|Type|Description|
|:---|:---|:---|
|claimValues|string[]|The required claim value(s).|

#### Returns
The new `AppClaimRequirement` object.

