# WaveConfigSO

## Summary

The **WaveConfigSO** script is a **ScriptableObject** component located in the `utilities/` folder. Its main function is: **Scriptable Object to configure an enemy wave (duplicate of gameplay/WaveConfigSO.cs).**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `pathPrefab` | `Transform` | Serialized field for configuration via Inspector. |
| `moveSpeed` | `float` | Serialized field for configuration via Inspector. |
| `timeBetweenEnemySpawns` | `float` | Serialized field for configuration via Inspector. |
| `spwanTimeVariance` | `float` | Serialized field for configuration via Inspector. |
| `minimumSpawnTime` | `float` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `GetStartingWaypoint` | `Transform` | `` | Main method for the script's logic. |
| `GetMoveSpeed` | `float` | `` | Main method for the script's logic. |
| `GetEnemyCount` | `int` | `` | Main method for the script's logic. |
| `GetEnemyPrefab` | `GameObject` | `int index` | Main method for the script's logic. |
| `GetRandomSpawnTime` | `float` | `` | Main method for the script's logic. |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

*No Unity event methods implemented (Awake, Start, Update, etc.).*

## Required Components

For this script to function correctly, the GameObject must have the following components:

*No required components other than `Transform`.*

## Usage Pattern and Example

**Usage Pattern:** Create an Asset in Unity (Create -> ScriptableObjects -> Wave Config) for each wave.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
WaveConfigSO component = FindObjectOfType<WaveConfigSO>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **ScriptableObject** and expects to be attached to a GameObject.
