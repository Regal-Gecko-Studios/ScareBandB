---
title: 'Ghost Character'
slug: /game-design/ghost-character
sidebar_position: 6
---

# Ghost Character <!-- omit from toc -->

## Table Of Contents <!-- omit from toc -->
- [Codex Build Notes](#codex-build-notes)
  - [Assets to Create](#assets-to-create)
  - [Mapping Setup](#mapping-setup)
  - [Movement Logic](#movement-logic)
    - [Grounded Mode](#grounded-mode)
    - [Flight Mode](#flight-mode)
    - [Shared Rules](#shared-rules)
  - [State Logic](#state-logic)
  - [Suggested Implementation Split](#suggested-implementation-split)
    - [Player Controller](#player-controller)
    - [Ghost Character](#ghost-character)
    - [Camera Component / Spring Arm](#camera-component--spring-arm)
  - [Acceptance Criteria](#acceptance-criteria)
  - [Abilities](#abilities)
  - [Interactions](#interactions)
  - [Proximity Chat](#proximity-chat)
  - [Replication (Networking)](#replication-networking)
  - [Game Lore](#game-lore)
    - [Option A:](#option-a)
  - [Gameplay Loop](#gameplay-loop)
    - [Option A:](#option-a-1)
    - [A round consists of:](#a-round-consists-of)
      - [Notes:](#notes)
      - [Notes:](#notes-1)
    - [Twilight](#twilight)
    - [Progression:](#progression)
  - [Game Features](#game-features)
    - [Phase 1 Must Haves:](#phase-1-must-haves)
  - [Game Goal](#game-goal)
  - [Game settings](#game-settings)


## Overview

This page will cover the design and functions of the player character. Locomotion, Abilities, Stats, Interactions...

---

## Locomotion
Enhanced Input system.

### Standard Motion
- The **camera forward direction defines the character’s true forward** at all times.
- Movement input must be interpreted **relative to camera direction**, not world direction.
- **Left and right movement are always strafe inputs**.
- Strafing does **not** rotate the character away from the camera-defined forward.
- The ghost should remain visually and mechanically oriented to the camera-defined forward direction during movement.
- **Lock-on behavior**, if enabled later, should still preserve camera-defined forward as the reference for locomotion. Meaning instead of camera orbit, the ghost 3d model will turn to face whatever is locked on to.
- For MVP, the default movement behavior is **standard grounded traversal**. Essentially wsad standard character controller.
- Enabling flight can be an enabled via an ability that uses stamina.
- Flying will use wsad for normal traversal but q and e for up and down, **camera-dependent forward movement** with **no inverted yaw**.

---
### Input Actions

#### `IA_Move`
- **Value Type:** `Axis2D`
- **Purpose:** Primary movement input
- **Sources:**
  - `W / S / A / D`
  - `Gamepad Left Stick`
- **Behavior:**
  - `Y+` = move forward relative to camera
  - `Y-` = move backward relative to camera
  - `X-` = strafe left relative to camera
  - `X+` = strafe right relative to camera

#### `IA_Look`
- **Value Type:** `Axis2D`
- **Purpose:** Camera look input
- **Sources:**
  - `Mouse X / Mouse Y`
  - Optional `Gamepad Right Stick`
- **Behavior:**
  - Updates camera rotation
  - Camera rotation updates the character’s true forward reference
  - Yaw must remain non-inverted for flight control

#### `IA_FlightToggle`
- **Sources:**
- `Spacebar`
- **Value Type:** `Bool`
- **Purpose:** Switches between grounded control and flight control for testing
- **Temporary Use:**
  - Can be exposed as a **debug checkbox** in Blueprint, Details panel, or test UI
- **Behavior:**
  - `true` = flight control enabled
  - `false` = grounded control enabled

---

### Keyboard and Gamepad Mapping

- `W` → `IA_Move` `Y+`
- `S` → `IA_Move` `Y-`
- `A` → `IA_Move` `X-`
- `D` → `IA_Move` `X+`
- - `Q` → `IA_Move` `Z+`
- - `E` → `IA_Move` `Z-`
- `Left Stick` → `IA_Move`
- `Mouse X / Mouse Y` → `IA_Look`
- Optional test key:
  - `Spacebar` → `IA_FlightToggle`



### Grounded Movement Behavior

- Movement uses the camera’s yaw-facing direction as the reference frame.
- Forward and backward move along the camera-facing forward axis.
- Left and right are strafes along the camera-facing right axis.
- Character movement remains camera-oriented, not input-facing.
- No automatic turning toward movement direction.



### Flight Movement Behavior

- Movement uses the camera direction as the reference frame.
- Forward always means moving in the direction the camera is facing.
- Left and right remain strafes relative to the camera.
- Flight keeps the same input language as grounded mode so the player does not learn a second control scheme.
- The ghost is free from ground constraints while flight is enabled.


# Codex Build Notes

## Assets to Create

- Create `IA_Move` as an **Axis2D Input Action**.
- Create `IA_Look` as an **Axis2D Input Action**.
- Create `IA_FlightToggle` as a **Bool Input Action**.
- Create `IMC_Ghost_Default` as the main **Input Mapping Context**.
- Add all mappings to `IMC_Ghost_Default`.
- Add `IMC_Ghost_Default` to the player at startup through the **Enhanced Input Local Player Subsystem**.

---

## Mapping Setup

- Map `WASD` into `IA_Move` as a 2D movement vector.
- Map `Left Stick` into `IA_Move`.
- Map `Mouse X / Mouse Y` into `IA_Look`.
- Map a debug key to `IA_FlightToggle`.
- Bind all three actions through `UEnhancedInputComponent`.

---

## Movement Logic

- Read `IA_Look` and rotate the camera.
- Build movement from the **camera rotation**, not from actor rotation.

### Grounded Mode
- Use camera yaw only.
- Flatten forward and right vectors to the ground plane.
- Apply movement with forward/back and strafe values.

### Flight Mode
- Use full camera direction for forward movement as needed.
- Preserve left/right strafing relative to the camera.
- Do not invert yaw.

### Shared Rules
- Do not rotate the character toward movement input.
- Keep the character facing the camera-defined forward direction while moving.

---

## State Logic

- Add a boolean variable: `bFlightEnabled`
- Expose `bFlightEnabled` as a **checkbox for testing**
- When `bFlightEnabled = true`
  - Enable flight movement settings
  - Disable ground constraint behavior
- When `bFlightEnabled = false`
  - Enable grounded movement settings
  - Restore ground-based movement behavior

---

## Suggested Implementation Split

### Player Controller
- Owns input setup
- Adds Mapping Context on Begin Play

### Ghost Character
- Receives move/look/toggle callbacks
- Performs locomotion logic

### Camera Component / Spring Arm
- Defines the directional reference for true forward

---

## Acceptance Criteria

- Pressing `W` always moves the ghost forward relative to the camera.
- Pressing `S` always moves the ghost backward relative to the camera.
- Pressing `A / D` always strafes left/right relative to the camera.
- Rotating the camera immediately changes what counts as forward.
- In flight mode, the ghost is not bound to the ground.
- Toggling the checkbox cleanly swaps between grounded and flight control without changing the input scheme.

## Abilities
Radial menu for abilities: a dynamic radial menu where each wedge adjusts size for the amount of abilities the player character currently has.

Starting abilities now:

**Push/Pull:** Physics based manipulation of NPCs via a force on a bone of their skeleton

**Voices:** Mimic an NPC voice to lure or scare another NPC. (If mimicked NPC is in the room it will scare all NPCs that see them, otherwise it will lure NPCs to that location)

**Possession:** Take control of the NPC and puppet them.

**Suggestion:** Influence the AI of an NPC to go to a specific location or interact with a specific thing in the house.

**Scratching:** Does base damage and severely scares an NPC

**Recharge:** Interact with electronic items to drain them and regain stamina (Ghost Juice).



## Interactions
Interactions with light switches, physics objects, doors, etc are standard and are not abilities. These drain stamina (Ghost Juice)

## Proximity Chat
Multiplayer characters will be able to use their own voice for certain abilities, additionally, talk to each other based on distance. The further the player is the lower the volume to listening players.

## Replication (Networking)

All player locations, Animations playing, etc...

## Game Lore

### Option A:
You and your friends are recently deceased people recruited by Scare B&B to scare people out of houses. Your boss is a reaper that gives you assignments. Sort of a monster's Inc type beat. in order to rest you have to scare out peole from x houses.

Vibe is light, funny, non-serious, and more game oriented. Scare people out of the house in three rounds to win the game. Subsequent sessions or rounds introduce differernt locations entirely as part of the "assignment" vibe. A employed ghost type beat.


## Gameplay Loop

### Option A:
A gameplay session is divided into 3 rounds, or Days.

### A round consists of:
- During the Day (10 mins)
    - Gather information
      - Listen to conversations from the humans
      - Recognize patterns in their movement and habbits
      - Search the house for available Items or Interactables.
    - Strategize with other players to lay traps and set up ideas for night time attack.
    - No Abilities
  #### Notes:
  scares during the day are possible, and yield more points, however the humans will scramble their decisions for plans and their behavior accordingly.

  - Example: Marybeth and Donna are talking about swimming at night. Player 1 hears this and decides to leave them alone and set a trap near the pool, or decide to go out to the pool for a scare. PLayer 2 however finds marybeth in the bathroom and scares her. This now triggers Marybeth to not go to the pool and instead stay in her bedroom. This screws up PLayer 1's plan, but PLayer 2 gets x2 scare points.
  - Daytime ablities that ARE allowed will cost a lot. NPCs are more difficult to scare, but if you do, its a big payoff.

- During the Night (10 mins)
  - Execute on the information gathered
    - NPCs will be doing what they talked about in the day
    - Locations will be known by players in advance, giving them a head start on the scares
    - House map is familiar now and easier to navigate
  - Traps are tripped
  - Abilities are enabled
  #### Notes:
  NPCs scare easier.
  
### Twilight
 - Choose new powers based on fear points via computer in the attic.
 - Synergize with players powers
 - Discuss plan for player playstyle diversity
 - Begin next round once all players finish their loadouts

### Progression:
You and your friends must scare everyone out before 3 days pass. if not, you lose. if you win, it takes you to a different house. You begin a new session.

## Game Features

### Phase 1 Must Haves: 
- NPCs hold a value for current fear
  - NPCs must somehow aquire fear from Ghost Interactions
- NPCs must navigate the world
  - Interaction points
- Ghosts can pick up and interact with physics based objects.
  - Ghosts Need Stamina that drains when interacting with objects


**NPC Class**
- Skeletal Mesh
- MovementController
- Simple capsule collision
- View Cone (Collider most likely)
- Billboard Sprite with transform above head.
- Audio Player

**NPC Personalities, and fears**

**Simple:** NPCs are all the same fundamentally
  - Wander around
  - Conversations
  - Specific Fears
    - Scared of the dark: x2 scare points for scares in night time
    - Glutton: Always eating, cooking, drinking
    - Skeptic: x0.3 multiplier to being scared, more difficult in general

**Expanded:** NPCs have attributes based on personalities that drive actions
  - Fear Tolerance
  - Skepticism
  - Health
  - Toilet
  - Hunger
  - Thirst

**Ghost Attributes**
Holder for
   - Scare Events
       - Scare Locations
       - Scare NPC Activity
       - Scare NPC
- Scare Points Derrived form those events

## Game Goal

## Game settings
