KIT: unity
FOR: Unity 6 games whose parts talk through EventsPublisher, with UI Toolkit screens
NEEDS: Unity's command line | unity --version | Install it, so that `unity --version` answers in a new console.
NEEDS: a Unity Editor that is installed | unity editors --no-banner | says Editor | Install a Unity 6 Editor with the Unity Hub.
BETTER WITH: git's large-file storage | git lfs version | says git-lfs | Without it pictures, models and sounds are committed whole.

## What this kit is

A game made with it talks between its parts only through events
([EventsPublisher](https://github.com/crawfis/EventsPublisher)), is divided and started as
[EndlessRunnerTemplate](https://github.com/crawfis/EndlessRunnerTemplate) is, has its
screens made as [ConsumerUI_RxGames](https://github.com/crawfis/ConsumerUI_RxGames) makes
them, and may use the effects of [UnityJuice](https://github.com/crawfis/UnityJuice). The
models build, try and photograph it through Unity's own command line, with no window.

- A system is an event domain. What one system offers another is its events.
- A piece is a Unity package, with a small Unity project beside it that tries it. The game
  is a Unity project that names every piece.
- Only Unity compiles and runs the code. Scenes and prefabs are made through the Editor
  and never written as text.

## What it needs

- The four repositories above, each cloned into one folder. `pack.md` names them, and
  setting up an application says what to clone while one is missing. Without
  `--platform <folder>` they are looked for in the folder Espalier's own folder is in.
- Unity's command line, `unity`, and an Editor. `unity editors` also lists releases that
  are not installed, so the line above looks for the folder of one that is.
- `git lfs`, where the game is kept in git: `repository/.gitattributes`, which Espalier
  copies into the game's folder, sends pictures, models, sounds and fonts to git's
  large-file storage. Without it they are committed whole. A host may count what is
  stored that way against a limit.
- No `CLAUDE TOOLS` line yet: no server with Unity's documents has been tried in a call.

## Where it stands

The way a piece is laid out, compiled, tested, played, photographed and built was tried
by hand with Unity 6000.6.9f1 and the `unity` program 1.0.1, on Windows, on 2026-12-31.
`pack.md` says at its end what was checked and what was not. No game has been built with
this kit on models yet, so expect it to be wrong in places.

The texts were written for a copy of Espalier that built only Unity games
([crawfis/Espalier-unity](https://github.com/crawfis/Espalier-unity), commit 2aa8a18:
`unity/pack.md` and `method/unity/`). They are here as they were there. The reasons for
them are choices U1 to U6 in that repository's `archive/unity-choices.md`.
