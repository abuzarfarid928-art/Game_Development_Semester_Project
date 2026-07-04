# EcoShift 🌍

A 2D Unity game jam project built around the social issue of **Environmental Pollution**.

> Semester Project — Game Jam | Individual Project | Unity Engine (2D)

## About the Game

EcoShift puts you in control of a character on a mission to clean up a polluted town before pollution takes over completely. Collect scattered litter, sort it into the correct recycling bins, and clean up toxic waste hazards — every correct action lowers the Pollution Meter and raises your Cleanliness Score, while every mistake pushes pollution back up.

The goal of the game is to raise awareness that pollution isn't caused by one big event — it builds up from small, everyday choices, and it can be reversed through small, consistent positive actions too.

## Theme

- **Category:** Social Issue
- **Topic:** Environmental Pollution

## Gameplay

- **Objective:** Reach the target Cleanliness Score before the Pollution Meter hits 100%
- **Controls:** WASD / Arrow Keys to move, **Left Mouse Click** or **`E`** to pick up nearby litter, `E` to clean toxic waste hazards
- **Mechanics:**
  - Pick up nearby litter using either a left mouse click or the `E` key — whichever you prefer (one item at a time)
  - Carry litter to the matching recycling bin (Plastic, Paper, Glass) — wrong bin increases pollution
  - Stand in a toxic waste puddle and press `E` to clean it up for a bonus
  - Pollution rises steadily over time, adding urgency
- **Win Condition:** Cleanliness Score reaches its target
- **Lose Condition:** Pollution Meter reaches 100%

## Features

- Main Menu with Play / How to Play / Quit
- Full playable gameplay level with a clear objective
- Pollution Meter and Cleanliness Score HUD
- Win screen and Game Over screen, each with Restart and Main Menu options
- Background music and sound effects (pickup, correct/wrong sort, win, lose)
- Pause menu

## Built With

- Unity Engine (2D)
- C#

## Project Structure

```
Assets/
├── Scripts/
│   ├── PlayerController.cs      # Player movement + carrying logic
│   ├── LitterItem.cs            # Litter pickup behavior
│   ├── RecycleBin.cs            # Sorting logic (correct/incorrect bin)
│   ├── HazardItem.cs            # Toxic waste cleanup mechanic
│   ├── PollutionManager.cs      # Pollution meter, score, win/lose checks
│   ├── GameManager.cs           # Scene flow, pause, restart
│   ├── UIManager.cs             # HUD and end-screen updates
│   ├── AudioManager.cs          # Music and SFX (persists across scenes)
│   ├── MainMenuController.cs    # Main menu button logic
│   └── LitterType.cs            # Shared litter category enum
├── Scenes/
│   ├── MainMenu.unity
│   └── Game.unity
├── Sprites/
└── Audio/
```

## How to Run in Unity

1. Clone this repository:
   ```
   git clone <your-repo-url>
   ```
2. Open the project folder in **Unity Hub** (Unity 2021 LTS or newer recommended).
3. Open the `MainMenu` scene from `Assets/Scenes/`.
4. Press **Play** in the Unity Editor.

## Playable Build

A Windows executable build is included/linked separately as required by the assignment submission (see `/Build` folder or the link provided in the design document).

## Design Document

The full design document (theme, inspiration, gameplay breakdown, screenshots, and challenges faced) is included in this repository as `EcoShift_Design_Document.docx`.

## Asset Usage

This project uses free/open-source assets and/or self-created assets. No third-party project has been submitted as original work; all major systems were implemented and are fully understood by the developer for the purpose of the lab exam demonstration.

## Author

Abu Zar Farid
