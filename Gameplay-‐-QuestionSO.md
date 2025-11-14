# QuestionSO

## Summary

The **QuestionSO** script is a **ScriptableObject** component located in the `gameplay/` folder. Its main function is: **Scriptable Object to store data for a single quiz question.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `question` | `string` | Serialized field for configuration via Inspector. |
| `correctAnswerIndex` | `int` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `GetQuestion` | `string` | `` | Main method for the script's logic. |
| `GetCorrectAnswerIndex` | `int` | `` | Main method for the script's logic. |
| `GetAnswer` | `string` | `int index` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

*No Unity event methods implemented (Awake, Start, Update, etc.).*

## Required Components

For this script to function correctly, the GameObject must have the following components:

*No required components other than `Transform`.*

## Usage Pattern and Example

**Usage Pattern:** Create an Asset in Unity (Create -> ScriptableObjects -> Question) for each question.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
QuestionSO component = FindObjectOfType<QuestionSO>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **ScriptableObject** and expects to be attached to a GameObject.
