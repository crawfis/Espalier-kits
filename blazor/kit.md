KIT: blazor
FOR: a page in a browser, made with Blazor WebAssembly in C#, on a .NET library you name
NEEDS: the .NET SDK | dotnet --version | Install the .NET SDK, version 10 or later, so that `dotnet --version` answers in a new console.
NEEDS: Node, which drives the browser | node --version | Install Node 22 or later. Without it a page can be read and cannot be clicked or photographed.
NEEDS: Edge or Chrome | node -e "const f=require('fs');for(const p of ['C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe','C:/Program Files/Microsoft/Edge/Application/msedge.exe','C:/Program Files/Google/Chrome/Application/chrome.exe','/Applications/Google Chrome.app/Contents/MacOS/Google Chrome','/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge','/usr/bin/google-chrome','/usr/bin/microsoft-edge','/usr/bin/chromium'])if(f.existsSync(p))console.log('browser at '+p)" | says browser at | Install Microsoft Edge or Google Chrome where it usually goes.
BETTER WITH: Python with Pillow, for a recording in one file | python -c "import PIL; print('Pillow', PIL.__version__)" | says Pillow | Without it a recording stays a folder of pictures.
BETTER WITH: Microsoft's documents for .NET, as a server in Claude Code | claude mcp get microsoft-learn | Add it with: claude mcp add --scope user --transport http microsoft-learn https://learn.microsoft.com/api/mcp
CLAUDE TOOLS: mcp__microsoft-learn__microsoft_docs_search, mcp__microsoft-learn__microsoft_docs_fetch, mcp__microsoft-learn__microsoft_code_sample_search

## What this kit is

An application made with it is one page in a browser: Blazor WebAssembly, standalone, in
C#, with JavaScript only where the browser offers something C# cannot reach. It is built
on a .NET library of yours, which is the platform. The kit names no library. You give its
folder when you set an application up, and each library gets a pack of its own.

- A piece that works something out is a plain .NET library, and is tried with no browser.
- A piece that shows something is a Razor class library, with a small page beside it that
  tries it.
- The application is the one project that is a page. It refers to every piece.
- The models build with `dotnet`, and look at a page in an Edge or Chrome with no window,
  driven from a Node script. Nothing is installed by them.

What is behind the page, such as a service, a place to keep things or a sign-in, is not
part of this kit. It is decided in each application.

## What it needs

- The library, in a folder on this computer: `espalier init --kit blazor --platform <its
  folder>`, or **Another platform's folder** on the page. Its pack is named after both,
  such as `blazor-tictactoe`. The first run reads the library and fills in its own rules,
  how it is built, and notes on it, at the end of `pack.md`.
- The .NET SDK, Node, and Edge or Chrome. The line that looks for a browser looks in the
  places one usually is, on Windows, macOS and Linux.
- Python with Pillow joins the pictures of a recording into one `.webp` file.
- The server with Microsoft's documents is [Microsoft Learn's](https://github.com/MicrosoftDocs/mcp).
  It needs no account. The `CLAUDE TOOLS` line allows its three tools in a Claude Code
  call, under the name `microsoft-learn`: add it under that name, or change the line.
  With `CLAUDE SAFE MODE: yes` in `machine.md` no server is loaded.

## Where it stands

Written on 2027-01-01 from what two applications showed, both built by Espalier on
models before there were kits: a game of several board games on a library of game rules,
and a designer of graphs on a library that makes them. Each had a pack that said little
of Blazor, and the roles found the rest by failing. This kit is what they found, with
the two things those packs said wrongly put right: a piece that others use is a library
and not a program, and projects refer to each other by relative paths.

The layout `pack.md` gives was then tried by hand, the same day: a small piece of each
kind was built, published and clicked in an Edge with no window. No application has been
built with this kit yet, and none of its texts has been read by a model, so expect it to
be wrong in places. The server with documents has not been tried in a call. `pack.md`
says at its end what was tried and what was not.
