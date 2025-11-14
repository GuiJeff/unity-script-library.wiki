# UIDisplay

## Summary

The **UIDisplay** script is a **MonoBehaviour** component located in the `ui/` folder. Its main function is: **Displays user interface (UI) information such as health and score.**

## Serialized Fields

These fields can be configured directly in the Unity Inspector.

| Field | Type | Description |
| :--- | :--- | :--- |
| `healthSlider` | `Slider` | Serialized field for configuration via Inspector. |
| `playerHealth` | `Health` | Serialized field for configuration via Inspector. |
| `scoreText` | `TextMeshProUGUI` | Serialized field for configuration via Inspector. |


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

**Slider (for 'healthSlider')**, **TextMeshProUGUI (for 'scoreText')**

## Usage Pattern and Example

**Usage Pattern:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

**Example Usage:**
```csharp
// Example of how to interact with this script from another.
// (This is a placeholder. Actual usage depends on the implementation.)

// 1. Get the component reference
UIDisplay component = FindObjectOfType<UIDisplay>(); 

// 2. Call a method (if any)
// if (component != null)
// {
//     component.SomeKeyMethod(); 
// }
```

## Limitations and Assumptions

- The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.\n- Requires the **Health** component on the player to track health.
