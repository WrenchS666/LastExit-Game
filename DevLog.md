# Development log: what went wrong and how it was solved

This is a prototype made by one person. This page keeps the problems: what was seen, what caused it, what was
changed, and how that was checked. What is still open is at the end.
Names in `code` are tools and settings of the project itself.

## Movement and network

**Windows in merged building meshes could not be vaulted**
Cause: the trace for the top of the obstacle started at the point the sweep had hit, which could lie inside the sill or the lintel.
Fix: it starts at the top of the traversal band and steps down 15 cm at a time until it is outside of geometry.
Checked: scripted two-player run at 120 ms simulated lag.

**A traversal and the movement around it reach the server separately**
Cause: two kinds of RPC, no fixed order between them.
Fix: the server starts its copy on the first client move made *with* the traversal running, trusts positions only along the path it has
checked itself, and ends it after the move on which the client left. Requests it cannot confirm are rejected (`le.Test.FakeTraversal`).
Checked: mantle and climb with 0 corrections at 120 ms.

**The game crashed on the first jump of the second match**
Seen: only in the first match over Steam with a friend, never in the editor.
Cause: a loaded asset was kept in a plain `static` pointer. The garbage collector took it on the way to the next map.
Fix: such references live in a `UPROPERTY`.

**The game lagged for the guest over Steam**
Cause: `SteamSocketsNetDriver` does not inherit the rates set for `IpNetDriver`; unset it allows 15 KB/s per player.
Fix: its own rates in `DefaultEngine.ini`. The host's log line "Client netspeed is ..." shows the result.

**Players with different builds found each other**
Fix: the game version is part of the session. It goes up with every build that changes the network.

## Zombies

**Dozens of zombies asked for paths and sight checks all the time**
Fix: only players count as something to see. A new path is asked for only when the goal has moved by more than 1.5 m. Distance decides
how often a zombie thinks and is sent.

**Every zombie felt the same**
Fix: five natures with their own speed, weight and behaviour, a behavior tree instead of a state machine on a timer, and motion matching
for the nearest runners. The push of a bullet depends on its way, on the nature and on the shots just before it.

## Maps

**Models stood in each other (29 Dec)**
Seen: cars in walls, crates in stalls, trees through houses, market roofs in facades.
Cause: the plan was checked with collision boxes. A player sees triangles.
Fix: `Tools/unclash.py` reads the finished level and compares the visible triangles. It moves loose things to the nearest free place or
takes them out: 410 entries for Chinatown, 208 for Grayhollow (`Tools/*/moves.json`). Where a stall roof had no room, a stall
without a roof stands there now.
Went wrong on the way: the tool read some meshes mirrored, because with symmetric bounds both directions fit. The first result was thrown
away, the axis is fixed now, and everything was calculated again. A name rule for firs also caught fire barrels and fire escapes.
Checked: a second pass over the rebuilt levels found 3 tiny things in Chinatown and none in Grayhollow. Doors, spawns, zones and
generators can still be reached (`check_ground.py`, `check_routes.py`).

**The editor crashed when a large material was built again**
Seen: `Assertion failed: !IsRooted()`.
Cause: the material was in use by the open level while the script replaced it.
Fix: new materials get a new name, and the work is split into small steps in separate editor runs.

**Invisible blocks on the roofs of Chinatown**
Cause: collision meshes of an older version of the houses.
Fix: they are exported together with the visible house.

## Interface

**It looked like a form, not like this game (29 Dec)**
Fix: one idea for everything, the signs of an evacuation. Green is the way out, amber is power, red is danger. Colour is never the only
sign: squads also have a shape.
Went wrong on the way:
- Two of the menu cameras stood under a market roof and showed only darkness. Five new places were chosen from pictures.
- Markers at the edge of the screen covered each other. Each one now reserves its place.
- The red of the "down" screen hid the street. It is weaker now.

Checked: a script opens every page and state in the game and takes a picture of it; the pictures were looked at one by one.

![Main menu](Images/menu.jpg)
![In play](Images/play.jpg)
![Gas warning](Images/gas.jpg)

## Still open

- The build with the new interface compiles and packages. It has not been play-tested yet: gamepad, lobby with two machines,
  the progress of a revive.
- `Tools/test_routes.py` passed 149 of 154 on 25 Dec. The test bot does not climb the ladders to three roof breakers and the hotel roof, and
  one path of the dead to the church generator failed. It has not been run again since.
- `Tools/test_zombies.py` did not pass in Grayhollow on 28 Dec. The causes were changed, the test was not repeated.
- The graphics driver reported "device hung" once during a test. The cause is unknown, later runs were fine.
- The approximate place of every player is sent to everybody, not only to the squad. That has to change before public tests.
