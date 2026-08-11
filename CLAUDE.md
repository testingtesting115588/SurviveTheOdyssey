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
