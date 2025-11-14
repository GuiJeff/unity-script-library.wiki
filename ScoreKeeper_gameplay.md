# ScoreKeeper

## Summary

The **ScoreKeeper** script is a **MonoBehaviour** component located in the `gameplay/` folder. Its main function is: **Keeps track of the player's score (for action games).**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| *No serialized fields found.* | | |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `GetCorrectAnswers` | `int` | `` | Main method for the script's logic. |
| `IncrementCorrectAnswers` | `void` | `` | Main method for the script's logic. |
| `GetQuestionSeen` | `int` | `` | Main method for the script's logic. |
| `IncrementQuestionsSeen` | `void` | `` | Main method for the script's logic. |
| `CalculateScore` | `int` | `` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

*No Unity event methods implemented (Awake, Start, Update, etc.).*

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
ScoreKeeper component = FindObjectOfType<ScoreKeeper>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.\n- Implements the Singleton pattern for global access.
