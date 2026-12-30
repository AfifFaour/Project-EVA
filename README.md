# Project EVA

A 3D action RPG prototype built in Unity, featuring open-world exploration, turn-based combat, timed parrying, character progression, inventory management, and interactive NPCs.

![Unity](https://img.shields.io/badge/Engine-Unity%206-lightgrey?logo=unity)
![C%23](https://img.shields.io/badge/Language-C%23-239120?logo=csharp)
![Render%20Pipeline](https://img.shields.io/badge/Render%20Pipeline-URP-blue)

## Overview

Project EVA is a university game-development project focused on modular gameplay systems and event-driven communication. Players explore a 3D environment, interact with characters and objects, and enter turn-based encounters where timing and character progression shape combat.

## Gameplay

**Exploration**
- Third-person movement and mouse-controlled camera.
- Interactable NPCs, merchants, loot containers, and world pickups.
- Collectible materials, currency, consumables, and equipment.

**Combat**
- Dedicated battle arenas and camera framing.
- Turn-based player and enemy actions.
- Basic attacks, weapon skills, and item usage.
- Timed parry mechanic influenced by Agility.
- Combat feedback through hit, parry, camera, and defeat effects.
- Experience and material rewards.

**Progression and inventory**
- Strength, Agility, and Intelligence attributes.
- Experience-based levelling and stat points.
- Weapon upgrades with material costs and upgrade tiers.
- Merchant economy, loot rewards, and inventory management.
- World-level scaling based on accumulated experience.

## Systems and architecture

| Area | Representative systems |
|---|---|
| Game state | GameManager, WorldManager, CombatManager |
| Player | PlayerController, PlayerStats, Inventory, WeaponHandler |
| Combat | EnemyUnit, EncounterTrigger, BattleArenaSetup, CombatUI |
| Interaction | IInteractable, NPC, Merchant, LootBox, WorldPickup |
| Interface | UIManager, CharacterStatsUI, InventoryUI, WeaponUpgradeUI |
| Game data | ScriptableObjects and GameData.cs |

The project uses managers to coordinate major systems, events to notify UI about state changes, and ScriptableObjects to keep gameplay data configurable. Gameplay responsibilities are divided across focused components rather than concentrated in a single controller.

## Technology

- Unity 6 (project version 6000.3.9f1)
- Universal Render Pipeline
- C#
- ScriptableObjects
- Unity UI
- Particle and camera effects

## Open the project

1. Install Unity Hub.
2. Clone the repository:

   ```bash
   git clone https://github.com/AfifFaour/Project-EVA.git
   ```

3. Add the cloned folder to Unity Hub.
4. Open it with Unity 6000.3.9f1.
5. Allow Unity to import the assets, then open the gameplay scene and press **Play**.

## What it demonstrates

- State-driven gameplay and turn-based combat.
- Timing-based defensive mechanics.
- Data-driven balancing with ScriptableObjects.
- Inventory, economy, and progression systems.
- Event-driven UI updates and modular interaction interfaces.

## Project status

Completed university game-development project.

## Author

**Afif Faour** · [GitHub](https://github.com/AfifFaour)
