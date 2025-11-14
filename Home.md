# Unity Script Library Wiki Home

This repository is a collection of ready-to-use C# scripts, designed to accelerate game development in Unity, covering common systems for **Core**, **Gameplay**, **Movement**, **UI**, and **Utilities**.

## High-Level Folder Structure

| Folder | Description |
| :--- | :--- |
| `core/` | Essential scripts for game management, such as audio, sessions, and scene transitions. |
| `gameplay/` | Scripts that implement specific game mechanics, such as projectiles, item collection, health, and quiz logic. |
| `movement/` | Scripts dedicated to controlling the movement of entities (player and enemies). |
| `ui/` | Scripts for displaying information on the user interface (UI), such as health and score. |
| `utilities/` | Auxiliary and generic scripts that provide useful functionalities, such as camera shake and timers. |

## How to Navigate the Wiki

The documentation is organized into two main formats:

1.  **Documentation by System:** Pages that group scripts by their main folder/function, providing a high-level view of how the systems interact.
    -   [Core Systems](Home)
    -   [Gameplay Systems](Home)
    -   [Movement Systems](Home)
    -   [UI](Home)
    -   [Utilities](Home)

2.  **Individual Script Reference:** A dedicated page for each script, containing technical details such as serialized fields, methods, and Unity events.
    -   *Example:* [AudioPlayer](Home)

## How to Reuse the Scripts

To use these scripts in your Unity project:

1.  **Clone or Download:** Download the repository or clone it via Git.
2.  **Import:** Copy the desired script folder (e.g., `core/`) to the `Assets` folder of your Unity project.
3.  **Configure:** Attach the script to a GameObject and configure the serialized fields (marked as `[SerializeField]` or `public`) in the Unity Inspector.
4.  **Dependencies:** Ensure that any components or dependencies mentioned in the documentation (such as `Rigidbody2D` or `TextMeshProUGUI`) are present on the GameObject.