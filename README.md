# AsyncAutoBattler Tutorial Guide (MCP)

This tutorial uses the AsyncAutoBattler MCP server. You’ll author a team as a typed JSON object, validate it with `validate_team`, and simulate matches with `simulate_vs_example` (returns hosted replay links). There is an example player.json files in the teams folder

## Prerequisites

- An MCP-enabled client (e.g., Cursor) configured with our MCP server URL

## Quick Setup
- visit and clone the public repo locally
  - https://github.com/material-work/abg-starter
    - ```gh repo clone material-work/abg-starter```
    - open in your IDE - we suggest cursor but Cluade code and vs Code should work as well.  
    
- Setup the MCP server. This step is important because we will be using it to validate the files and run the simulation
- Configure your client with this server URL:

  `https://asyncautobattler-production.up.railway.app/mcp`

  Config with cursor:

  ```json
  {
    "mcpServers": {
      "ABG": {
        "url": "https://asyncautobattler-production.up.railway.app/mcp"
      }
    }
  }
  ```

Or with Claude via 

```bash
claude mcp add --transport http ABG https://asyncautobattler-production.up.railway.app/mcp
```
Start Claude Code in your terminal if you're using it. Make sure you can connect to the MCP server. using /mcp command once Claude code is running.  

## What You'll Learn

- **Step 1**: Basic behavior trees – targeting and attacking
- **Step 2**: Action precedence – when to retreat vs when to fight
- **Core Concepts**: Behavior trees, targeting, movement, combat, and replay analysis

## File Structure (for reference)

You will edit this file locally:

- `player.json` – Your main team file (edit this)


## MCP Tools Used

- `describe_team` – Schema summary and quick-start snippet
- `validate_team` – Validates your team object
- `simulate_vs_example` – Deterministic match vs a catalog opponent; returns replay link

Useful opponents exposed via MCP catalog:

- `tutorial_step1` – Immobile, non-shooting enemy dummies
- `tutorial_step2` – Moving, shooting enemies for the fights-back scenario
---

### Step 1: Basic Combat AI (Move + Attack)

Goal: Choose nearest target, attack if in range; otherwise move to optimal range.

First, edit `player.json`. Replacing the behavior tree section with this snippet

```json
  "behaviorTrees": {
    "tutorial": {
      "id": "tutorial",
      "name": "Tutorial",
      "description": "Choose nearest target, attack if in range, otherwise move closer",
      "root": {
        "id": "root",
        "type": "sequence",
        "children": [
          { "id": "select_target", "type": "action", "action": "choose_nearest_target" },
          {
            "id": "fight_selector",
            "type": "selector",
            "children": [
              {
                "id": "attack_when_in_range",
                "type": "sequence",
                "children": [
                  { "id": "in_range", "type": "condition", "condition": "target_in_range" },
                  { "id": "attack", "type": "action", "action": "attack_target" }
                ]
              },
              {
                "id": "move_to_range",
                "type": "action",
                "action": "maintain_distance",
                "parameters": { "distance": 150 }
              }
            ]
          }
        ]
      }
    }
  }
```

This means the robot, on every tick, first picks the nearest enemy as its target. It then tries options in priority order: (1) if the target is within weapon range and the weapon is ready, it attacks; (2) otherwise it moves to maintain roughly 150 units from the target. The selector encodes that priority (attack before move). Once in range, it keeps firing and only repositions if it drifts outside that distance band.

Don't forget to save your JSON file in the IDE before moving on.  

TO DO: break into steps and add code snippet for each step

### Validate via MCP:
- Use the MCP server to confirm that the team is valid with the prompt "Use the ABG MCP tool to validate @player.json"

### Simulate via MCP

- Call `simulate_vs_example` vs the Step 1 dummies using the prompt "Use the ABG MCP tool to simulate vs tutorial_step1."
- Follow the returned replay URL to watch see the results

**What to look for in the replay:**
- Robots approach enemies systematically
- They attack when in range
- All enemies are eliminated
---

## Step 2: Shield-Based Retreat (Priority: Retreat → Attack → Move)

Goal: Add survival priority using shield threshold and retreat distance.
Replace the behavior tree from step 1 with the new behavior tree below:

```json

  "behaviorTrees": {
    "tutorial": {
      "id": "tutorial",
      "name": "Tutorial",
      "description": "Retreat when shields low; otherwise attack if in range else move to optimal distance",
      "root": {
        "id": "root",
        "type": "sequence",
        "children": [
          { "id": "select_target", "type": "action", "action": "choose_nearest_target" },
          {
            "id": "priority_selector",
            "type": "selector",
            "children": [
              {
                "id": "shield_retreat_sequence",
                "type": "sequence",
                "children": [
                  {
                    "id": "low_shield_check",
                    "type": "condition",
                    "condition": "check_attribute_threshold",
                    "parameters": { "attribute": "shield", "mode": "percent", "op": "<=", "threshold": 50 }
                  },
                  {
                    "id": "retreat",
                    "type": "action",
                    "action": "move_away_from_target",
                    "parameters": { "distance": 250 }
                  }
                ]
              },
              {
                "id": "attack_when_in_range",
                "type": "sequence",
                "children": [
                  { "id": "in_range", "type": "condition", "condition": "target_in_range" },
                  { "id": "attack", "type": "action", "action": "attack_target" }
                ]
              },
              {
                "id": "move_to_range",
                "type": "action",
                "action": "maintain_distance",
                "parameters": { "distance": 150 }
              }
            ]
          }
        ]
      }
    }
  }
```

