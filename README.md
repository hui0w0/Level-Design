# Level Design Demo

A first-person level design demo built in **Unreal Engine 5.8**.

## Requirements

- Unreal Engine **5.8** (installed via the Epic Games Launcher)
- Windows, macOS or Linux machine capable of running UE5

## Getting started

1. Clone the repository:
   ```
   git clone https://github.com/hui0w0/Level-Design-Demo.git
   ```
2. Open `MyProject.uproject` in Unreal Engine 5.8.
3. The editor opens on the main level, `Content/FirstPerson/Maps/scene`.
4. Press **Play** to walk through the level in first person.

## Project structure

| Folder | Contents |
| --- | --- |
| `Content/FirstPerson/Maps` | Main demo level (`scene`) |
| `Content/FirstPerson/Blueprints` | First-person character and game mode |
| `Content/LevelPrototyping` | Blockout meshes, materials and interactables |
| `Content/NewMeshes` | Custom meshes made for this level |
| `Content/Characters`, `Content/Input` | Mannequin character and input mappings |
| `Config` | Project and engine settings |

## Controls

| Action | Input |
| --- | --- |
| Move | W A S D |
| Look | Mouse |
| Jump | Space |

## Notes

Generated folders (`Saved/`, `Intermediate/`, `DerivedDataCache/`, `Binaries/`, `Build/`) are not tracked. Unreal rebuilds them the first time you open the project.

## Author

Created by [hui0w0](https://github.com/hui0w0).
