# Utilities

This page documents all scripts located in the `utilities/` folder of the repository, which are responsible for managing the **Utilities** of the game.

## [CameraShake](Utilities)

**Purpose:** Implements a camera shake effect.

**Key Responsibilities:**
- Execute the camera shake coroutine.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Start`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Call the **Play()** method from other scripts (e.g., upon taking damage).

---
## [SpriteScroller](Utilities)

**Purpose:** Continuously moves a Sprite to create a looping background effect (e.g., parallax).

**Key Responsibilities:**
- Calculate the offset of the SpriteRenderer material.\n- Apply the offset based on speed.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Update`
- **Required Components:** **SpriteRenderer**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [Timer](Utilities)

**Purpose:** Manages a timer for time-based events, such as in a quiz.

**Key Responsibilities:**
- Track the remaining time for a question.\n- Signal when the answer time or correct answer display time ends.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Update`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [WaveConfigSO](Utilities)

**Purpose:** Scriptable Object to configure an enemy wave (duplicate of gameplay/WaveConfigSO.cs).

**Key Responsibilities:**
- Store the list of waypoints.\n- Provide configuration data for the **EnemySpawner**.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **ScriptableObject** and expects to be attached to a GameObject.*

**Usage Example:** Create an Asset in Unity (Create -> ScriptableObjects -> Wave Config) for each wave.

---
