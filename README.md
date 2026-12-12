<div align="center">

![Last Guardian Banner](media/banner.png)

# 🛡️ LAST GUARDIAN

**A 3D HD Pixel Art Action-Defense Game built with Unreal Engine 5**

[![Engine](https://img.shields.io/badge/Engine-Unreal%20Engine%205-0E1128?style=for-the-badge&logo=unrealengine&logoColor=white)](https://www.unrealengine.com/)
[![Plugin](https://img.shields.io/badge/Animation-PaperZD-2b5b84?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/Status-Early%20Alpha%20%2F%20Playtest-e5a93c?style=for-the-badge)](#)
[![Itch.io](https://img.shields.io/badge/Play%20on-Itch.io-FA5C5C?style=for-the-badge&logo=itch.io&logoColor=white)](https://anojx-game.itch.io/last-guardian)

</div>

---

## 📖 About The Game

**Last Guardian** is a 3D HD pixel art defense game where your magical mastery is all that stands between an ancient relic and total destruction.

Combine runes, build your spell kit, and adapt your tactics to survive **21 relentless nights** of enemy waves and boss encounters.

<div align="center">
  <img src="media/thunder.gif" alt="Thunder Spell Gameplay" width="750"/>
</div>

---

## ✨ Key Features

- 🔮 **Rune Table Customization:** Unlock and equip spells across 3 tiers using *Renaissance* currency to experiment with different loadouts and synergies.
- 🛡️ **Defend the Relic:** Protect the ancient core at all costs—every hit counts!
- 👾 **3D HD Pixel Art Style:** Detailed 2D sprites blended with modern 3D lighting, shadows, and post-processing.
- ⚡ **Fast-Paced Gameplay:** Easy to pick up, challenging to master, featuring 3 distinct boss fights and escalating wave compositions.

---

## 📸 Screenshots

| Combat & Spells | Boss Encounters |
| :---: | :---: |
| <img src="media/screen_ice.png" alt="Ice Spell Combat" width="100%" /> | <img src="media/screen_boss.jpg" alt="Boss Fight Martial" width="100%" /> |
| **Rune Table & Progression** | **Daytime Sanctuary & Relic** |
| <img src="media/screen_runes.jpg" alt="Rune Table UI" width="100%" /> | <img src="media/screen_relic.jpg" alt="Relic Daytime" width="100%" /> |

---

## 🛠️ Technical Highlights

Built in **Unreal Engine 5 (Blueprints)** using the **PaperZD** plugin for 2D/2.5D sprite animation, with a focus on clean, modular systems:

- **2.5D Animation Pipeline (PaperZD Plugin):** Powered by the **PaperZD** plugin to manage 2D sprite animation state machines, combat transitions, animation notifies, and synchronized SFX triggers inside a 3D environment.
- **Custom AI Architecture (No Behavior Tree):** Implemented a lightweight state machine inside `AIC_EnemyMaster` and `BP_AIEnemyMaster` using AI Perception (`OnTargetPerceptionUpdated`) and custom loops (`PursuitLoop`, `AttackingLoop`) to dynamically switch between targeting the Relic and chasing the player.
- **Wave Manager & Attack Token System:** DataTable-driven wave spawner (`DT_Waves`) managing 21 nights, paired with an attack token system (`AskJeton` / `GiveJeton`) to coordinate enemy melee attacks and prevent unfair dogpiling.
- **Progression & Persistence:** Full save/load integration for unlocked runes, equipped 5-slot spell bar, current night progression, and *Renaissance* balance.

---

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| **WASD / ZQSD** | Move |
| **Space** | Jump |
| **Ctrl** | Crouch |
| **C (while running)** | Slide |
| **G** | Draw / Sheathe sword |
| **M1 / M2** | Attack |
| **1 – 5** | Cast equipped spells |
| **E** | Interact with the environment (Rune Table, etc.) |
| **Mouse** | Navigate menus / Select & Drop runes |
| **Escape** | Pause |Escape** | Pause |

---

## 💾 Save File

- Save Data Your progress is saved automatically and stored locally on your PC, outside the game folder: `%LOCALAPPDATA%\LastGuardian\Saved\SaveGames`
- Updates: Your save files will be kept when you download a newer version of the game.
- Reset progress: Simply delete the .sav files in the folder above to start a fresh run.

---

## 🚀 Play & Download

The playable Windows build is available on **[Itch.io](https://anojx-game.itch.io/last-guardian)** *(and will also be attached to the [GitHub Releases](../../releases) tab once the Shipping build is uploaded)*.

Note for Windows users: Since this game is an unsigned indie project, Windows SmartScreen may display a warning the first time you launch it. Simply click “More info” and then “Run anyway.”

---

## 👤 Credits & Feedback

This game is currently in **Playtest / Early Alpha**. If you find any bugs or have feedback on balance and gameplay, feel free to open an issue or leave a comment on Itch.io!

- **Developer:** Anojx
- **Engine:** Unreal Engine 5
