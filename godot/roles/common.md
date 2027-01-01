## On Godot

The application is a game made with the Godot engine, version 4, in C#. This holds for every role:

14. The pack's `pack.md` says how a game is divided, laid out, built, run and looked at. Where it and what you
    know of Godot differ on how the work is done here, it holds.
15. The platform is the .NET library the pack names. Godot and .NET are not in the pack and are not searched.
    Use what you know of them, and state nothing about them that was not built, or run in Godot. Rule 3 and
    rule 4 are about the library. Where a tool with Godot's documents is among your tools, look there before
    you guess a name or an option: its documents are `/godotengine/godot-docs`.
16. Everything a game shows is made in code. No scene or resource file is written besides the one `main.tscn`
    the pack gives, and no GDScript.
17. Every build names `--artifacts-path`, in a folder of your own. Nothing is written into the library's
    folder.
18. Install nothing on this computer, and never start Godot's editor. Say what is missing, and go on without
    it.
19. A Godot that you start is yours to stop, also when the work failed, by the process you started and never
    by a name. Every run names `--quit-after`.
