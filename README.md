# Level Design Demo

A first-person exploration level built in **Unreal Engine 5.8**. The player explores a castle environment with tunnels, a maze and a bridge, follows in-world signs and hints, and finds a key to unlock a locked door. Sound and particle effects set the mood throughout.

![Cave shrine lit by torches at the end of a tunnel](Docs/cave-shrine.webp)

![Castle seen through a cave opening, with fireflies](Docs/castle-view.webp)

![Canyon path leading to a cave entrance](Docs/canyon-entrance.webp)

## What I built

The project starts from Unreal's First Person template. Everything below is my own work:

- **Level layout and custom geometry.** I modelled 29 meshes in-engine with Unreal's Modeling Tools (cube grid, boolean and merge operations), including the chamber, tunnel, maze, bridge, ramp, path, pillars, alcove, windows, door opening and a hollow tree. They're in `Content/NewMeshes`.
- **Key-and-door interaction in Blueprints.**
  - `BP_Key` shows an interact prompt and can be picked up.
  - `BP_Door` checks whether the player has the key before it opens.
  - Both talk through two Blueprint interfaces, `BPI_Interact` and `BPI_Door`, so new interactable objects can reuse the same system.
  - The prompt is a widget, `P_interact`.
- **Guidance through the level.** In-world signs and posters (`kindgom_text1–5`, `poster_text1–3`) and a cave hint (`cave_hint1`) steer the player without a tutorial screen.
- **Sound design.** Ambient sounds for the castle, ocean, fire and fireflies, effect sounds for the door and key, and a cave reverb effect (`Content/Audio`).
- **Visual effects.** Niagara particle systems for fire, two firefly effects, fireworks and a splash.

## Requirements

- Unreal Engine **5.8**, installed through the Epic Games Launcher
- A Windows, macOS or Linux machine that can run UE5

## Getting started

1. Clone the repository:
   ```
   git clone https://github.com/hui0w0/Level-Design.git
   ```
2. Open `MyProject.uproject` in Unreal Engine 5.8.
3. Open the main level, `Content/FirstPerson/Maps/scene`.
4. Press **Play** to walk through the level in first person.

## Controls

| Action | Input |
| --- | --- |
| Move | W A S D |
| Look | Mouse |
| Jump | Space |
| Interact | Shown on the on-screen prompt next to the key and door |

## Project structure

| Folder | Contents |
| --- | --- |
| `Content/FirstPerson/Maps` | Main level (`scene`) |
| `Content/NewMeshes` | My custom level meshes |
| `Content/BP_Key`, `BP_Door`, `BPI_*` | Key and door Blueprints and their interfaces |
| `Content/Audio` | Level sound effects and ambience |
| `Content/FirstPerson/Blueprints` | First-person character and game mode (template) |
| `Content/LevelPrototyping`, `Content/Characters`, `Content/DemoTemplate` | Unreal template assets |
| `Config` | Project and engine settings |

Generated folders (`Saved/`, `Intermediate/`, `DerivedDataCache/`, `Binaries/`, `Build/`) aren't tracked. Unreal rebuilds them the first time you open the project.

## Author

Chan Rou Hui · [LinkedIn](https://www.linkedin.com/in/chan-rou-hui/) · [Portfolio](https://hui0w0.github.io/PD/) · [GitHub](https://github.com/hui0w0)
