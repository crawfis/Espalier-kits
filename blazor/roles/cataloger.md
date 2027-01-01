## On Blazor

- The platform is a .NET library. The projects an application can refer to are its library parts. Its
  samples, console programs and tests are examples. Leave out `bin`, `obj` and `artifacts`.
- `pack.md` already says how an application is built on a library. Write none of that again, and add no
  heading of that kind. What you draft goes under its last heading, and is about this library only:
  - its own guides, and the file to read first;
  - the project an application refers to, by its path from the library's folder, and what it targets;
  - the command that builds the library without writing into its folder, which is the `BUILD` line. Try it
    with `--artifacts-path` in a folder of your own, and look at `git status` in the library afterwards. Where
    one configuration changes a file the library tracks, say which, and use the other;
  - the members that cannot be called from a page. Search the library for what waits on a task (`.Wait(`,
    `.Result`, `.GetResult()`, `WaitAll`, `WaitAny`), starts a thread, locks, reads or writes a file, or uses
    the console, and name each member with its file. Where there are none, say that you searched.
- A sample shows how the library is called. It does not show how a piece is laid out: a sample is a program,
  and a piece is not. Do not draft from a sample's project file.
- Write no path that begins at a disk. An application refers to the library by a relative path.
- What you find that `pack.md` says wrongly is a request of KIND documents.
