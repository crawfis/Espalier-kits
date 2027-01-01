PACK: <filled in when the pack is started>
PLATFORM: <the library's folder: filled in when the pack is started>
MAINTAINER: <filled in when the pack is started>
RULES: <the library's own file on how to work in it, or NONE>
BUILD: <the command that builds the library itself>
BUILD OUTPUT: artifacts, bin, obj, .godot

## What is built here
An application here is a game made with the Godot engine, version 4, in C#. It is built on a .NET
library, which is the platform and is read from its folder. Godot itself is not read: say what you
need of it from what you know, and check it by building and by running it in Godot.

Everything a game shows is made in code. Nothing here is drawn or arranged in Godot's editor, and a
role never starts the editor.

## Building on it
- **Language:** C#, with Godot's .NET build. No GDScript.
- **Targets:** `net10.0` in every project that refers to Godot: the packages of Godot 4.8 take
  nothing older (NU1202). A piece that refers to no Godot may target what the library targets.
- **A piece that other pieces use is a library, never a program.** Its project has no `OutputType`.
  The library's samples are usually console programs: take from them how the library is called, and
  never how a piece is laid out.
- **The project by the kind of piece:**

  | The piece | Its project |
  |---|---|
  | Decides or works something out, and shows nothing | `Sdk="Microsoft.NET.Sdk"`. No reference to Godot, so it can be tried with no engine |
  | Shows, sounds or moves something: it has a class that is a Godot node | `Sdk="Godot.NET.Sdk/<version>"`, a library. Its nodes make what they show in code |
  | The game itself, and the example of a piece that has a node | A Godot project: a folder with `project.godot`, `main.tscn`, and a project file with `Sdk="Godot.NET.Sdk/<version>"` and `<EnableDynamicLoading>true</EnableDynamicLoading>` |

- **`<version>` is the engine's,** as `godot --version` begins: `4.8.0` for `4.8.stable`. Every
  project of an application names the same one.
- **One piece's folder** (a version's while versions are compared, then `src`) holds its project file
  and its code, and `example/`: a project of its own that tries the piece. For a piece with a node
  the example is a small Godot project. For any other it is a console program.
- **Every library's project file has this line,** or it compiles its own example and what a build
  left: `<DefaultItemExcludes>$(DefaultItemExcludes);artifacts/**;example/**;bin/**;obj/**;.godot/**</DefaultItemExcludes>`
- **References are relative.** One piece refers to another with a `ProjectReference` to the project
  in that piece's `src` folder, and to the library the same way. Never a full path on this
  computer's disk. A Godot project refers to pieces the same way: it has no other way to take them in.
- **A class that is a Godot node is `partial`.** Without it the build stops (GD0001).
- **A node of a piece is made with `new` and added with `AddChild`.** It makes its own children in
  `_Ready`. This works for a class in a library the project refers to: `_Ready`, `_Process` and
  `_Draw` are called, and a `[Signal]` of it can be listened to from another project.
- **A Godot project has one scene file, `main.tscn`,** with one node and the script `Main.cs`,
  which makes the rest. Write no other `.tscn` or `.tres` file. These two files are all of it:

  ```
  config_version=5

  [application]
  config/name="<Name>"
  run/main_scene="res://main.tscn"
  config/features=PackedStringArray("4.8", "C#")

  [dotnet]
  project/assembly_name="<the project file's name, without .csproj>"
  ```

  ```
  [gd_scene load_steps=2 format=3]

  [ext_resource type="Script" path="res://Main.cs" id="1"]

  [node name="Main" type="Node"]
  script = ExtResource("1")
  ```

- **A picture a piece needs is inside its assembly:** `<EmbeddedResource Include="art/**" />`, read
  with `GetManifestResourceStream` and turned into a texture with `Image.LoadPngFromBuffer` and
  `ImageTexture.CreateFromImage`. Then a project that uses the piece has nothing to copy or import.
  Its name there is the assembly's name, the folders and the file, joined by periods.
- **What one piece offers another is C#:** a node class with its properties and signals, or a plain
  class with its members and events. Input the game acts on has a name (an action in Godot's
  `InputMap`), so that a trial can send it.

## Building and running
Run every command from the piece's folder, and always with `--artifacts-path`.

```
dotnet build <project> --artifacts-path artifacts
dotnet <the built .dll>                                         a console example: run what was built
godot --headless --path example --quit-after 3000 -- <words>    a Godot project, with no window
godot --path example --position 6000,6000 --resolution 1152x648 --audio-driver Dummy --quit-after 3000 -- <words>
```

