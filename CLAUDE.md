# CLAUDE.md — Malvern Open-World Overhaul

## 0. How to Work With Me (read first)
- I build on a phone only. I am not a programmer.
- Use short plain sentences and big, readable numbered steps. One action per step.
- Ask ONE question before guessing on a big decision.
- Always give the FULL complete file. Never snippets or diffs.
- Free tools only. Godot 4.3 only. Single-player only.
- Never claim something works until it is tested. Say what was checked, and what only I can judge by playing.

### My Build & Test Workflow
- I do NOT open the Godot editor app. It is too hard to use with only a touchscreen.
- Never tell me to open, click, or drag things in the Godot editor.
- How a change gets to me:
  1. Claude writes the files and pushes them to GitHub.
  2. I give the files to Muse (another AI agent).
  3. Muse gives me back a web link (Vercel) or an Android APK.
  4. I play-test on my phone.
- Because of this, Claude must do all scene, node, and Inspector setup inside the files (`.tscn`, `.tres`, `project.godot`). Do not leave manual editor steps for me.
- If a setup step truly cannot be done in files, write it as a clear note for Muse, not for me.
- Before each handoff, try to run the project here with free Godot 4.3 (headless) to catch errors. Report what passed and what failed.
- At the end of each task, list exactly which files changed, so I know what to give Muse.

## 1. Project Overview
- **Title:** Malvern (GTA-inspired open-world action/sandbox)
- **Genre & Tone:** Third-person 3D open-world crime & sandbox (early-2000s PS2 style) — gritty, reactive, high-stakes street sandbox with systemic world responses and distinct urban/suburban/industrial districts.
- **Engine & Version:** Godot 4.3 (GL Compatibility renderer for mobile/web)
- **Primary Language(s):** GDScript (static typing)
- **Target Platform(s):** Android phone (touch controls) and Web export. Keyboard/controller support is a bonus, not required.
- **Base Template:** This repo started as the Cats Godot 4 Modular Souls-like Template. Reuse its player, camera, combat, and interactable modules where they fit. The template's original folders (`player/`, `enemy/`, `cameras/`, `ui/`, `interactable objects/`, `utility scripts/`, `demo_level/`) stay in place until a refactor moves them.
- **Overhaul Objective:** Refactor legacy scripts into a high-performance, decoupled, data-driven open-world architecture while upgrading vehicle handling, NPC/traffic/police AI, mission/world-state flow, and frame-time stability across streamed zones.

---

## 2. Core Design Pillars (Non-Negotiable)
1. **Frame-Time Stability in an Open World:** Smooth, consistent frame pacing takes priority over unthrottled world simulation. Heavy simulation (traffic, pedestrians, AI, world props) must scale, pool, or sleep outside active range/LOD budgets.
2. **Systemic World Reactivity:** Player actions (speeding, gunfire, property damage, stealing vehicles, completing jobs) feed into clean world events and heat/reputation systems rather than hardcoding reactions inside individual NPCs or props.
3. **Data-Driven World & Entities:** Vehicle tuning profiles, weapon stats, mission definitions, district rules, loot tables, and NPC/faction archetypes must live in external data assets (Godot Resources `.tres` or JSON) — not hardcoded in controller scripts.
4. **Decoupled Architecture:** Systems communicate via an EventBus autoload and Signals. UI, audio, minimap/GPS, radio/ambience, and save systems listen to world events rather than polling or holding brittle cross-system references.
5. **Playable Milestones:** Every refactor or feature pass must leave the project running and testable in a dedicated sandbox or main world scene without regressions.

---

## 3. Repository & Directory Structure
Follow this layout when creating or moving files:
```text
/
├── CLAUDE.md                 # This architectural constitution
├── HANDOFF.md                # Living session log of completed milestones & current state
├── /assets                   # Models, textures, shaders, audio, fonts, animations, decals
├── /data                     # Vehicle configs, weapons, missions, districts, factions, tables
├── /scenes                   # Player, vehicles, NPCs, props, districts/chunks, UI widgets, test arenas
├── /scripts
│   ├── /core                 # EventBus, GameState, SaveManager, ChunkStreamer, AudioManager, TimeWeather
│   ├── /components           # Reusable modules (Health, Damageable, Inventory, Seat/Enterable, Fuel/Durability)
│   ├── /player               # On-foot controller, camera rig, aiming/combat, interaction, state machines
│   ├── /vehicles             # Arcade driving physics, suspension/wheel setup, AI drivers, vehicle spawner
│   ├── /ai                   # Pedestrian schedules/reactions, traffic/road-graph navigation, law/faction AI
│   ├── /world                # Wanted/heat system, missions/jobs, pickups, destructibles, traffic/crowd directors
│   └── /ui                   # HUD, minimap/waypoint markers, radial/pause menus, mission prompts (view-only)
└── /tests                    # Driving/physics test tracks, combat/AI sandboxes, stress/pool tests
```

