## On Godot

- Your working folder holds the piece's project and code, and `example/`, a project of its own that tries it.
  Lay both out as `pack.md` says: the kind of project by the kind of piece, the line that leaves `example`
  and `.godot` out, and relative references. For a piece with a node, `example/` is a Godot project with
  the two files the pack gives and a `Main.cs`.
- A piece is never a program. Only an example, and the game, can be started.
- A class that is a node is `partial`, and is not named like its namespace.
- Build means: `dotnet build` of the example, with `--artifacts-path`, ended with no error. Run means: the
  console example ran and you say what it printed, or the example project ran in Godot with `-- drive`,
  printed what it saw, and ended with 0. Anything less begins the RAN line with `NOT RUN`.
- Where the piece shows something, also run its example with a window placed off the screen, save a picture
  as the pack says, and look at it before you say that it runs. Send real clicks in that run. Leave the
  driving in `Main.cs`: the pictures a person is shown are taken with it later.
- Where something moves, make a recording as the pack says.
- In `surface.md`, list the node classes with their properties and signals, the plain classes with their
  members and events, the actions the piece acts on, and the pictures it carries.
- For the whole application, the project is the game's own Godot project, and it refers to every piece.
  `TO BUILD` is its `dotnet build` line, `TO START` is `godot --path <its folder>`, `TO TEST` is the same
  with `--headless` and `-- drive` unless the outfit has test projects, and `OPENS` is NONE.
- Before you finish, see that no Godot you started is still open.
