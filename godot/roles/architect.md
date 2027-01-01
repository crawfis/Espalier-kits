## On Godot

- Keep what decides apart from what shows. A piece that works something out is a plain library with no
  reference to Godot, so the rules of the game can be tried with no engine. A piece that shows, sounds or
  moves something is a library with a node in it. The game is the one Godot project, and refers to both.
- What one piece offers another is C#: a node class with its properties and signals, or a plain class with
  its members and events. No piece reaches into the nodes another piece made, and none finds another by a
  path in the tree.
- Say which piece owns each node that stays for the whole game, and who adds it to the tree. Say who holds
  what must outlive a screen.
- Input the game acts on has a name, as an action. Say which piece names the actions and which act on them,
  so that a trial can send one.
- Say nothing that takes Godot's editor or a tool to be installed. Where the architecture would be better
  with one, that is a point for the `tech-lead` seat.
