# CameraShake

## Summary

The **CameraShake** script is a **MonoBehaviour** component located in the `utilities/` folder. Its main function is: **Implements a camera shake effect.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `shakeDuration` | `float` | Serialized field for configuration via Inspector. |
| `shakeMagnitude` | `float` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `Play` | `void` | `` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Start`

## Required Components

For this script to function correctly, the GameObject must have the following components:

*No required components other than `Transform`.*

## Usage Pattern and Example

**Usage Pattern:** Call the **Play()** method from other scripts (e.g., upon taking damage).

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
CameraShake component = FindObjectOfType<CameraShake>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.
