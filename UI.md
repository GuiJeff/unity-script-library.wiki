# UI

This page documents all scripts located in the `ui/` folder of the repository, which are responsible for managing the **UI** of the game.

## [UIDisplay](UI)

**Purpose:** Displays user interface (UI) information such as health and score.

**Key Responsibilities:**
- Update the health bar (Slider).\n- Update the score text.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Start`, `Update`
- **Required Components:** **Slider (for 'healthSlider')**, **TextMeshProUGUI (for 'scoreText')**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Requires the **Health** component on the player to track health.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
## [UIGameOver](UI)

**Purpose:** Displays the final score on the Game Over screen.

**Key Responsibilities:**
- Get the final score from the **ScoreKeeper**.\n- Display the score.

**Lifecycle Notes and Interactions:**
- **Unity Events:** `Awake`, `Start`
- **Required Components:** **TextMeshProUGUI (for 'scoreText')**
- **Assumptions:** *The script inherits from **MonoBehaviour** and expects to be attached to a GameObject.*, *Requires the **ScoreKeeper** component to get the score.*

**Usage Example:** Attach to a GameObject in Unity. Configure serialized fields in the Inspector.

---
