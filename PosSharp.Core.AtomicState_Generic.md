#### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')
### [PosSharp\.Core](PosSharp.Core.md 'PosSharp\.Core')

## AtomicState\<TState\> Class

Provides atomic state management based on Compare\-And\-Swap \(CAS\)\.

```csharp
public sealed class AtomicState<TState> where TState : class
```

#### Type parameters

`TState`  
The type of the state\. Must be a reference type\.

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') &#129106; AtomicState\<TState\>

### Remarks
By combining with immutable reference types, it achieves thread\-safe state transitions without using locks\.

### Constructors

## AtomicState\(TState\) Constructor

Initializes a new instance of the [AtomicState\<TState\>](PosSharp.Core.AtomicState_Generic.md) class\.

```csharp
public AtomicState(TState initial);
```

#### Parameters

`initial` TState  
The initial state\.

### Properties

## Current Property

Gets the current state\.

```csharp
public TState Current { get; }
```

### Methods

## Transition\(Func\<TState, TState\>\) Method

Atomically transitions the state\.

```csharp
public PosSharp.Core.StateTransitionResult<TState> Transition(Func<TState, TState> transform);
```

#### Parameters

`transform` [Func\<TState, TState\>](https://learn.microsoft.com/en-us/dotnet/api/system.func-2)  
A transformation function that takes the current state and returns the new state\. If it returns the same reference, no transition occurs\.

#### Returns
[StateTransitionResult\<TState\>](PosSharp.Core.StateTransitionResult.md)  
The result of the transition\.

## Exchange\(TState\) Method

Atomically replaces the state unconditionally\.

```csharp
public TState Exchange(TState newState);
```

#### Parameters

`newState` TState  
The new state\.

#### Returns
TState  
The state before replacement\.
