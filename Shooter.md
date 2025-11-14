# Shooter

## Summary

The **Shooter** script is a **MonoBehaviour** component located in the `gameplay/` folder. Its main function is: **Generic component to control projectile firing logic.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `projectilePrefab` | `GameObject` | Serialized field for configuration via Inspector. |
| `projectileSpeed` | `float` | Serialized field for configuration via Inspector. |
| `projectileLifeTime` | `float` | Serialized field for configuration via Inspector. |
| `baseFiringRate` | `float` | Serialized field for configuration via Inspector. |
| `firingRateVariance` | `float` | Serialized field for configuration via Inspector. |
| `minimumFiringRate` | `float` | Serialized field for configuration via Inspector. |
| `useAI` | `bool` | Serialized field for configuration via Inspector. |
| `isFiring` | `bool` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| *No public/protected key methods found.* | | | |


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
Shooter component = FindObjectOfType<Shooter>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.
