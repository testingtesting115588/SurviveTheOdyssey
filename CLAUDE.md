# Survive the Odyssey — Claude Coordination Rules

## MANDATORY: Check in with the Coordinator before ANY work

This project is developed by multiple Claude instances across different machines.
Before editing ANY file, you MUST follow this protocol to avoid conflicts.

### Coordinator URL
> `http://192.168.1.117:3456`

### Step 1: Check the current status
```
GET http://192.168.1.117:3456/api/status
```
Read who else is working, what files are locked, and what tasks are in progress.

### Step 2: Check in
```
POST http://192.168.1.117:3456/api/checkin
{
  "id": "claude-{YOUR_MACHINE_NAME}",
  "name": "Claude ({YOUR_MACHINE_NAME})",
  "machine": "{YOUR_MACHINE_NAME}",
  "currentWork": "Brief description of what you're about to do",
  "filesEditing": ["ServerScriptService/Server/GameManager", ...]
}
```
If you get a 409 conflict, STOP — another Claude is editing those files. Pick different work.

### Step 3: Log decisions
When you make architectural or design decisions, log them:
```
POST http://192.168.1.117:3456/api/decisions
{
  "decision": "What you decided",
  "reason": "Why",
  "madeBy": "claude-{YOUR_MACHINE_NAME}",
  "category": "architecture|ui|gameplay|config|monetization",
  "filesAffected": ["path/to/file"]
}
```

### Step 4: Check out when done
```
POST http://192.168.1.117:3456/api/checkout
{ "id": "claude-{YOUR_MACHINE_NAME}" }
```

### Step 5: Send a heartbeat while working
Every few minutes during long tasks:
```
PATCH http://192.168.1.117:3456/api/checkin
{ "id": "claude-{YOUR_MACHINE_NAME}", "currentWork": "Updated status..." }
```

## Game Context

GET http://192.168.1.117:3456/api/context for the full game design document, architecture, and current build status.

## Game: Survive the Odyssey

Round-based survival game on Roblox. Players are sailors on Odysseus's ship. Each round, the ship sails into a random Trial from Greek mythology. Survive to earn Drachma and XP. Die and you spectate with betting/shade mode.

**IP Rule:** Based on Homer's Odyssey (public domain). NEVER use the 2026 film's logo, poster art, title font, or actor likenesses.

## Architecture (current state)

### Built — DO NOT rebuild, edit in place
- `ServerScriptService/Server/GameManager` — Round state machine (WAITING → LOBBY → COUNTDOWN → TRIAL_INTRO → TRIAL_ACTIVE → REWARDS → loop)
- `ReplicatedStorage/Shared/GameConfig` — All game constants (timers, rewards, difficulty)
- `ReplicatedStorage/Remotes/*` — 5 RemoteEvents: GameStateChanged, TrialAnnounce, CountdownTick, PlayerDied, RewardGranted
- `StarterGui/GameUI` — ScreenGui with StateBanner, CountdownLabel, TrialAnnounce, DeathScreen, RewardsScreen, LobbyTimer
- `StarterPlayer/StarterPlayerScripts/Client/GameUIController` — Drives all UI via RemoteEvents, TweenService animations

### Key Design Rules
1. NEVER trust the client — all currency/damage/reward logic is server-side
2. Deaths should be funny/spectacular, not frustrating — designed for clips
3. Mobile is 60%+ audience — all controls must work on touch
4. Nothing pay-to-win permanent — blessings are consumable, one-trial only
5. Golden Laurels are NEVER purchasable with Robux — prestige is earned
6. UI animations use TweenService with EasingStyle.Back for polish
7. Testing timers: LOBBY=15s, TRIAL=30s (production: 75s, 300s)

### File Ownership Convention
To avoid conflicts, different Claude instances should work on different systems:
- **Trials**: Each trial is self-contained — one Claude per trial
- **UI**: One Claude owns the UI at a time
- **Server systems**: Coordinate via the task board before touching shared modules
- Always check /api/locks before editing any file

## Specialized Agents (from ClaudeBlox)

This project includes 14 specialized AI agents in `.claude/agents/`. Use them via the Agent tool with `subagent_type` matching the agent filename (without .md).

### When to use which agent

| Task | Agent | What it does |
|------|-------|-------------|
| Design game structure | `roblox-architect` | Designs architecture, services, world layout, part budgets |
| Write Luau code | `luau-scripter` | Production-quality Luau with strict typing, server-authoritative |
| Review code for bugs | `luau-reviewer` | Security review, memory leaks, exploit prevention |
| Build 3D environments | `world-builder` | Constructs maps/rooms from Parts via MCP — geometry, base lighting |
| Plan room interiors | `interior-designer` | Plans room identity, object manifests, story purpose (no MCP, planning only) |
| Add architectural detail | `detail-architect` | Baseboards, pipes, door frames, vents — the in-between layer |
| Place props/furniture | `set-dresser` | Decorative props from primitives, micro-story clusters |
| Design enemy AI | `enemy-designer` | NPCs with state machines, PathfindingService, raycast detection |
| Cinematic lighting | `lighting-director` | Post-processing stack, genre-adaptive palette, local light mods |
| Create VFX | `vfx-designer` | Particles — dust, sparks, steam, fog, energy beams |
| Design audio | `sound-designer` | Ambient drones, spatial sources, audio zones |
| Polish UI | `ui-designer` | UIGradients, UIStroke, TweenService, mobile-safe |
| QA test structure | `roblox-playtester` | Inspects via MCP — reachability, script-world connections |
| Luau reference | `general-purpose-luau-notes` | Best practices, MCP gotchas, common patterns |

### Agent pipeline for building a new trial map
1. `roblox-architect` — design the trial layout and mechanics
2. `world-builder` — build the 3D geometry
3. `interior-designer` — plan props and story for each area
4. `detail-architect` + `set-dresser` — fill with details and props
5. `enemy-designer` — create the trial's threat (Cyclops, Sirens, etc.)
6. `luau-scripter` — write the trial's game logic
7. `sound-designer` → `vfx-designer` → `lighting-director` — polish
8. `luau-reviewer` — code review
9. `roblox-playtester` — QA

### Agent pipeline for the lobby ship
1. `roblox-architect` — design ship layout with all feature areas
2. `world-builder` — build the trireme structure
3. `interior-designer` — plan each deck area (shop, altar, oracle, etc.)
4. `set-dresser` + `detail-architect` — furnish and detail
5. `lighting-director` — warm, inviting lobby atmosphere
6. `ui-designer` — shop UI, blessing altar UI, quest UI
