PACK: <filled in when the pack is started>
PLATFORM: <the library's folder: filled in when the pack is started>
MAINTAINER: <filled in when the pack is started>
RULES: <the library's own file on how to work in it, or NONE>
BUILD: <the command that builds the library itself>
BUILD OUTPUT: artifacts, bin, obj

## What is built here
An application here is a page in a browser, made with Blazor WebAssembly, standalone: C# that runs in
the browser, with no server of its own behind it. It is built on a .NET library, which is the platform
and is read from its folder. Blazor and .NET themselves are not read: say what you need of them from
what you know, and check it by building and by opening the page in a browser.

What an application needs besides its page, such as a service, a place to keep things or a sign-in, is
not described here. The outfit says, for each application.

## Building on it
- **Language:** C#. JavaScript only where the browser offers something C# cannot reach, such as
  drawing on a canvas, sound, touch and files, and then as little of it as does the work.
- **Targets:** `net10.0` in every project of the application, whichever newer SDK builds it. A piece
  that is also used outside a browser may target `netstandard2.1`. The same version of every
  `Microsoft.AspNetCore.Components.*` package in every project: versions that drift apart warn.
- **A piece that other pieces use is a library, never a program.** Its project has no `OutputType`.
  A project with `OutputType` `Exe` cannot be referred to by a page (NETSDK1150). The library's samples
  are usually console programs: take from them how the library is called, and never how a piece is
  laid out.
- **The project by the kind of piece:**

  | The piece | Its project |
  |---|---|
  | Decides or works something out, and draws nothing | `Sdk="Microsoft.NET.Sdk"`. No reference to Blazor, so it can be tried with no browser |
  | Has `.razor` files, a script or a style sheet | `Sdk="Microsoft.NET.Sdk.Razor"`, with the package `Microsoft.AspNetCore.Components.Web`. Never `<FrameworkReference Include="Microsoft.AspNetCore.App" />`: a page that takes such a piece in does not build (NETSDK1082) |
  | The application itself, and the example page of a piece that draws | `Sdk="Microsoft.NET.Sdk.BlazorWebAssembly"`, with the packages `Microsoft.AspNetCore.Components.WebAssembly` and `Microsoft.AspNetCore.Components.WebAssembly.DevServer` (`PrivateAssets="all"`), so that `dotnet run` serves it |

- **One piece's folder** (a version's while versions are compared, then `src`) holds its project file
  and its code, and `example/`: a project of its own that tries the piece. For a piece that draws,
  the example is a small page. For any other it is a console program.
- **Every project file has this line,** or the project compiles its own example and what a build
  left, and whoever uses it fails with the same attribute twice (CS0579):
  `<DefaultItemExcludes>$(DefaultItemExcludes);artifacts/**;example/**;bin/**;obj/**</DefaultItemExcludes>`
- **Every project with `.razor` files has an `_Imports.razor`** with
  `@using Microsoft.AspNetCore.Components.Web`. Without it `@onclick` and `@bind` are written out as
  plain attributes: the build says nothing, and the button does nothing.
- **References are relative.** One piece refers to another with a `ProjectReference` to the project
  in that piece's `src` folder, and to the library the same way. Never a full path on this
  computer's disk: the application then builds on one computer only.
- **A script belongs to the piece that needs it,** in that piece's `wwwroot/`, written as a module
  and loaded from C# with `IJSRuntime`: `InvokeAsync<IJSObjectReference>("import",
  "./_content/<AssemblyName>/<file>.js")`. Then the application has nothing to remember. A script
  that the application must list in its `index.html` fails silently when it is forgotten.
- **A style** that belongs to one component is `<Component>.razor.css` beside it. The application's
  `index.html` links `<AssemblyName>.styles.css`, or none of them apply.
- **No piece is a page of its own with an `index.html`.** A screen is a component in a Razor
  library, and the application is the one project that has `wwwroot/index.html`. Where a library
  has routed pages, the application's `Router` names its assembly in `AdditionalAssemblies`.
- **The application's `index.html`** has `<base href="/" />`, a line that says it is loading, on a
  background that matches the page, and the element `#blazor-error-ui`. On `net10.0` it loads
  `_framework/blazor.webassembly#[.{fingerprint}].js`, and the project file then has
  `<OverrideHtmlAssetPlaceholders>true</OverrideHtmlAssetPlaceholders>`. The two go together:
  with one and not the other, a published page stays on its loading line forever, and `dotnet run`
  does not show it.

## Building and running
Run every command from the piece's folder, and always with `--artifacts-path`. Without it a build
writes `bin` and `obj` into every project it refers to, the library's folder among them.

```
dotnet build <project> -c Release --artifacts-path artifacts
dotnet <the built .dll>                                       a console example: run what was built
dotnet run --project <page project> -c Release --artifacts-path artifacts --no-build --urls http://127.0.0.1:<port>
dotnet publish <the application's project> -c Release --artifacts-path artifacts -o <folder>
```

- Set `DOTNET_CLI_TELEMETRY_OPTOUT=1` first.
- What a build leaves is in `artifacts`. Leave it where it is, and copy or name none of it.
- The published site is `<folder>/wwwroot`. Any server of plain files serves it, if it sends
  `.wasm` files as `application/wasm` and answers an address it has no file for with `index.html`,
  except under `_framework/` and `_content/` and for names with an extension, which are not found.
- **Choose a port nobody holds,** and look before you take one: other calls run beside yours. Check
  that the page you opened is your own.
