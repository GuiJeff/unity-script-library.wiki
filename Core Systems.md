# Core Systems

This page documents all scripts located in the `core/` folder of the repository, which are responsible for managing the **Core Systems** of the game.

## [AudioPlayer](Core Systems)

**Purpose:** Manages the playback of specific audio clips (SFX) in the game.

**Key Responsibilities:**
- Play the shooting audio clip.\n- Play the damage taken audio clip.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`
- **Required Components:** **AudioSource (on the same GameObject)**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [EndScreen](Core Systems)

**Purpose:** Displays the player's final score on the game over screen.

**Key Responsibilities:**
- Update the final score text.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`
- **Required Components:** **TextMeshProUGUI (for the 'finalScoreText' field)**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [GameManager](Core Systems)

**Purpose:** Controls the overall game state and scene navigation.

**Key Responsibilities:**
- Manage the game's lifecycle.\n- Process level replay.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Start`, `Update`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *It is expected that there is only one instance of this script (implicit or explicit Singleton).*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [GameSession](Core Systems)

**Purpose:** Maintains the game session state, such as lives and score.

**Key Responsibilities:**
- Manage the current score.\n- Process player death and loss of lives.\n- Ensure persistence between scenes (Singleton).

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Start`
- **Required Components:** **TextMeshProUGUI (for 'livesText' and 'scoreText')**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Implements the Singleton pattern for global access.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [LevelManager](Core Systems)

**Purpose:** Manages the loading and transition between different game scenes (levels).

**Key Responsibilities:**
- Load the main game scene.\n- Load the main menu.\n- Load the Game Over screen.\n- Quit the application.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [ScenePersist](Core Systems)

**Purpose:** Ensures that a GameObject persists across scene transitions.

**Key Responsibilities:**
- Prevent the GameObject from being destroyed when a new scene is loaded.\n- Reset the persistence state when necessary.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Implements the Singleton pattern for scene persistence.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
