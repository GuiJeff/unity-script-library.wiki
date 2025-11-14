# Quiz

## Summary

The **Quiz** script is a **MonoBehaviour** component located in the `gameplay/` folder. Its main function is: **Manages the logic of a quiz, including question display and answer processing.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `questionText` | `TextMeshProUGUI` | Serialized field for configuration via Inspector. |
| `defaultAnswerSprite` | `Sprite` | Serialized field for configuration via Inspector. |
| `correctAnswerSprite` | `Sprite` | Serialized field for configuration via Inspector. |
| `scoreText` | `TextMeshProUGUI` | Serialized field for configuration via Inspector. |
| `progressBar` | `Slider` | Serialized field for configuration via Inspector. |
| `isComplete` | `bool` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `OnAnswerSelected` | `void` | `int index` | Main method for the script's logic. |
| `DisplayAnswer` | `void` | `int index` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Awake`, `Update`

## Required Components

For this script to function correctly, the GameObject must have the following components:

**TextMeshProUGUI**, **Button**, **Slider**

## Usage Pattern and Example

**Usage Pattern:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
Quiz component = FindObjectOfType<Quiz>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.
