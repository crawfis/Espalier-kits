KIT: godot
FOR: a game made with Godot 4 in C#, everything it shows made in code, on a .NET library you name
NEEDS: Godot's .NET build, as the command godot | godot --version | says mono | Download the .NET build of Godot 4.8 and make `godot` start its console program: the kit's `kit.md` says how, under What it needs.
NEEDS: the .NET SDK | dotnet --version | Install the .NET SDK, version 10 or later, so that `dotnet --version` answers in a new console.
BETTER WITH: Python with Pillow, for a recording | python -c "import PIL; print('Pillow', PIL.__version__)" | says Pillow | Without it a recording is made in the game's own code, and there is none in one file.
BETTER WITH: Godot's documents, as the server Context7 in Claude Code | claude mcp get context7 | Add it with: claude mcp add --scope user --transport http context7 https://mcp.context7.com/mcp
CLAUDE TOOLS: mcp__context7__resolve-library-id, mcp__context7__query-docs

## What this kit is

A game made with it is a Godot 4 project in C#, with no GDScript. It is built on a .NET
library of yours, which is the platform. The kit names no library. You give its folder
when you set an application up, and each library gets a pack of its own.

- A piece that works something out is a plain .NET library, and is tried with no engine.
- A piece that shows something is a library with a Godot node in it, which makes what it
  shows in code. Beside it is a small Godot project that tries it.
- The game is one Godot project. It refers to every piece, and has one scene file with
  one node, which makes the rest.
- The models build with `dotnet build`, and run a project in Godot from the command
  line: with no window for what it does, and with a window placed off the screen for
  pictures and recordings. They never start Godot's editor.

**Everything made in code is the choice this kit makes.** Godot has no way for one project
to take in the scenes of another, so a piece with scenes of its own could not be tried
alone and then used in the game without copying its files. A piece that is a library
can. The cost is that nothing is arranged by hand in Godot's editor. A way of working
with scenes would be another kit.

## What it needs

- The library, in a folder on this computer: `espalier init --kit godot --platform <its
  folder>`, or **Another platform's folder** on the page.
- Godot's .NET build. Its name on the download page has `mono` in it, and so does what
  `godot --version` answers, which is how the line above tells it from the build with no
  C#. The download is a folder, and its console program has a long name. On Windows,
  put a file `godot.cmd` in a folder that is on `PATH`, with this one line:
  `@"C:\<where you unpacked it>\Godot_v4.8-stable_mono_win64_console.exe" %*`
- The .NET SDK, version 10 or later: the packages of Godot 4.8 take `net10.0` only.
- Context7 has Godot's documents as `/godotengine/godot-docs`. It is a service of
  Upstash, and what a role asks it goes there. The `CLAUDE TOOLS` line allows its two
  tools in a Claude Code call, under the name `context7`: add it under that name, or
  change the line. With `CLAUDE SAFE MODE: yes` in `machine.md` no server is loaded.
- Godot's export templates are not needed. A game is started with `godot --path`.
- Where the game is kept in git: `repository/.gitattributes`, which Espalier copies into
  the game's folder, keeps Godot's own files to one kind of line ending and marks pictures
  and sounds as not text. It sends nothing to git's large-file storage.

## Where it stands

Written on 2027-01-01. No application has been built with Godot on Espalier, so unlike
the other kits this one comes from no run: it is what was tried by hand that day, with
Godot 4.8 and the .NET SDK 11.0.101 on Windows, and nothing more. A small piece of each
kind was built, run with and without a window, clicked, photographed and recorded.
`pack.md` says at its end what was tried and what was not, and the list of what was not
is long: more than one piece, three dimensions, sound, and an export among it.

No model has read its texts. Expect it to be wrong in places, and the first application
on it to be the real trial. The server with documents has not been tried in a call.
