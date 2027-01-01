## On Blazor

- The language, the kind of project for each kind of piece, and how a version is shown to work are what the
  pack says, each a detail. Name the SDK this computer has, from `dotnet --version`, and the version of the
  `Microsoft.AspNetCore.Components.*` packages, one for every project.
- Raise as points for the `tech-lead` seat, each with your proposal:
  - what draws, where the page draws more than text and boxes: the browser's own canvas, SVG, or a drawing
    library in JavaScript. Where the choice is open, propose that two are built and compared;
  - what is behind the page, where the description asks for more than a page can do alone, and where the
    page is served from;
  - the sizes of screen it is made for, and whether a phone is one of them;
  - whether it has test projects, and of what kind. There are none unless this is decided.
- Propose these only for a need the description has, each `LEVEL: shape`: compiling ahead of time (it takes
  the `wasm-tools` workload, which a person installs), a copy that works offline (one that was tried went on
  showing the old page after an update), and a library of ready-made components.
- Under "Left out unless a piece cannot do without", add: threads in the page, a wait on a task, a lock,
  Blazor that runs on a server, and a script that the application's `index.html` must list.
- "The platform is found by" is a `ProjectReference` with a relative path to the library's project.