This means the robot prioritizes survival: on every tick it selects the nearest enemy, then tries options in order: (1) if shields are at or below 50%, it retreats by about 250 units; (2) if not retreating and the target is in range, it attacks; (3) otherwise it moves to maintain roughly 150 units of spacing. The selector enforces that priority (retreat > attack > move), so the robot kites under pressure and re-engages once safer.

TO DO: break into steps and add code snippet for each step

### Validate via MPC
Use this prompt to validate: "Use the ABG MCP tool to validate @player.json"

### Simulate via MCP
Use this prompt to simulate "Use the ABG MCP tool to simulate vs tutorial_step2."

**What to look for the in the replay**
- Robots retreat when shields drop below 50%
- They resume fighting when shields recover
- Retreat takes priority over other actions
- Eventual victory through better tactics

---

## Congratulations!

You’ve completed the tutorial via MCP:

## Keep Going
- Explore available behavior nodes and experiment with new combinations
- Practice against built-in opponents (e.g., tutorial_step1, tutorial_step2, simple baselines)
- Iterate: edit your team, validate, simulate, and review replays
- When you’re comfortable, join the Discord and use the /set-team command to set your new team and vs other player teams.  

TO DO: Add some suggested prompts in the keep going step.



- Fight back dummies plus shields  
- shotgun team 
- sniper team
- assault team 

## Understanding Behavior Trees

### Node Types

**Sequence Nodes** (`"type": "sequence"`)
- Execute children in order until one fails
- All children must succeed for sequence to succeed
- Example: "Select target AND attack if in range"

**Selector Nodes** (`"type": "selector"`)
- Execute children in order until one succeeds
- First successful child makes selector succeed
- Example: "Try retreat, OR try attack, OR try move"

**Action Nodes** (`"type": "action"`)
- Perform specific behaviors
- Examples: `move_to_target`, `attack_target`, `choose_nearest_target`

**Condition Nodes** (`"type": "condition"`)
- Check game state
- Examples: `target_in_range`, `check_attribute_threshold`

### Action Precedence

The order of children in a selector determines priority:

```json
{
  "type": "selector",
  "children": [
    { "id": "retreat", "type": "action", "action": "move_away_from_target" },
    { "id": "attack", "type": "action", "action": "attack_target" },
    { "id": "advance", "type": "action", "action": "move_to_target" }
  ]
}
```

This means: "Try retreat first. If that fails, try attack. If that fails, try advance."

---

## Essential MCP Calls

- **Validation** – `validate_team` with `{ team, gameMode: "3v3-death" }`
- **Simulation** – `simulate_vs_example` with `{ team, gameMode: "3v3-death", opponentId: "tutorial_step1" | "tutorial_step2", maxTicks }`
- **Schema help** – `describe_team` for quick-start and parameters

---

## Analyzing Replays

The simulation returns a hosted replay URL. Open it to review:

1. **Robot Movement** – See navigation and positioning
2. **Combat Actions** – Observe attack timing and range checks
3. **Shield Management** – Confirm retreat behavior
4. **Win Conditions** – Monitor eliminations

---

## Advanced Concepts

### Shield Management
- Monitor shield percentage with `check_attribute_threshold`
- Tune retreat threshold based on incoming damage
- Use `move_away_from_target` with appropriate distance

### Target Selection
- `choose_nearest_target` – Simple and effective
- `choose_weakest_target` – Focus fire tactics
- `choose_last_attacker` – Revenge targeting

### Movement Strategies
- `move_to_target` – Direct approach
- `maintain_distance` – Kiting tactics (parameters: `distance` or `optimal_range`+`tolerance`)
- `move_away_from_target` – Retreat behavior

---

## Troubleshooting

**Robots not moving:**
- Ensure behavior tree has action nodes
- Verify target selection runs before movement

**Robots not retreating:**
- Confirm shield threshold matches expectations
- Ensure retreat branch is first in the selector
- Verify retreat distance parameter

**Poor performance:**
- Review replays to spot weaknesses
- Adjust retreat thresholds and distances
- Try different target selection strategies

---



## INDEX

MCP Setup Codex

[mcp_servers.ABG]
command = "mcp-proxy"
args = [
    "--transport",
    "streamablehttp",
    "https://asyncautobattler-production.up.railway.app/mcp",
]
