# CrashDetector

## Summary

The **CrashDetector** script is a **MonoBehaviour** component located in the `gameplay/` folder. Its main function is: **Detects player collision with obstacles and initiates the 'crash' sequence.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `loadDelay` | `float` | Serialized field for configuration via Inspector. |
| `crashEffect` | `ParticleSystem` | Serialized field for configuration via Inspector. |
| `crashSFX` | `AudioClip` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| *No public/protected key methods found.* | | | |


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
CrashDetector component = FindObjectOfType<CrashDetector>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.\n- The GameObject must have a Collider 2D and a Rigidbody 2D.
