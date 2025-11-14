# PlayerMovement

## Summary

The **PlayerMovement** script is a **MonoBehaviour** component located in the `movement/` folder. Its main function is: **Controls player movement in a 2D platformer game (run, jump, climb, shoot).**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `runSpeed` | `float` | Serialized field for configuration via Inspector. |
| `jumpSpeed` | `float` | Serialized field for configuration via Inspector. |
| `climbSpeed` | `float` | Serialized field for configuration via Inspector. |
| `deathKick` | `Vector2` | Serialized field for configuration via Inspector. |
| `bullet` | `GameObject` | Serialized field for configuration via Inspector. |
| `gun` | `GameObject` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| *No public/protected key methods found.* | | | |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Start`, `Update`

## Required Components

For this script to function correctly, the GameObject must have the following components:

**Rigidbody2D**, **Animator**, **CapsuleCollider2D**

## Usage Pattern and Example

**Usage Pattern:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
PlayerMovement component = FindObjectOfType<PlayerMovement>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.\n- Uses Unity's new Input System (UnityEngine.InputSystem).
