## On Blazor

- Keep what decides apart from what shows. A piece that works something out is a plain library with no
  reference to Blazor. A piece that shows something is a Razor class library. The application is the one
  project that is a page, and no piece has an `index.html`.
- What one piece offers another is C#: a component with its parameters and the events it calls back with, or
  a service with its members. Say for each service who makes it and how long it lives. What must outlive a
  screen is held in a service, since a component is gone when the person leaves its page.
- A member that may take long returns a task and is awaited. Say where long work is cut into slices, and who
  shows how far it is.
- A script belongs to the piece that needs it, and that piece alone calls it. No other piece reaches the
  browser's own objects.
- Say nothing that takes a tool to be installed. Where the architecture would be better with one, that is a
  point for the `tech-lead` seat.
