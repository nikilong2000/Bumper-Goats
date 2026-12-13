<div align="center">

<img src="docs/images/bumper-goats-banner.jpg" alt="Bumper Goats, a Unity sumo fighting game: two low-poly goats face off on a stone arena above the sea" width="100%">

# 🐐 Bumper Goats

**Sumo, but with goats. And your opponent taught itself to fight.**

A 1v1 physics fighting game built in Unity 6, with an AI opponent trained through self-play reinforcement learning using Unity ML-Agents.

[![Unity 6](https://img.shields.io/badge/Unity-6000.0-black?logo=unity)](https://unity.com/releases/unity-6)
[![ML-Agents 4.0.0](https://img.shields.io/badge/ML--Agents-4.0.0-blue)](https://github.com/Unity-Technologies/ml-agents)
![Reinforcement learning: PPO with self-play](https://img.shields.io/badge/RL-PPO%20%2B%20self--play-orange)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

[Play](#-play-it) · [Controls](#-controls) · [How the AI works](#-how-the-ai-works) · [Train your own goat](#-train-your-own-goat) · [Contribute](#-contributing-and-feedback)

</div>

---

## 🥊 The game

Two goats. One platform. No fence. Knock your opponent into the sea before they do the same to you.

- **Fight a neural network.** The opponent is a trained policy, not a scripted bot, and it runs inside Unity. You don't need Python to play.
- **Four moves that counter each other.** Charge, dodge, jump and brace.
- **Stamina decides fights.** Every move costs stamina, so a goat that spams attacks soon has nothing left to defend with.
- **Best of five.** Each goat has three lives, and falling off costs one.

## 🚀 Play it

You need [Unity 6](https://unity.com/releases/unity-6) (the project uses `6000.0.58f1`).

```bash
git clone --depth 1 https://github.com/nikilong2000/Bumper-Goats.git
```

1. Add the folder in Unity Hub and open the project.
2. Open `Assets/Scenes/opening_scene_new.unity` for the full game, or `Assets/fight_scenario_v2.unity` to go straight to the fight.
3. Press **Play**.

## 🎮 Controls

| Key | Move | Stamina | What it does |
|:---:|------|:-------:|--------------|
| `A` / `D` | Move | – | Walk left and right |
| `Space` | Charge | 20 | Ram your opponent towards the edge |
| `Q` | Dodge | 10 | Sidestep out of the line of attack |
| `W` | Jump | 5 | Leap over a charging goat |
| `S` (hold) | Brace | 15, then 5 per second | Dig in and take much less knockback |

Stamina starts to recover two seconds after your last move.

## 🧠 How the AI works

The goat learned by fighting copies of itself. It is trained with **Proximal Policy Optimization (PPO)** and **self-play**: half of its matches are against the latest version of its policy, and the rest are against earlier snapshots. An ELO rating tracks its progress.

```mermaid
flowchart LR
    A["👀 25 observations<br/>both goats, stamina, edges"] --> B["🧠 Policy network<br/>2 layers × 128 units"]
    B --> C["🐐 Actions<br/>move + 1 of 5 choices"]
    C --> D["⚔️ Physics arena"]
    D --> A
    D -- rewards --> B
```

### What it sees

| | Observations |
|---|---|
| **Itself** (14 values) | Position, velocity, facing direction, distance to the edge, stamina, and whether it is grounded, charging, bracing or dodging |
| **Its opponent** (11 values) | Direction, velocity, distance to the edge, and whether it is grounded, charging, bracing or dodging |

### What it can do

- **Continuous:** horizontal movement from -1 to +1
- **Discrete:** nothing, charge, dodge, jump or brace

### What it is rewarded for

| Event | Reward |
|-------|:------:|
| Opponent falls off | **+10** |
| Falls off itself | **-10** |
| Lands a charge | +0.6 |
| Gets hit | -0.5 |
| Misses a charge | -0.1 |
| Avoids an attack by dodging, jumping or bracing | up to +0.1 |
| Fails to avoid an attack | -0.1 |
| Runs out the 60-second clock | -0.1 |

Smaller shaping rewards encourage it to close the distance, push towards the edge, stay away from the edge itself and save stamina. The full logic is in [`AiGoatScript.cs`](Assets/Scripts/AiGoatScript.cs).

## 💪 Train your own goat

**1. Install the ML-Agents trainer.** Version 1.1.0 needs Python 3.10.1 to 3.10.12.

```bash
python3.10 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install mlagents==1.1.0
```

**2. Set up a goat-vs-goat scene.** Duplicate `Assets/fight_scenario_v2.unity`, then in the copy:

- Deactivate `GoatPlayer` and activate `GoatAI#2`.
- On `GoatAI`, set **Behavior Type** to `Default` and **Opponent** to `GoatAI#2`.
- On the `FallZoneDetector` component, assign the two AI goats and clear **Round Manager**.
- Deactivate the `RoundManager` object. While it is active, falls count as lost rounds and the agents get no win or loss reward.
- Disable the `TrainingViewToggle` component on both AI goats. It sets its own time scale and would override the trainer's faster one.

**3. Start training,** then press **Play** in Unity when the terminal asks you to.

```bash
mlagents-learn goat.yaml --run-id=my_goat
```

**4. Watch it learn** in TensorBoard.

```bash
tensorboard --logdir results
```

**5. Fight it.** Copy `results/my_goat/Goat.onnx` into `Assets/Models/` and assign it as the **Model** on the `GoatAI` prefab.

Hyperparameters are in [`goat.yaml`](goat.yaml). Training runs for up to 5 million steps by default.

> **Want a harder arena?** The platform can shrink during a round. This is off by default: untick **Shrinking Disabled** on the `ArenaShrinking` component to try it.

## 📁 Project structure

```
Bumper-Goats/
├── Assets/
│   ├── Scripts/
│   │   ├── AiGoatScript.cs       # ML-Agents agent: observations, actions, rewards
│   │   ├── GoatController.cs     # Movement, combat and stamina for both goats
│   │   ├── PlayerGoat.cs         # Keyboard input
│   │   ├── RoundManager.cs       # Rounds, lives and match flow
│   │   ├── FallZoneDetector.cs   # Detects goats that fall off
│   │   └── ArenaShrinking.cs     # Optional shrinking platform
│   ├── Models/Goat.onnx          # The trained opponent
│   ├── Scenes/                   # Opening scene and menus
│   └── fight_scenario_v2.unity   # The fight
├── results/goat_v1/              # Example training run
├── goat.yaml                     # Training configuration
└── UML_Diagrams.md               # Architecture diagrams
```

The player and the AI drive the same `GoatController`, so both goats follow the same rules. See the [architecture diagrams](UML_Diagrams.md) for more.

## 🤝 Contributing and feedback

Found a bug, have an idea, or trained a goat that beats ours? [Open an issue](https://github.com/nikilong2000/Bumper-Goats/issues) or send a pull request.

If Bumper Goats made you smile, **give it a ⭐** so more people can find it.

## 📝 License and credits

Bumper Goats is released under the MIT License. Third-party assets in this repository remain under their own licenses.

Built with [Unity ML-Agents](https://github.com/Unity-Technologies/ml-agents), and with art from the *Quirky Series Ultimate*, *Handpainted Grass and Ground Textures* and *Hits Effects FREE* asset packs.
