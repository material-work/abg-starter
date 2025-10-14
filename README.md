# AsyncAutoBattler MCP Tutorial

Build your first AsyncAutoBattler team with help from our MCP server. You will edit the player JSON file, validate it with `validate_team`, run deterministic matches with `simulate_vs_example`, and review replays to understand what happened.

## Prerequisites

- An MCP-enabled client (e.g., Cursor) configured with our MCP server URL
- A Discord account

## Scope & Setup
- clone the public repo: `https://github.com/material-work/abg-starter`
- open `teams/player.json`. It includes chassis/weapon/game mode and an empty `behaviorTrees.tutorial.root` object. You will paste the examples into that `root` object.
- join our discord `https://discord.gg/JJubcQ3B2d` and run `/register` to receive the MCP connection string. This command will also helpm you configure your MCP-enabled editor (Cursor, Claude Code, etc.).

---

## Step 1 – Focused Fire Baseline
Keep pressure on the nearest enemy, fire as soon as the weapon is ready, and reposition when the target is too close or too far.

First, edit `player.json`. Replacing the behavior tree `root` section with this snippet

```json
{
  "id": "root",
  "type": "sequence",
  "children": [
    {
      "id": "lock_target",
      "type": "action",
      "action": "choose_target",
      "parameters": { "of": "enemies", "by": "nearest" }
    },
    {
      "id": "combat_selector",
      "type": "selector",
      "children": [
        {
          "id": "fire_when_ready",
          "type": "sequence",
          "children": [
            {
              "id": "target_within_range",
              "type": "condition",
              "condition": "distance_compare",
              "parameters": { "a": "self", "b": "target", "op": "<=", "value": 200 }
            },
            {
              "id": "weapon_ready_check",
              "type": "condition",
              "condition": "cooldown_ready",
              "parameters": { "source": "weapon", "threshold": 0 }
            },
            {
              "id": "trigger_attack",
              "type": "action",
              "action": "attack",
              "parameters": { "target": "bb.target" }
            }
          ]
        },
        {
          "id": "maintain_spacing",
          "type": "action",
          "action": "move_to",
          "parameters": { "target": "bb.target", "style": "maintain", "optimal": 160, "tolerance": 25 }
        },
        {
          "id": "close_distance",
          "type": "action",
          "action": "move_to",
          "parameters": { "target": "bb.target", "style": "approach", "min": 80, "max": 200 }
        }
      ]
    }
  ]
}
```

### MCP Prompts
Run the following prompts in your editor:
- `Use the ABG MCP tool to validate @teams/player.json`
- `Use the ABG MCP tool to simulate vs tutorial_step1_dummies`

### Replay Checklist
- Robots pick the nearest opponent first.
- They fire once the target is ≤200 units and the weapon is off cooldown.
- Out of range: they move toward the target. Too close: they back up to ~160 units (±25).

### Key Lines Explained
- `choose_target` with `of: "enemies", by: "nearest"` locks the closest valid enemy and stores it on the blackboard as `bb.target` for later nodes.
- `distance_compare` checks the distance between `self` and `target`; the `op` and `value` parameters define the allowable range.
- `cooldown_ready` ensures the weapon’s cooldown is at or below the threshold before attacking (0 means “weapon is ready now”).
- `attack` fires at the current target when prior conditions succeed.
- `move_to` with `style: "maintain"` holds the target near `optimal` distance (± `tolerance`), while `style: "approach"` moves into the `[min, max]` band when out of range.

---

## Step 2 – Shielded Retreat Priority
Add survivability: retreat when shields dip to 50% or below, then resume the Step 1 combat loop once safer.

Replace the behavior tree from step 1 with the new behavior tree below:

```json
{
  "id": "root",
  "type": "sequence",
  "children": [
    {
      "id": "lock_target",
      "type": "action",
      "action": "choose_target",
      "parameters": { "of": "enemies", "by": "nearest" }
    },
    {
      "id": "priority_selector",
      "type": "selector",
      "children": [
        {
          "id": "retreat_branch",
          "type": "sequence",
          "children": [
            {
              "id": "low_shield_check",
              "type": "condition",
              "condition": "compare_stat",
              "parameters": { "of": "self", "stat": "shieldPct", "op": "<=", "value": 50 }
            },
            {
              "id": "retreat_to_safety",
              "type": "action",
              "action": "move_to",
              "parameters": { "target": "bb.target", "style": "retreat", "min": 260 }
            }
          ]
        },
        {
          "id": "fire_when_ready",
          "type": "sequence",
          "children": [
            {
              "id": "target_within_range",
              "type": "condition",
              "condition": "distance_compare",
              "parameters": { "a": "self", "b": "target", "op": "<=", "value": 200 }
            },
            {
              "id": "weapon_ready_check",
              "type": "condition",
              "condition": "cooldown_ready",
              "parameters": { "source": "weapon", "threshold": 0 }
            },
            {
              "id": "trigger_attack",
              "type": "action",
              "action": "attack",
              "parameters": { "target": "bb.target" }
            }
          ]
        },
        {
          "id": "maintain_spacing",
          "type": "action",
          "action": "move_to",
          "parameters": { "target": "bb.target", "style": "maintain", "optimal": 160, "tolerance": 25 }
        },
        {
          "id": "close_distance",
          "type": "action",
          "action": "move_to",
          "parameters": { "target": "bb.target", "style": "approach", "min": 80, "max": 200 }
        }
      ]
    }
  ]
}
```

### MCP Prompts

Run the following prompts in your editor:
- `Use the ABG MCP tool to validate @teams/player.json`
- `Use the ABG MCP tool to simulate vs tutorial_step2_dummies`

### Replay Checklist
- Robots back away when shields drop to 50% or below.
- Retreat continues until distance to target reaches ~260 units.
- Once safer, they resume the Step 1 attack-and-spacing loop and secure the win.

### Retreat Logic Explained
- `compare_stat` evaluates the robot’s own shield percentage; `op: "<="` and `value: 50` trigger the retreat branch when shields are low.
- `move_to` with `style: "retreat"` keeps moving away until the distance to the target is at least the `min` value (260 here). Adjust this value to tune how far your bots kite before re-engaging.
- The selector order enforces priority: retreat if shields demand it, otherwise follow the attack and movement options from Step 1.


# Congratulations!

You’ve completed the tutorial

## Keep Going
- Explore available behavior nodes and experiment with new combinations using the wiki: https://async-auto-battler-replay-viewer.vercel.app/
- Practice against more challenging premade opponents (e.g., tutorial_challenge_team1, tutorial_challenge_team2)
- Iterate: edit your team, validate, simulate, and review replays

### Multiplayer
- Challenge real players in Discord by using the `/setteam` command and passing in your `player.json` file.
- Once you are ready run a match using `/runmatch` with the gamemode `3v3-death`

### MCP Prompt ideas:
- give me a detailed list of actions and conditions I can use for my team
- simulate agaisnt tutorial_challenge_team1 and outline why my team is losing
- help me build a team that can do well against enemies that kite


---

## Troubleshooting
- Validation fails — MCP warnings usually point to missing or misspelled fields; check JSON syntax and node names.
- Robots refuse to move — Ensure `choose_target` runs before any `move_to` branch so a target exists when movement runs.
- Bots won’t fire — Increase the `distance_compare` threshold or confirm the weapon’s range supports 200 units.
- Retreat never triggers — Put the retreat branch first in the selector and verify shields actually hit 50% during the fight.
- Opponent ID errors — Re-run `list examples` via MCP and use the exact ID returned by the server.
