## On Godot

- The language, the kind of project for each kind of piece, and how a version is shown to work are what the
  pack says, each a detail. Name the Godot this computer has, from `godot --version`, the `Sdk` version that
  goes with it, and the .NET SDK, from `dotnet --version`.
- Raise as points for the `tech-lead` seat, each with your proposal:
  - two dimensions or three, and the size of the game's own view in `project.godot`;
  - what it is played with: keys, a pointer, a controller, a touch screen;
  - where it has to run. Say plainly where the description asks for what the pack rules out: a game in a
    browser cannot be made this way;
  - whether it has test projects, and of what kind. There are none unless this is decided.
- Propose these only for a need the description has, each `LEVEL: shape`: anything that takes Godot's
  importer or its editor (a model, a sound file, a scene drawn by hand), an add-on from Godot's asset
  library, and a game built to hand to someone, which takes export templates a person installs.
- Under "Left out unless a piece cannot do without", add: GDScript, a scene or resource file besides
  `main.tscn`, finding a node by its path or its name across pieces, and a value that several pieces change
  through a static member or an autoload.
- "The platform is found by" is a `ProjectReference` with a relative path to the library's project.
