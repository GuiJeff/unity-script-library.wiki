# GameSession

## Summary

The **GameSession** script is a **MonoBehaviour** component located in the `core/` folder. Its main function is: **Maintains the game session state, such as lives and score.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `playerLives` | `int` | Serialized field for configuration via Inspector. |
| `livesText` | `TextMeshProUGUI` | Serialized field for configuration via Inspector. |
| `scoreText` | `TextMeshProUGUI` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `GetInstance` | `GameSession` | `` | Main method for the script's logic. |
| `IncreaseScore` | `void` | `int value` | Main method for the script's logic. |
| `ProcessPlayerDeath` | `void` | `` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Awake`, `Start`

## Required Components

For this script to function correctly, the GameObject must have the following components:

**TextMeshProUGUI (for 'livesText' and 'scoreText')**

## Usage Pattern and Example

**Usage Pattern:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
GameSession component = FindObjectOfType<GameSession>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.\n- Implements the Singleton pattern for global access.
