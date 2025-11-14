# UIGameOver

## Summary

The **UIGameOver** script is a **MonoBehaviour** component located in the `ui/` folder. Its main function is: **Displays the final score on the Game Over screen.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `scoreText` | `TextMeshProUGUI` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| *No public/protected key methods found.* | | | |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Awake`, `Start`

## Required Components

For this script to function correctly, the GameObject must have the following components:

**TextMeshProUGUI (for 'scoreText')**

## Usage Pattern and Example

**Usage Pattern:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
UIGameOver component = FindObjectOfType<UIGameOver>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.\n- Requires the **ScoreKeeper** component to get the score.
