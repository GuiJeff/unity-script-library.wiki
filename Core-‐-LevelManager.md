# LevelManager

## Summary

The **LevelManager** script is a **MonoBehaviour** component located in the `core/` folder. Its main function is: **Manages the loading and transition between different game scenes (levels).**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `sceneLoadDelay` | `float` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `LoadGame` | `void` | `` | Main method for the script's logic. |
| `LoadMainMenu` | `void` | `` | Main method for the script's logic. |
| `LoadGameOver` | `void` | `` | Main method for the script's logic. |
| `QuitGame` | `void` | `` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Awake`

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
LevelManager component = FindObjectOfType<LevelManager>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.
