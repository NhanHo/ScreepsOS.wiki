Source code: `src/components/processes/room/colony.ts`

In our code base, a room is called a "colony", and every room will have a `ColonyProcess` that handles all the tasks of keeping the room running.

When `ColonyProcess` is running, it will start 5 more processes that deal with different tasks within a room:
- `SpawnProcess`: receives creep request from other processes and spawn them.
- `UpgraderProcess`: manage the upgrader creep(s) of a room
- `MaintainerProcess`: building and repairing structures in a room
- `LibrarianProcess`: filling extensions with energy.
- `DefenderProcess`: protect the room from outside threat.

With the exception of `SpawnProcess`, the other processes assumes the existence of a `Storage` with at least 10000 energy in a room. 

Besides the above processes, all mining processes will also be a child of the `ColonyProcess` -- this means that if a `ColonyProcess` is killed, all the mining processes will be killed.

`__("start-colony-process roomName")` to start a ColonyProcess