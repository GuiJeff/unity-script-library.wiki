# SpriteScroller

## Summary

The **SpriteScroller** script is a **MonoBehaviour** component located in the `utilities/` folder. Its main function is: **Continuously moves a Sprite to create a looping background effect (e.g., parallax).**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `moveSpeed` | `Vector2` | Serialized field for configuration via Inspector. |


## Key Methods

These are the main methods that define the script's functionality.

| Method | Return Type | Parameters | Description |
| :--- | :--- | :--- | :--- |
| *No public/protected key methods found.* | | | |


## Interaction with Unity Events

The script uses the following Unity lifecycle methods:

`Awake`, `Update`

## Required Components

For this script to function correctly, the GameObject must have the following components:

**SpriteRenderer**

## Usage Pattern and Example

**Usage Pattern:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
SpriteScroller component = FindObjectOfType<SpriteScroller>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.
