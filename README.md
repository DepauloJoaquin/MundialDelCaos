# Mundial del Caos

A 2v2 arcade football game built in Unity and C#. Players compete in fast-paced local matches using passes, shots, tackles, and a special dribbling ability called *Gambeta*.

This collaborative project showcases gameplay programming, event-driven software architecture, and rule-based game AI.

## Project overview

- **Engine:** Unity 2022.3.62f3
- **Language:** C#
- **Genre:** 2D arcade sports
- **Input:** Unity Input System (keyboard and gamepad)
- **Project type:** Team project

## Gameplay features

- Fast-paced 2v2 football matches with team selection.
- Passing, shooting, tackling, and special dribbling mechanics.
- Dynamic player-control switching during play.
- AI-controlled teammates, opponents, and goalkeepers.
- Match timer, scoring, pause, restart, and results screens.

## My contributions

**Joaquín Depaulo — Gameplay Programmer**

My main contributions were the gameplay architecture, state machines, and artificial intelligence systems.

### Event-driven architecture — Observer pattern

Implemented an event-based communication system using C# events and delegates. Match lifecycle events are published by the game state manager and consumed by systems that need to respond, reducing direct dependencies between gameplay, audio, and UI logic.

The game manager also exposes score, timer, team selection, and match result events for the UI.

```mermaid
flowchart TD
    GSM["GameStateManager"] -->|"Match lifecycle events"| GM["GameManager"]
    GSM -->|"Goal and match-end events"| AM["AudioManager"]
    GSM -->|"Goal, pause and resume events"| TC["TeamController"]
    GSM -->|"Goal event"| B["Ball"]
    GM -->|"Score, timer and result events"| UI["UIManager"]
```

**Key scripts:** `GameStateManager.cs`, `GameManager.cs`.

### Finite state machines — State pattern

Designed and implemented two state machines to organize gameplay behavior:

- **Match state machine:** manages menu navigation, match start, active play, pause, goals, restart, and match end through individual state classes and explicit transitions.
- **Player state machine:** organizes individual footballer behavior into idle, walk, run, pass, shoot, tackle, dive, and stun states, with distinct state entry, update, and exit behavior.

This approach separates state-specific logic from transition management and provides a clear structure for extending gameplay behaviors.

**Key scripts:** `GameStateManager.cs`, `GameStates.cs`, `PlayerStateManager.cs`, and `PlayerState.cs`.

### Field player AI

Developed rule-based decision-making for both allied and opposing AI-controlled footballers. Their behavior adapts to ball possession and relative player positions:

- When the ball is free, the closest eligible player pursues it.
- When a teammate has possession, supporting players reposition relative to the ball carrier and their formation.
- When the opposing team has possession, the closest AI player pressures the ball carrier and attempts to recover the ball, while others return to their positions.

Movement uses vector subtraction, normalized directions, distance-based weighting, and interpolation. Decision-making is separated from movement calculations and evaluated at timed intervals.

**Key script:** `AIBehaviour.cs`.

### Goalkeeper AI

Developed a dedicated behavior system for goalkeepers, combining positioning and rule-based threat detection:

- Tracks the ball along a bounded goal-line movement area.
- Returns toward the center of the goal when there is no immediate threat.
- Uses 2D raycasts to evaluate whether the ball's current movement or the ball carrier's facing/input direction points toward its own goal.
- Triggers a dive state when a nearby free ball or a potential goal threat is detected, with a cooldown between dive attempts.

**Key script:** `AIGoalKeeperBehaviour.cs`.

## Technical highlights

| Area | Techniques |
| --- | --- |
| Software architecture | Observer pattern, C# events and delegates, State pattern |
| Gameplay programming | Match lifecycle and character behavior state machines |
| Game AI | Rule-based decisions, possession-aware behavior, formation support |
| Game mathematics | 2D vectors, direction normalization, distance weighting, interpolation |
| Physics | 2D raycasting, proximity-based threat detection |

## Running the project

1. Open the full integrated Unity project in Unity Hub.
2. Use the Unity version specified in `ProjectSettings/ProjectVersion.txt` (2022.3.62f3).
3. Open `Assets/_Project/Scenes/MainGame.unity`.
4. Enter Play Mode.

## Collaboration

This game was developed as a team project. The gameplay features listed above describe the shared project; my individual contributions are detailed in the **My contributions** section. Dynamic player-control transfer was implemented by a teammate.
