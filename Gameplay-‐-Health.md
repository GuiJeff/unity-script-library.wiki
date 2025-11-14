# Health

## Summary

The **Health** script is a **MonoBehaviour** component located in the `gameplay/` folder. Its main function is: **Manages the health (HP) of a GameObject and the damage/death logic.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `isPlayer` | `bool` | Serialized field for configuration via Inspector. |
| `health` | `int` | Serialized field for configuration via Inspector. |
| `hitEffect` | `ParticleSystem` | Serialized field for configuration via Inspector. |
| `applyCameraShake` | `bool` | Serialized field for configuration via Inspector. |
| `enemyScoreValue` | `int` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| `GetHealth` | `int` | `` | Main method for the script's logic. |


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
Health component = FindObjectOfType<Health>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.\n- The object causing damage is expected to have the **DamageDealer** component.