- **Stop what you started,** also when the work failed: the server and the browser, each by the
  process you started. Never stop a program by its name or by the port it holds: it may be another
  call's.
- **Install nothing on this computer:** no workload, no global tool. Where something is missing,
  say so and go on without it.

## Looking at a page with no person
The way that worked in two applications needs Node (22 or later) and an installed Edge or Chrome,
and no package.

- Start the browser with `--headless=new --remote-debugging-port=0 --user-data-dir=<a new folder>
  --no-first-run about:blank`. Put that folder in your temporary folder, never among the code: one
  grew past a gigabyte.
- From a Node script, speak the browser's DevTools protocol over Node's own `WebSocket` and `fetch`:
  `Page.navigate`, `Runtime.evaluate`, `Input.dispatchMouseEvent`, `Input.dispatchTouchEvent`,
  `Emulation.setDeviceMetricsOverride` for a phone's screen, `Page.captureScreenshot`.
- **Wait for the page by asking for an element until it is there,** for up to 40 seconds. The
  application arrives late, and a fixed wait was too short.
- Listen to `Runtime.exceptionThrown` and to the console's errors. An error there is evidence.
- **Give the script a time limit of its own,** after which it stops the browser and says that it
  failed. A page that never loads otherwise leaves it waiting forever, with the browser open.
- A script that also serves the files must not wait on another program with `spawnSync` or
  `execSync`: while it waits it cannot answer, and the page never loads.
- A recording is a folder `<name>.frames` with `0001.png`, `0002.png` and so on, taken one after
  another. Where Python with Pillow is here, also write `<name>.webp` beside it from the same
  pictures.
- Two people are two browser contexts or two browsers. `localhost` and `127.0.0.1` are two origins
  and keep what they store apart.
- A page that is not in front is slowed down. For two pages at once add
  `--disable-background-timer-throttling --disable-renderer-backgrounding
  --disable-backgrounding-occluded-windows`.
- A file to open: `Page.setInterceptFileChooserDialog` and `DOM.setFileInputFiles`. A file that is
  saved: `Browser.setDownloadBehavior`. Another language: `--lang=de-DE --accept-lang=de-DE`.
- To read a page that needs no click: `--headless=new --virtual-time-budget=20000 --dump-dom <url>`.
- A component can also be drawn to text with no browser, by .NET's `HtmlRenderer` in a console
  example. That shows what it writes, and nothing of layout, clicks or scripts.

## What a page in a browser cannot do
- **It has one thread.** Nothing may wait on a task: `Task.WaitAll`, `.Wait()` and `.Result` throw
  ("Cannot wait on monitors on this runtime"), also inside the library. One trial that passes does
  not show a member is safe. Leave threads off (`WasmEnableThreads`): with them on, `Task.Delay`
  never came back.
- **No locks and no guarding against other threads.** Calls come one at a time.
- **Long work freezes the page.** Cut it into slices with `await Task.Delay(1)` between them, and
  show how far it is. Stopping it can only happen between two slices.
- **Many elements freeze it too.** Tens of thousands of SVG elements, drawn again at every change,
  took longer than the work itself. Draw a few long paths, and say with `ShouldRender` when
  nothing changed.
- **The browser's language is .NET's language.** A number written into markup or a style has a
  comma in German, and breaks it. Write every such number with `CultureInfo.InvariantCulture`.
- **No console and no files.** A file comes in through a file input and goes out as a download.
  Check its size before reading it: a very large one crashes the tab, and an empty one fails
  oddly.
- **What is kept in the browser can be gone or refused.** Handle both. A tab does not see what
  another tab wrote unless it reads again.
- **Sound starts only after a tap or a key.** Listen for the first one from the moment the script
  loads.
- **A component is gone when the person goes to another page.** What must outlive it is held in a
  service. A component that shows a service's state listens to its changes, calls
  `InvokeAsync(StateHasChanged)`, and stops listening in `Dispose`.
- **In a list, give each item `@key`.** Without it what was typed or chosen stays with the place,
  not with the item.
- **Release what JavaScript holds:** each `DotNetObjectReference` and each JavaScript object. One
  variable at the top of a script is shared by every component on the page.

## Shown to work by
- A piece that draws nothing: its console example, which is run and prints what it found.
- A piece that draws: its example page, opened in a browser with no window, with pictures.
- **The whole application: the assembled page, and once as it is published.** An example page is
  no proof of it. Style sheets, scripts and the layout on a phone went wrong only in the assembled
  page, and a published page can fail where `dotnet run` works. Publishing trims the code, and
  some early published pages failed while .NET started ("memory access out of bounds") for a
  reason that was never found.
- There are no test projects in this way of working yet. Whether an application has them is a
  point for whoever holds the technical seat.

## Not tried
The layout above was tried by hand on 2027-01-01, on Windows, with the .NET SDK 11.0.101, the
10.0.16 packages, Node 24 and Edge: a plain library with a console example, a Razor library with
a script and a style of its own, and its example page, served by `dotnet run` and as published
files, and clicked in a browser with no window, once with the browser in German.

Two applications were built this way, on Windows, with Edge and Chrome. Not tried in either: a real
phone, Safari or Firefox, sound as a person hears it, a page served under a path other than `/`,
and how long a first load takes. Compiling ahead of time (`RunAOTCompilation`) was used in one of
them and needs the `wasm-tools` workload, which a person installs. A copy that works offline was
tried once and went on showing the old page after an update, so none was built.

## This library
Anything else a role should know before it touches this platform goes here.
