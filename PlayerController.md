# PlayerController

## Summary

The **PlayerController** script is a **MonoBehaviour** component located in the `movement/` folder. Its main function is: **Controls player movement using physics (Rigidbody), such as in a snowboard or racing game.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `torqueAmount` | `float` | Serialized field for configuration via Inspector. |
| `boostSpeed` | `float` | Serialized field for configuration via Inspector. |
| `baseSpeed` | `float` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `DisableControls` | `void` | `` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Start`, `Update`

## Required Components

For this script to function correctly, the GameObject must have the following components:

**Rigidbody2D**

## Usage Pattern and Example

**Usage Pattern:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
PlayerController component = FindObjectOfType<PlayerController>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.
