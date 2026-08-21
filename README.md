# Project EVA 🎮

![Unity](https://img.shields.io/badge/Unity-6000.3.9f1-lightgrey?logo=unity)
![Render Pipeline](https://img.shields.io/badge/Render%20Pipeline-URP-blue)
![Language](https://img.shields.io/badge/Language-C%23-239120?logo=csharp)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

**Project EVA** is a mini open-world 3D RPG built in Unity. It combines free exploration with turn-based, parry-driven combat, character progression, weapon upgrades, inventory management, merchants, loot, and data-driven game systems.

The project was developed as a university game-development project with an emphasis on modular C# systems and event-driven communication.

## 🎮 Core Gameplay

### Exploration

- Third-person player movement and mouse-controlled camera.
- Interactable NPCs, merchants, loot boxes, and world pickups.
- Materials, gold, health items, consumables, and equipment distributed throughout the world.

### Combat

- Instanced battle arenas with dedicated camera framing.
- Turn-based player/enemy action flow.
- Basic attacks, weapon skills, and item usage.
- Active parry mechanic with a timing window influenced by Agility.
- Combat feedback through camera shake, hit effects, parry effects, and death effects.
- Victory rewards including XP and material drops.

### Progression

- Strength, Agility, and Intelligence character statistics.
- XP-based level progression.
- Three stat points awarded per level.
- Weapon upgrades with material costs and multiple upgrade tiers.
- World-level scaling based on accumulated XP.

### Economy & Inventory

- Merchant/shop system for weapons and consumables.
- Loot boxes with configurable rewards.
- Inventory UI covering materials, consumables, and weapons.

## 🧱 Architecture

The project is organized around modular Unity C# systems:

| System | Representative Components |
|---|---|
| Game state | `GameManager`, `WorldManager`, `CombatManager` |
| Player | `PlayerController`, `PlayerStats`, `Inventory`, `WeaponHandler` |
| Combat | `EnemyUnit`, `EncounterTrigger`, `BattleArenaSetup`, `CombatUI` |
| Interaction | `IInteractable`, `NPC`, `Merchant`, `LootBox`, `WorldPickup` |
| UI | `UIManager`, `CharacterStatsUI`, `InventoryUI`, `WeaponUpgradeUI`, `WorldLevelUI` |
| Data | ScriptableObject-backed game data in `GameData.cs` |

### Design Principles

- **Managers** coordinate major game-state systems.
- **Events** such as health and XP changes allow UI systems to react without constant polling.
- **ScriptableObjects** support data-driven balancing for weapons, materials, consumables, skills, enemies, and encounters.
- **Inspector references** are preferred over runtime object searches where practical.
- Gameplay logic is separated into focused systems rather than one monolithic controller.

## 🛠️ Technology

- Unity 6000.3.9f1
- Universal Render Pipeline (URP)
- C#
- Unity ScriptableObjects
- Unity UI / custom UI systems
- Particle and camera effects for combat feedback

## 📁 Repository Structure

The repository is a Unity project and includes the normal Unity project directories alongside the project's C# command-buffer and rendering-related source files.

```text
Project-EVA/
├── Assets/             # Unity assets and gameplay resources
├── Packages/           # Unity package configuration
├── ProjectSettings/    # Unity project configuration
├── *.cs                # C# project/source files
└── Project EVA.slnx    # .NET solution metadata
```

## 🚀 Getting Started

### Prerequisites

- Unity Hub
- Unity **6000.3.9f1** or a compatible Unity 6 installation
- A desktop platform supported by the project's Unity configuration

### Open the project

1. Clone the repository:

```bash
git clone https://github.com/AfifFaour/Project-EVA.git
```

2. Open Unity Hub.
3. Select **Add project from disk** and choose the cloned repository.
4. Open the project using Unity 6000.3.9f1.
5. Let Unity import/build its asset cache.
6. Open the project's gameplay scene and press **Play**.

## 🎯 What This Project Demonstrates

Project EVA demonstrates practical game-programming concepts including:

- State-driven gameplay loops.
- Turn-based combat design.
- Timing-based defensive mechanics.
- Data-driven balancing with ScriptableObjects.
- Inventory and economy systems.
- Event-driven UI updates.
- Modular interaction interfaces.
- Player progression and world scaling.
- Combat feedback and game feel.

## 📌 Status

Completed university game-development project.

## 👤 Author

**Afif Faour** — https://github.com/AfifFaour
