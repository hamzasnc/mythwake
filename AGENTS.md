# Mythwake v2

Mobile idle RPG in Unity 6 (URP, UI Toolkit, spine-unity 4.2), set in the world of Atheris. The v2 rebuild
(former branch `rebuild/v2`, now merged into `main`) started from scratch; nothing from the v1 code base is referenced or copied.

## Game design – source of truth

See `docs/GAME_DESIGN.md`.

## Rules for lore, names and design

- `docs/GAME_DESIGN.md` is the team's design document (Corex [HS]). Everything about the world, lore, races,
  factions, Fragment Aspects, buildings, systems, bosses and enemies comes from there.
- Do NOT invent new world/lore terms (names of aspects, races, factions, gods, places, currencies, systems).
  Use only what the doc names. If something is missing (e.g. the doc says "seven Fragment Aspects" but names
  only Ravak, Somnara, Envyra, Gorath, Veloria), say so and ask the team instead of filling the gap.
- Character names for new heroes are fine to propose, but they must fit the races and factions of the doc.
- When writing prompts, docs or in-game text, use the doc's wording and terms (English terms stay English).

## Code

- Architecture and folder layout: `docs/ARCHITECTURE.md`. Combat rules: `docs/COMBAT.md`. Progress and open points: `docs/STATUS.md`.
- Game rules live in `Mythwake.Core` (pure C#, no Unity, deterministic integer math). Unity layers only present
  state and forward input.
- Content is JSON under `Assets/Mythwake/Content`; heroes are `Content/Heroes/<id>/<id>.hero.json` next to their
  Spine export. Unknown JSON fields are load errors.
- Fast test loop outside Unity: `dotnet test Tools/CoreTests`. Run it after every change to Core or content.

## Server and tools

- `server/`: Go API (`mythwake/api`, e2e tests), a stateless .NET rules sidecar in `server/rules` that reuses
  `Mythwake.Core`, Postgres. Start with `server/dev.ps1` or docker-compose; never point it at a shared database.
- `Tools/ContentPipeline`: Python cut-in, kit and parts tools, plus a Spine 4.2 to 3.8 converter.
- `Tools/autopilot.ps1` expects `..\Builds\Windows\Mythwake.exe`, which does not exist yet: build first.

## Skills (in `.agents/skills`, Claude sees them via `.claude/skills`)

Pick by task; Codex calls them as `$name`, Claude auto-selects them or takes `/name`.
- C# in Core or Unity layers: `unity-csharp-scripting`. The content catalog asset (`ContentCatalog`, built from JSON): `unity-scriptableobjects`.
- Spine or Animator playback: `unity-animation`. Builds and size for mobile: `unity-build-pipeline`, `unity-build-size`.
- Save and load: `save-systems`. Screens and HUD (UI Toolkit): `game-ui-ux`. RPG stats and progression: `rpg`,
  but only within `docs/GAME_DESIGN.md`; never invent numbers or terms the doc does not name.
- These are generic upstream skills: where they disagree with this file or the docs, this file wins.
