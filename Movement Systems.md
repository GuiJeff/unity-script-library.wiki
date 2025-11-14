# Movement Systems

This page documents all scripts located in the `movement/` folder of the repository, which are responsible for managing the **Movement Systems** of the game.

## [EnemyMovement](Movement Systems)

**Purpose:** Controls the simple movement of an enemy (e.g., constant movement).

**Key Responsibilities:**
- Move the GameObject in the direction defined by the speed.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Start`, `Update`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [Player](Movement Systems)

**Purpose:** Controls the movement and screen restriction for a player in a shooter/spaceship game (duplicate of gameplay/Player.cs).

**Key Responsibilities:**
- Process player input for movement.\n- Restrict movement to the screen area.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Start`, `Update`
- **Required Components:** *No required components.*
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Uses Unity's new Input System (UnityEngine.InputSystem).*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [PlayerController](Movement Systems)

**Purpose:** Controls player movement using physics (Rigidbody), such as in a snowboard or racing game.

**Key Responsibilities:**
- Apply torque for rotation.\n- Manage boost speed.\n- Disable controls (e.g., after collision).

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Start`, `Update`
- **Required Components:** **Rigidbody2D**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [PlayerMovement](Movement Systems)

**Purpose:** Controls player movement in a 2D platformer game (run, jump, climb, shoot).

**Key Responsibilities:**
- Manage running, jumping, and climbing.\n- Process player death (death kick).\n- Instantiate projectiles (shooting).

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Start`, `Update`
- **Required Components:** **Rigidbody2D**, **Animator**, **CapsuleCollider2D**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Uses Unity's new Input System (UnityEngine.InputSystem).*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
