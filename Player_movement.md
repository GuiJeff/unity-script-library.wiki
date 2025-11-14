# Player

## Summary

The **Player** script is a **MonoBehaviour** component located in the `movement/` folder. Its main function is: **Controls the movement and screen restriction for a player in a shooter/spaceship game (duplicate of gameplay/Player.cs).**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `moveSpeed` | `float` | Serialized field for configuration via Inspector. |
| `paddingLeft` | `float` | Serialized field for configuration via Inspector. |
| `paddingRight` | `float` | Serialized field for configuration via Inspector. |
| `paddingTop` | `float` | Serialized field for configuration via Inspector. |
| `paddingBottom` | `float` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `Move` | `void` | `` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Awake`, `Start`, `Update`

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
Player component = FindObjectOfType<Player>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.\n- Uses Unity's new Input System (UnityEngine.InputSystem).
