## On Blazor

A `USES: platform` line names a member of the library the pack names, and is checked there. What a spec says
of Blazor, .NET or the browser, in its PLAN or elsewhere, is not bound: its builder finds out by building.
Where a line names a member that the pack lists as one that cannot be called from a page, it cannot be
bound: reshape the spec so that the piece does that work itself, or does without it. Where a line names a
type of a sample, it cannot be bound to something an application can refer to.
