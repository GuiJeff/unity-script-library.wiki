# Gameplay Systems

This page documents all scripts located in the `gameplay/` folder of the repository, which are responsible for managing the **Gameplay Systems** of the game.

## [Bullet](Gameplay Systems)

**Purpose:** Controls the behavior of a fired projectile in the game.

**Key Responsibilities:**
- Move the projectile in a direction.\n- Destroy the projectile after a time or collision.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Start`, `Update`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [CoinPickup](Gameplay Systems)

**Purpose:** Defines the behavior of a collectible item (coin).

**Key Responsibilities:**
- Add value to the player's score upon collection.\n- Play a collection sound.\n- Destroy the object after collection.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *The GameObject must have a Collider set as Trigger.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [CrashDetector](Gameplay Systems)

**Purpose:** Detects player collision with obstacles and initiates the 'crash' sequence.

**Key Responsibilities:**
- Detect collision with the 'Ground' tag.\n- Play particle effect and collision sound.\n- Reload the scene after a delay.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *The GameObject must have a Collider 2D and a Rigidbody 2D.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [DamageDealer](Gameplay Systems)

**Purpose:** Generic component to apply damage to other objects with the Health component.

**Key Responsibilities:**
- Provide the damage value.\n- Notify that the containing object has hit something (Hit).

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [DustTrail](Gameplay Systems)

**Purpose:** Creates a dust trail (particle effect) when the player is in contact with the ground.

**Key Responsibilities:**
- Start the particle effect upon collision with the ground.\n- Stop the effect when leaving the ground.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** **ParticleSystem (for the 'trailEffect' field)**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *The GameObject must have a Collider 2D and a Rigidbody 2D.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [EnemySpawner](Gameplay Systems)

**Purpose:** Manages the spawn logic for waves of enemies.

**Key Responsibilities:**
- Control the time between waves.\n- Manage the wave spawning loop.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Start`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Requires one or more **WaveConfigSO** objects to define the waves.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [FinishLine](Gameplay Systems)

**Purpose:** Defines the end point of a level, triggering level completion.

**Key Responsibilities:**
- Detect player collision.\n- Play a 'finish' effect.\n- Load the next level after a delay.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *The GameObject must have a Collider set as Trigger.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [Health](Gameplay Systems)

**Purpose:** Manages the health (HP) of a GameObject and the damage/death logic.

**Key Responsibilities:**
- Receive damage from a **DamageDealer**.\n- Process the object's death.\n- Optionally, apply Camera Shake.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *The object causing damage is expected to have the **DamageDealer** component.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [NewMonoBehaviourScript](Gameplay Systems)

**Purpose:** Manages an aspect of the game related to gameplay.

**Key Responsibilities:**
- Control the main logic of the **NewMonoBehaviourScript** class.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [PathFinder](Gameplay Systems)

**Purpose:** Controls the movement of an enemy along a predefined path.

**Key Responsibilities:**
- Calculate the route between waypoints.\n- Move the object along the path.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Start`, `Update`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Requires a **WaveConfigSO** object to get the waypoints.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [Player](Gameplay Systems)

**Purpose:** Controls the movement and behavior of a player in a shooter/spaceship game.

**Key Responsibilities:**
- Process player input for movement.\n- Restrict movement to the screen area.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Start`, `Update`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Uses Unity's new Input System (UnityEngine.InputSystem).*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [QuestionSO](Gameplay Systems)

**Purpose:** Scriptable Object to store data for a single quiz question.

**Key Responsibilities:**
- Store the question and answer options.\n- Provide the index of the correct answer.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **ScriptableObject** and expects to be attached to a GameObject.*

**Usage Example:** Create an Asset in Unity (Create -> ScriptableObjects -> Question) for each question.

---
## [Quiz](Gameplay Systems)

**Purpose:** Manages the logic of a quiz, including question display and answer processing.

**Key Responsibilities:**
- Display the question and answer options.\n- Process the player's answer selection.\n- Update the score and progress bar.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Update`
- **Required Components:** **TextMeshProUGUI**, **Button**, **Slider**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [ScoreKeeper](Gameplay Systems)

**Purpose:** Keeps track of the player's score (for action games).

**Key Responsibilities:**
- Store the current score.\n- Add value to the score.\n- Reset the score.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Implements the Singleton pattern for global access.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [ScoreKeeper](Gameplay Systems)

**Purpose:** Keeps track of the player's score (for action games).

**Key Responsibilities:**
- Store the current score.\n- Add value to the score.\n- Reset the score.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Implements the Singleton pattern for global access.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [Shooter](Gameplay Systems)

**Purpose:** Generic component to control projectile firing logic.

**Key Responsibilities:**
- Instantiate projectiles.\n- Manage the firing rate.\n- Support manual (player) or automatic (AI) firing.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Start`, `Update`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [WaveConfigSO](Gameplay Systems)

**Purpose:** Scriptable Object to configure an enemy wave (prefab, speed, spawn time).

**Key Responsibilities:**
- Store the list of waypoints.\n- Provide configuration data for the **EnemySpawner**.

**Lifecycle Notes and Interactions:**
- **Unity Events:** *No Unity event methods implemented.*
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **ScriptableObject** and expects to be attached to a GameObject.*

**Usage Example:** Create an Asset in Unity (Create -> ScriptableObjects -> Wave Config) for each wave.

---
