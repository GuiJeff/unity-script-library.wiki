# Timer

## Summary

The **Timer** script is a **MonoBehaviour** component located in the `utilities/` folder. Its main function is: **Manages a timer for time-based events, such as in a quiz.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `timeToCompleteQuestion` | `float` | Serialized field for configuration via Inspector. |
| `timeToShowCorrectAnser` | `float` | Serialized field for configuration via Inspector. |
| `isAnsweringQuestion` | `bool` | Serialized field for configuration via Inspector. |
| `loadNextQuestion` | `bool` | Serialized field for configuration via Inspector. |
| `fillFraction` | `float` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `CancelTimer` | `void` | `` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Update`

## Required Components

For this script to function correctly, the GameObject must have the following components:

*No required components other than `Transform`.*

## Usage Pattern and Example

**Usage Pattern:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
Timer component = FindObjectOfType<Timer>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.