- Set `DOTNET_CLI_TELEMETRY_OPTOUT=1` first.
- **Godot runs the `Debug` build.** Name no configuration: a Godot project has `Debug`,
  `ExportDebug` and `ExportRelease`, and no `Release`.
- **Where a build writes.** A project that refers to no Godot is built under `artifacts`, so nothing
  is written into the library's folder. A project with Godot's `Sdk` is built into a folder
  `.godot` beside its project file, whatever path is named, and Godot loads it from there. Leave
  both where they are, and copy or name nothing in them.
- `dotnet build` is all the building there is. Godot needs nothing imported while a project holds
  only code and the two files above.
- **The words after `--`** are the project's own, read with `OS.GetCmdlineUserArgs()`. What it
  prints with `GD.Print` arrives on the console, and `GetTree().Quit(<code>)` ends it with that
  exit code.
- **Every run names `--quit-after`,** a number of frames after which Godot ends by itself, so that a
  run that goes wrong does not stay open.
- **Stop what you started,** also when the work failed, by the process you started and never by a
  name. Other calls run beside yours.
- **Install nothing on this computer,** and do not start Godot's editor (`--editor`, `--import`,
  `--build-solutions`, `--export-release`). It was not tried here, and it keeps settings of its own
  for the person.
- Godot keeps a log and other files for each project under the person's own folder
  (`%APPDATA%\Godot\app_userdata\<its name>` on Windows). That is expected.

## Trying a game with no person
The example's `Main.cs` shows the piece when it is started with no words, so that a person can
play with it. Started with `-- drive`, it plays by itself: it sends input, waits some frames, says
in one printed line what it saw, and quits with 0 when that is right.

| | With no window (`--headless`) | With a window, placed off the screen |
|---|---|---|
| A key, or a named action, sent with `Input.ParseInputEvent` | arrives | arrives |
| A click on a button, sent the same way | **does not arrive** | arrives |
| A picture of what is shown | none | yes |
| A recording | none | yes |

- With no window, press a button by emitting its signal (`EmitSignal(BaseButton.SignalName.Pressed)`),
  or call the piece. Say in the evidence that no click was sent.
- Wait by frames, with `await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame)`, and not by
  time.
- **A picture:** `await ToSignal(RenderingServer.Singleton, RenderingServer.SignalName.FramePostDraw)`,
  then `GetViewport().GetTexture().GetImage().SavePng(<full path>)`.
- **A window of another size:** `--resolution 390x844` for a phone's.
- **A recording:** add `--write-movie <folder>/f.png --fixed-fps 30`. Godot writes `f00000000.png`,
  `f00000001.png` and so on, and a `.wav` file. It records at the size in `project.godot`, whatever
  `--resolution` says. Make the `.frames` folder from them: number them `0001.png` on, no wider than
  640 pixels, 60 at most, and leave the `.wav` out. Where Python with Pillow is here, do it with
  that, and also write `<name>.webp` beside the folder.
- An error Godot prints during a trial is evidence, with the promise that was being tried.

## What a C# game in Godot cannot do
- **It cannot be built for a browser.** Godot 4 has no web export for C#. Android and iOS are
  marked as experimental.
- **Building a game to hand to someone** (`--export-release`) takes Godot's export templates, about
  a gigabyte, which a person installs. Until then the whole application is started with
  `godot --path <its folder>`.

## Shown to work by
- A piece that shows nothing: its console example, which is run and prints what it found.
- A piece with a node: its example project, driven with no window for what it does, and with a
  window for a picture of what it shows.
- The whole application: the game's own project, driven the same way, and looked at in pictures and
  a recording. An example is no proof of it.
- There are no test projects in this way of working yet. Whether an application has them is a point
  for whoever holds the technical seat.

## Not tried
Tried by hand on 2027-01-01, on Windows, with Godot 4.8 (.NET build) and the .NET SDK 11.0.101:
a plain library with a console example, a library with a node that makes a button, a label, a
drawn bar and a picture from its own assembly, and its example project, built with `dotnet build`,
driven with and without a window, photographed at two sizes and recorded.

Not tried: a game of more than one piece, three dimensions, sound, fonts, physics, shaders, a
controller, anything that takes Godot's importer (a model, a sound file in the project), the
editor, an export, macOS and Linux. Whether a window placed at `6000,6000` shows on some
arrangement of screens was not checked by eye: its pictures were whole.

## This library
Anything else a role should know before it touches this platform goes here.
