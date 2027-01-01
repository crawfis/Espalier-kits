## On Blazor

- Your working folder holds the piece's project and code, and `example/`, a project of its own that tries it.
  Lay both out as `pack.md` says: the kind of project by the kind of piece, the line that leaves `example`
  and `artifacts` out, an `_Imports.razor` wherever there is a `.razor` file, and relative references.
- A piece is never a program. Only an example, and the application, can be started.
- Give no class the name of its namespace: whoever uses the piece then fails to compile (CS0118).
- Build means: `dotnet build` of the example, with `--artifacts-path`, ended with no error. Read the
  warnings: one about your own code is yours to mend. Run means: the console example ran and you say what it
  printed, or the example page was opened in a browser with no window and you say what you saw in a picture
  of it. Anything less begins the RAN line with `NOT RUN`.
- Where the piece shows something, drive its example page as the pack says: click what can be clicked, take
  a picture at a desktop's size and at a phone's, and read the browser's console. Leave the script that
  drives it in `example/`: the pictures a person is shown are taken with it later.
- A button that does nothing, with no error anywhere, is a missing `@using
  Microsoft.AspNetCore.Components.Web`.
- Write every number that goes into markup or a style with `CultureInfo.InvariantCulture`.
- In `surface.md`, list the components with their parameters and the events they call back with, and the
  services with their members, and for each service how it is registered.
- For the whole application, the project is the one page, and it refers to every piece. `TO BUILD` is the
  `dotnet publish` line, `TO START` serves what was published, `TO TEST` is NONE unless the outfit has test
  projects, and `OPENS` is the address it is served at. Open the published page once, and not only what
  `dotnet run` serves.
- Before you finish, stop the server and the browser you started, and delete the browser's folder.
