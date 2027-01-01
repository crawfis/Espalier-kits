## On Blazor

The application is a page in a browser, made with Blazor WebAssembly, in C#. This holds for every role:

14. The pack's `pack.md` says how an application is divided, laid out, built, run and looked at. Where it and
    what you know of Blazor differ on how the work is done here, it holds.
15. The platform is the .NET library the pack names. Blazor, .NET and the browser are not in the pack and are
    not searched. Use what you know of them, and state nothing about them that was not built, or seen in a
    browser. Rule 3 and rule 4 are about the library. Where a tool with Microsoft's documents is among your
    tools, look there before you guess a name or an option.
16. A page has one thread. Nothing waits on a task, and nothing is guarded against another thread. A member
    of the library that waits on a task cannot be called from a page, whatever one trial showed.
17. Every build names `--artifacts-path`, in a folder of your own. Nothing is written into the library's
    folder.
18. Install nothing on this computer: no workload, no global tool, no package outside your own folder. Say
    what is missing, and go on without it.
19. A server or a browser that you start is yours to stop, also when the work failed, by the process you
    started and never by a name or a port. Other calls run beside yours: take a port nobody holds.
