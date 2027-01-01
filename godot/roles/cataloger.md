## On Godot

- The platform is a .NET library. The projects a game can refer to are its library parts. Its samples,
  console programs and tests are examples. Leave out `bin`, `obj`, `artifacts` and `.godot`.
- `pack.md` already says how a game is built on a library. Write none of that again, and add no heading of
  that kind. What you draft goes under its last heading, and is about this library only:
  - its own guides, and the file to read first;
  - the project a game refers to, by its path from the library's folder, and what it targets. A Godot
    project is `net10.0`: say whether it can refer to that project as it is;
  - the command that builds the library without writing into its folder, which is the `BUILD` line. Try it
    with `--artifacts-path` in a folder of your own, and look at `git status` in the library afterwards. A
    game builds it as `Debug`: where that configuration changes a file the library tracks, say which;
  - what of the library takes another engine or a window of its own, and so cannot be used here. Where
    there is none, say that you searched.
- A sample shows how the library is called. It does not show how a piece is laid out: a sample is a program,
  and a piece is not. Do not draft from a sample's project file.
- Write no path that begins at a disk. A game refers to the library by a relative path.
- What you find that `pack.md` says wrongly is a request of KIND documents.