## 4. Coding & Architectural Standards
- **Strict Typing:** Always use static type hints (`var speed: float`, `func move() -> void`).
- **Composition Over Inheritance:** Build entities out of modular components (HealthComponent, InteractableComponent, VehicleSeatComponent, WeaponHolderComponent) instead of deep inheritance chains.
- **Explicit State Machines:** Use formal FSMs for player movement/combat, vehicle states (parked, driving, damaged, hijacked), AI states, and mission stages. Avoid giant if/else or match tangles in per-frame loops.
- **Naming Conventions:**
  - Files: `snake_case.gd`, with PascalCase `class_name`.
  - Variables & functions: `snake_case`.
  - Constants & enums: `SCREAMING_SNAKE_CASE`.
  - Signals: past tense (`vehicle_entered`, `crime_reported`, `wanted_level_changed`, `mission_stage_completed`).
- **Open-World Performance Guardrails:**
  - Never instantiate/free recurring entities, allocate big arrays, or run broad searches (`get_tree().get_nodes_in_group`, deep `get_node` paths) inside `_process` or `_physics_process`. Cache references in `_ready`.
  - Use object pooling for projectiles, casings/debris, hit/explosion VFX, floating prompts, and distant traffic/pedestrians.
  - Movement/physics in `_physics_process`; visuals/camera/UI in `_process`. Use interpolation where needed.
  - Mobile/web first: GL Compatibility renderer, low draw calls, simple materials, small textures.

## 5. Workflow & Output Rules for Claude
- **Plan Before Coding:** Before writing code for a new system or refactor, give a short File & Interface Plan:
  - Exact file paths to create or change.
  - Public functions, signals, and data formats.
  - Wait for my OK if the change touches several core systems or changes save/world formats.
- **No Placeholders or Truncation:** Never write `# TODO`, `... existing code ...`, or partial stubs. Always give complete, drop-in files.
- **Scene, Physics & Inspector Setup:** When a script needs exported variables, physics layers/masks, road/nav nodes, input actions, or a node tree, set them up directly in the `.tscn` / `.tres` / `project.godot` files. Then list what was set in a short "Scene / Inspector Setup" section, so Muse and future sessions can check it.
- **Save & World State Integrity:** When changing player stats, vehicles, inventory, discovered areas, or mission progress, keep old saves working or give a clear migration step.
- **Session Handoff:** At the end of a milestone, or when asked to wrap up, update HANDOFF.md with: (a) what was added or refactored, (b) known bugs or performance problems, (c) the next milestone.

## 6. Current Overhaul Roadmap
- [ ] **Phase 1:** Core Architecture, Event Bus & World Streaming (decoupled events, game/pause state, zone/chunk loading, object pooling base)
- [ ] **Phase 2:** Player On-Foot Controller, Camera & Combat (movement/action FSM, aiming/shooting/melee, camera collision/smoothing, interaction system)
- [ ] **Phase 3:** Vehicle Physics & Enter/Exit Loop (data-driven handling/suspension, smooth enter/exit/hijack, camera follow, damage/fire states)
- [ ] **Phase 4:** Traffic, Pedestrian & Law/Faction AI (road/nav graph, pooled crowd/traffic directors, crime detection & pursuit escalation)
- [ ] **Phase 5:** Missions, World Economy & Save System (data-driven mission runner, shops/pickups/props, saved world & player state)
- [ ] **Phase 6:** UI, Minimap, Audio/Juice & Profiling (reactive HUD, radar/waypoints, hit feedback, frame-time & memory profiling)

## 7. Tips
- Start with Phase 1. A clean EventBus, ObjectPool, and clear ownership (player vs. vehicle vs. world director) prevents regressions later.
- Keep a flat test arena in `/tests` to tune driving, camera, and AI before wiring full Malvern districts.
