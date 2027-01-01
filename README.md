# Kits for Espalier

[Espalier](https://github.com/crawfis/Espalier-ai-dev) builds an application from what you
say you want, on a platform you already have. Espalier itself knows of no platform. A
**kit** is what someone wrote down, before any application, for one way of building on
one: an engine or a framework, how a screen is drawn, and the libraries that go with it.

Each folder here is a kit.

| Kit | Builds | Where it stands |
|---|---|---|
| [`unity`](unity/kit.md) | Unity 6 games whose parts talk only through events of EventsPublisher, with UI Toolkit screens | Tried by hand in Unity 6000.6. No game has been built with it on models yet |
| [`blazor`](blazor/kit.md) | A page in a browser, made with Blazor WebAssembly in C#, on a .NET library you name | Written from two applications that Espalier built before there were kits. None has been built with the kit itself yet |
| [`godot`](godot/kit.md) | A game made with Godot 4 in C#, everything it shows made in code, on a .NET library you name | Tried by hand with Godot 4.8. No application has been built with Godot on Espalier yet |

## Use one

1. Clone this repository beside Espalier's own folder:
   `git clone https://github.com/crawfis/Espalier-kits`
2. Open Espalier's page. Under **What it is built on**, each kit here is offered. From a
   console, in the new application's folder: `<espalier>\espalier init --kit unity`
3. Where the kit builds on repositories you do not have yet, nothing is set up, and you
   are told what to clone. Where it builds on a library you name, as `blazor` does, give
   the library's folder: under **Another platform's folder** on the page, or with
   `--platform <its folder>`.
4. **This computer** on the page, or `<espalier>\espalier kits`, says which of the
   programs a kit uses are missing. Espalier installs nothing.

The first application on a kit starts a *pack* from the kit's `pack.md`, beside the packs
you have. A kit for a library you name starts one for each library. The pack is yours: the platform is read into it, and you correct it for your
computer. The role texts are not copied. Espalier reads them from here in every call, so
pulling this repository changes what the roles are told in every application on a kit.

Read a kit before you use it. The command that looks for each program is written in its
`kit.md`, and Espalier runs it as it stands.

## What is in a kit

| File | Holds |
|---|---|
| `kit.md` | Its name (`KIT`), what it is for in a line (`FOR`), the programs it uses (`NEEDS`, `BETTER WITH`), and tools a Claude Code call may use besides the usual ones (`CLAUDE TOOLS`). Then notes for a person |
| `pack.md` | How an application on the platform is divided, laid out, built, tried and looked at. A new pack is started from it |
| `roles/common.md` | What every role is told, after the rules all roles follow |
| `roles/<role>.md` | What one role is told, after its own text |
| `repository/` | Files for git that an application on the platform needs, such as `.gitattributes` and `.gitignore`. Espalier copies each into the application's folder where there is none, and never writes over one |

A line for a program:

```
NEEDS: <what it is> | <a command that shows it is there> | says <text it has to print> | <what to do without it>
```

The last two parts may be left out. `method\layout.md` in Espalier has the form in full.

## Write one

A kit is a whole way of working, with its choices made: which engine, how a screen is
drawn, which libraries. Another way of building on the same engine is another kit, in a
folder of its own. What a kit leaves open is asked in each application.

- Start from a pack whose `pack.md` you have corrected after a real application was built
  on it. Copy that file, blank its `PACK`, `PLATFORM` and `MAINTAINER` lines, and add a
  `kit.md` with a `KIT` and a `FOR` line.
- A kit for repositories it names lists them in `pack.md` on a `REPOSITORIES` line. A kit
  for any library of a kind names none. Its `pack.md` then says only how an application
  is built, and ends with a heading and this line, which holds the place for what the
  first run reads of the library:
  `Anything else a role should know before it touches this platform goes here.`
  Such a kit takes an Espalier that has choice 226 (see its `archive\choices.md`).
- Add a file under `roles/` only for what a role got wrong without it.
- `roles/common.md` goes on from the rules every role follows in Espalier's
  `method\roles\common.md`. Where it numbers its rules, it starts after the last of those
  (13 on 2027-01-01), and is numbered again when Espalier adds one.
- Say in `kit.md` what was tried, and how: by hand, or by a game built on models.
