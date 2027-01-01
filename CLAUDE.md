# Dirt Town modding notes for Claude

Lessons from building machine mods for the Steam game **Dirt Town**: excavators, a wheel loader, a dozer, a cold
planer, a slipform paver, a tracked crusher, buckets and a custom map. Most of it is about what the game refuses or does
differently from what the docs suggest. It was all learned the hard way, in game.

These notes were written in December 2026 and January 2027, first against game build `8bc760ee0dcf`, later `d92831bb5c11` (0.2.0), and the
community mod loader 4.1.x.
The game changes often. Treat every rule here as "true when written" and check it against the current kit and logs.

## How to work

- **The official modding kit's `README.md` is the format guide.** It covers every row and key. Read the section
  you need before guessing, and grep it for the exact key. The kit also has worked examples (crawler dozer,
  crawler excavator, wheel loader + bucket, articulated hauler, tipping trailer, wheeled crusher, rock claw) and
  tools (`mod_build.py`, `mod_walk.py`, `mod_coarse.py`). A new kit can document a game build newer than the one
  installed, so check the exe date and the log before using a new key.
- **The game log is the truth.** After every in-game test, read it before changing anything:
  - game: `%APPDATA%\Dirt Town\<profile id>\log\run.*.log`. Look for `mod: loaded '<id>' <version>` and
    `mod: refused <path>: <reason>`. A refused mod silently falls back to any Workshop copy with the same id.
  - mod loader: `<game folder>\mods\modloader.log` (script errors, `loader.log` lines).
- **For anything physical, take a debug dump before guessing.** The game's own "Debug dump" control writes
  `%APPDATA%\Dirt Town\<profile id>\dumps\mark_*.zip`. Its `history.txt` holds the last 20 seconds of every machine,
  tick by tick: body positions and speeds, and for each wheel its travel (`len`), load (`N`), contact normal (`n`)
  and what it stands on (`on the ground`, `on machine <id> body <n>`). `state.txt` is the moment itself. One dump
  settled a problem that four rounds of guessing from screenshots did not. A dump also holds the player's Steam
  account number and hardware names, so don't post it publicly.
- **Mods live in** `%APPDATA%\Dirt Town\<profile id>\mods\<id>\` (`mod.toml` plus files). Mods downloaded from a
  multiplayer host go in `remote-mods\`. Press Reload on the in-game Mods page after copying.
- **Raise `version` in `mod.toml` on every change.** Workshop updates are refused unless the version goes up, and
  the log's `loaded ... <version>` line is the quickest proof that the game is running your new build.
- **Copy, then verify.** After installing, hash-compare the installed files with the build output. Workshop
  installs and friends' auto-installers can overwrite local copies.
- **Build from a script.** Generating the item TOML, rig, scripts and model from one Python build script, with
  a version constant, makes changes repeatable and reviewable. Hand edits to installed files get lost.

## Things the checker does not catch (the game refuses the whole mod)

The kit's and the loader's `dt_check.py` are useful but miss these. Check them yourself:

- **A body's boxes must all agree on `ground`.** "A body meets the static ground or not as a whole"; only a
  cutting body's box may differ. Mixing `ground = false` grain-catcher boxes into a hull gets the mod refused.
  Posed parts' boxes count as their carrier body's, so they must agree with it too.
- **Hinge stops** (on the older build): `min_deg <= 0 <= max_deg` was required. Newer builds allow stops away from 0
  with `start_deg`.
- **A `[[screen]]` anchor part must hang directly from a body's part**, not from a part under it.
- **A mesh primitive with 0 indices** (for example after welding vertices) refuses the model. After any mesh edit,
  check that no primitive is empty.
- **`.mesh` files are capped at 16 MB.**
- **The root body may not state `origin`** (newer builds).
- **Number ranges.** `dt_check.py` passes a value outside a key's documented range (for example a crawler's
  `top_speed = 0.1`); the game then refuses the mod.
- **`[[recovery]] name` must be an identifier** (a-z, 0-9, _), not free text.
- **`[model] inside` parts:** a cab script may turn only parts listed in `inside`, and the render script only the
  others. Turning one from the wrong side is an error. Wrapping cab code in `pcall` hides this, so screens just
  stay dead.

- **The game names only one fault per load, and one bad file drops the whole mod.** Fix it, load again, and expect the next.
- **Item ids hold 32 letters at most**, and a mod 32 items and 256 MB. Count any ending a build script adds.
- **A mesh takes 1024 parts and 2048 primitives at most.**
- **A body that cuts, or bears with `bears = { edge = ... }`, is a soil tool:** every box half extent at least 0.02 m, and no
  `friction`, `damping`, `sleeps` or `solver`. Plain `bears = true` with every shape `ground = false` is free of this.
- **`[coupler]` and `[bracket]` cannot be on one item**, and `[[screen]] page = "dig"` needs a grade hold with `servo.keeps`,
  which needs `[coupler]`. A bracket machine has to draw a dig page of its own with model parts and the cab script.
- **`dt_check.py` can also be too strict.** The 4.1.7 one refuses `revs` on an engine beside a `[[motor]]`, which the game takes.
- **Every `[model.paint]` row must name a paint area the model still has.** After cutting parts out of a mesh, drop the rows
  left over, or the whole mod is refused.
- **`[[driver]] on` must be its seat's own `part`.**

## Scripts (Luau)

- **Each call has a budget:** `step` 10000, `render` and `cab` 2000, and 100000 for the top level with `start()`. Growing
  tables count too. A script that runs past it is stopped **and stays off** for that machine: order a new one to test the fix.
  Spread work over frames (a quarter of a list each frame) instead of doing it all in one.
- Luau allows 200 locals in one function, the file's top level included. Wrap added blocks in `do ... end` or a function.
  A script file is 65536 bytes at most.
- **Where a call may stand:** `Part:slide / spin / turn / show` only in `render` or `cab`, never at the top level;
  `Value:set` only in `step` or `start`; `machine.lever / pressed / toast`, `Ram:ask` and the grade hold only in `step`.
  A `press` control is read with `machine.pressed`; `machine.lever` on one is an error and stops the script.
- A toast is 64 bytes at most, and a second one within a second is dropped.
- Render state outlives a respawn, so clear lists such as "cells already done" when the machine stops and starts again.

- `step` runs only on the game simulating the machine. `render` runs on every game. `cab` runs only on the game
  whose camera is in the cab.
- Step-only calls include `machine.lever`, `machine.toast`, `Value:set`, `Belt:run`, `Intake:run` and ram asks. In
  a cab script read levers through `machine.hands():lever(name)`.
- **To show something on every player's game**, set a `[[value]]` (or a hidden dial joint) in `step`, then read it
  in `render`.
- `Part:turn(a)` turns about the direction to the `<part>_axis` part (right-hand rule). `Part:slide(v)` moves the
  part in its parent's frame "over any turn". Both persist until called again.
- `Body:position()` returns the body's item-frame origin as placed by the physics, **not** the TOML `origin`
  value. Don't use it to work out in-model geometry; use the body's axes (`forward`, `up`, `right`) instead.
- Plain `print` may not reach the loader log. Use `pcall(loader.log, ...)` for diagnostics, and keep them
  rate-limited.
- No `os.clock` and no `gcinfo`. The game runs 60 steps a second. Scripts have about 4 MB: unbounded tables (for
  example "cells already done" sets) run out after a few hundred metres of work, so cap them or use a ring
  buffer.
- **A held keyboard key gives a mod axis a steady 0.5**, not 1.0. Stock machines ramp a held key to full; mod
  machines don't. If keyboard players matter, ramp a steady ±0.5 up to ±1 over about 0.3 s in the step script
  and pass stick values through.
- If a player's inputs cap at a fraction (for example exactly ±0.33 on every mod machine), check for a gamepad
  that Windows also exposes as a second "joystick" device with a stick role. Setting that joystick's role to
  `off` in the game's machine settings fixed it.

- **`Part:show` makes the whole cab twitch.** Each call that changes *how many* parts are drawn jogs the cab for a frame. Seven-segment
  figures that came and went with every change of depth or revs looked like a shaking cab. Hide a part by sliding it about 10 mm
  behind an opaque face instead, and keep `show` for what changes rarely. (Tested in game on build `d92831bb5c11`: a cab script that
  only showed and hid ten parts shook; the same display hidden by `slide` did not. One part `spin`-ing, `slide`-ing or `turn`-ing was fine.)
- **A cab that seems to shake can have other causes too.** A `[[seat]] spring` with `travel` moves the eye against the cab each time a heavy
  arm stops; `travel = 0` stops it.
- **Hunting a visual fault:** order several copies of the machine, each with one thing taken out or one thing alone, and always one
  unchanged copy to compare with. Have each script log a line after a few seconds. A script the game stopped for its budget looks
  just like a cured one, and misled us once.

## Rams, controls and hydraulics

- Ram speed does **not** follow engine revs. It is rate × ask × the seat's Hydraulic speed setting. A ram's `revs`
  only changes the revs readout and the sound.
- Don't hard-code a ram `inertia` far below what the arm really carries: the arm lags its rate badly. Leave it out
  and the game works it out.
- Boom float: `Ram:float()` with the lever centred lets a loaded boom sink. A fix that worked well: when the lever
  centres, hold the boom; after 0.25 s note the boom joint's load (`machine.joint_load`); switch to float only
  once the load drops below about 40% of that note (the ground has taken the arm); hold again and take a new
  note if the boom starts to fall.
- A `[[panel]]` control is read whether or not anyone sits in a seat; a seat's control reads 0 while nobody works
  that seat. Put plant controls (crusher, conveyor) on panels. "Use" reaches only a panel's first toggle, so give
  each toggle its own panel at least 0.5 m apart.

- **A pinned tool is not in the ram's worked-out inertia.** Give the lift and curl rams `inertia` for the arm itself plus
  `hung_reach` for what the bracket or coupler carries. Our 90 t excavator's old coupler ram stated 182 kg m2 while a 4 t claw
  on it came to about 14000: in a side-view model the claw swung tens of centimetres after the lever was let go. With 3500
  plus `hung_reach = 1.3` it stopped within a couple of millimetres. Making the claw heavier made it worse.
- **A light body in a loaded chain bounces.** A swivel between the coupler and the tool shook at an inertia of 150 kg m2 and
  was still at 4000, about that of its load.
- **`[[seat]] float` on a bracket machine belongs to the pinned attachment**, so your own boom float gets no card line. Leave
  it out and give the control `shows = "<control>.value"`.
- **"Cab follows the bucket" on a `[bracket]` machine** does nothing until its seat has `cab_follow`, a point in the pinned tool's frame near the middle
  of its load. A `[coupler]` machine finds its bucket by itself and refuses the key.

## Attachments (`[hooks]`)

- An item with `[hooks]` fits every bracket, comes up at the station and in the seat's Switch attachment list, and may have joints, rams,
  controls and a step script of its own. It may not have a seat, an engine, `[tune]`, lamps or voices.
- **For an attachment's sound,** put a `[[loop_voice]]` on the carrier, give the carrier a control on the same key and pass it on
  through a `[[value]]`. Use a `hold`, not a `toggle`: two toggles on one key get out of step.
- With the loader's Extended Luau, a carrier can tell which tool it wears: `world.nearest(where the tool would stand, "<id>")`
  and check the distance. Look about once a second, and have a fallback for players without the loader.
- Buckets hung facing forward need checking against the stick through the whole turn, not just at both ends.
- **A cutting body does not cut the hard materials** (rock, concrete, asphalt, quartz, ice), so a breaker's chisel just slides on them. Ours has the
  host's render script dig a patch and put it back as rubble. Loose boulders are bodies, not ground: a hidden `[[jaw]]` on the
  carrier, with its mouth at the chisel's point, splits those.

## Bodies, joints and shapes

- **Posed joints** (`posed = true`) have no physics joint: the child is shapes of its carrier, placed where its
  ram puts it. They're good for parts that must not shake the machine (conveyors, legs, gauges).
- **Multiplayer jitter:** other players see a physics copy of your machine. Arm bodies jumped and swung on other
  games until they got `drawn = "joint"`, `[[plane]]` rows and `sleeps` / `solver` settings like the kit's
  crawler excavator example. Compare against the matching stock example when something looks wrong only for
  other players.
- **Loose material (grains)** rests only on boxes with `grains = true`. Without one under a pour point, grains
  fall through the machine to the ground.
- **A container's load is drawn clipped by its first 28 `grains` boxes.** A bucket with more shows material
  through its walls, and the log says "grain clip". Merge thin wall strips into fewer boxes.
- **The drawn load is hidden behind the bucket's `grains` plates, not behind the drawn steel.** If a curved bucket's
  floor plates sit even 5–10 cm under the curved floor that's drawn, the load shows through the bucket's bottom.
  Lay the floor plates along the drawn floor's inside face (sample the mesh across the middle of the bucket).
- `[bucket] heap` sets how far the load mounds over the rim. 0.25 m looks level-full; 0.6 m gives a heaped load.
- Bucket hooks and chain points exist only where there is a `[[recovery]]` row; a lug in the model does nothing.
- **Levelling with an articulation's roll axis:** a `[[steer]]` can drive a roll axis, with its `ask` pointing at a
  `[[value]]` the step script sets. Notes from a cold planer:
  - Find the ask's sign from the log (the ask against `machine.joint("<joint>.<axis>")` once settled) and fix it
    in the code. A runtime "it's running backward, flip it" check misfired on the joint's lag and flipped back and
    forth.
  - Drive one axle's roll and let the other axle oscillate freely (`[[axle]] oscillate`). Two driven axles twisted
    the machine between them and it bounced.
  - Integrate the lean error gently and keep the target within a few degrees of where the joint actually is, or it
    winds up at its stop and overshoots.
  - A tool wedged in the ground (a milling drum in its cut) resists rolling the machine at all.
- A `select` control's `start` is a position index from 0 (`start = 3` starts in the fourth position).

## Decks, grates and ramps that machines drive on

- **Which boxes hold what:** a plain box (no `grains`, no `passes`) holds machines, tyres and rocks, and loose
  material falls straight through it. Add `grains = true` to hold loose material too. So a drive-over dump grate is
  a plain box with `grains = true` plates everywhere except the opening. Boulders stay on top of it.
- **Tyres fell through a box with `passes = ["rocks", "grains"]`**, though that is how the stock crusher's mouth plate
  is made. We never isolated that one from the edge problem below.
- **A loaded tyre can ignore a deck and fall where the ground under it ends.** Seen in debug dumps of a loaded hauler backing
  onto a deck over a pit:
  - The tyre squashes 0.1 to 0.2 m on hard ground, so it meets the deck's edge from the side, even with the deck flush or
    slightly below the ground. The game may then put it back on the ground (`on the ground handed outside the cone`).
    One tyre of a pair can be handed over while the other carries on normally.
  - Pressed that deep into a thin sheet (4 cm), it stayed on the ground until it reached a box about 0.2 m thick. Then it
    showed `on machine ... climbing out` and rose onto the deck slowly, over a metre or more.
  - Where the ground ended before that, it rolled down the corner and sank. Over solid ground none of this does any harm,
    so a test plate lying on a yard won't show it. Test over the hole.
  - Making the deck flush did not fix it. **Holding all four rear tyres over the pit did work** with a deck about 0.2 m thick
    or more, starting well before the hole, whose edges slope down into the ground so there is none to meet. Every
    shape of that body is `ground = false`, so it passes through the ground but still holds machines, and a second body
    with legs carries it on a `slider` joint with 1 mm of travel.
  - The same thing then happened driving off: a tyre squashed into the deck caught the ground's own corner hidden just
    under it, was handed to the ground and fell. So the ground needs no corner within about half a metre under the deck
    either. We now slope it down gently from the deck's border (0.6 m over 2.75 m).
    Tested in game: a loaded hauler backed on, dumped through the grate and pulled forward with no tyre dropping, and
    no gap showed round the deck. Driving off still loaded has not been tried on this version.
  - Keep legs well clear of the sides of their pockets (0.2 m or more). Legs 0.1 m from a sloping side were pushed up 4 cm.
- On a machine's box a loaded tyre gives about 0.15 m, and more while its bogie mate hangs.

## Models and the rig file

- **Without `[[road_wheel]]` rig rows the game draws its own default tyres** at each wheel. To hide physics
  wheels inside drawn crawlers, give each wheel a road-wheel row pointing at a tiny part (a few-mm pin) at its
  hub.
- Rig `[[cylinder]]`: the barrel stands at its base aimed at the end, unstretched. The **shaft is stretched along
  its own +z** by (pin distance - barrel length), so model the rod bare, 0..1 along +z, with no eye (an eye
  would squash). Barrels and shafts are laid along their part's +z; a link modelled off +z hangs wrong.
- Back faces are culled. Deleting a logo from a hollow shell leaves a see-through hole; add an outward-facing
  panel in its place.
- Use named paint areas (`paint:<area>` in the model plus `[model.paint]`) for true colours. The `rubber` slot
  darkens any colour put on it.
- `[model] leave_out` matches name beginnings; `leave_out_named` matches an exact part name.
- **Models have no text.** For gauge and switch labels, draw each letter as thin painted boxes (a small stroke font
  on a 2 × 4 grid works) a millimetre proud of the panel. Check the view from the driver's eye: things in front
  of the panel (a console lip) can hide the bottom rows.
- **Recolouring a model with colours baked into its vertices:** swap one exact RGB value rather than a hue range,
  so lights, glass and trim stay as they are. Afterwards remake the far copies with `mod_coarse.py` (the game
  refuses a far copy made from another mesh) and refresh the walk file's `mesh_hash`.
- After changing a mesh, rerun `mod_walk.py` for the walk surface. Pass `--skip` for parts that move (shoes,
  belt segments, fans, wheel pins), or they get walk hulls of their own.

- **A see-through roof or window** is two thin skins, one facing each way, in the glass slot, since back faces are culled.
- **Draw the whole cab from the driver's eye when you change a screen,** not only the new parts. We missed old screen parts and an
  empty case that way.

## Belts, intakes and transfers (`[[belt]]`, `[[intake]]`)

- A belt's loop is the rig's `[loop.<name>]`: points `[z, y, 0]` in the model's frame, the top run toward the
  head; plus `_segment`, `_support` (with one `"drive"` head pulley and a hindmost `"plain"` tail) and `_pulley`
  rows. It pours over its head as loose grains, at the hood's foot.
- An intake takes **resting** loose material inside its box and lays it on its `onto` belt's drop point, wherever
  that belt is. Grains falling through the box are mostly missed. For a belt-to-belt transfer, put a
  grains-only floor and walls inside the intake's box under the first belt's head (the community RM250 cold
  planer mod uses cheeks and a back plate like this).
- At most 2 belts and 4 intakes per machine. Belts and intakes run only at the share the step script sets.
- **An intake takes only while its `onto` belt moves with room on the segment it lays on.** A belt-to-belt
  transfer hopper backs up and overflows when the second belt's drop segment is at all full, and material heaped
  above the intake's box goes to sleep and is never taken (unless the intake has `take_depth`). If the first belt
  is only for show, lay the pickup straight onto the last belt and let the first one run empty under a cover.
- A belt's rated `speed` × `area` overstates what it carries in practice. If a script limits travel speed to what
  the belts carry, make the share a tunable value and tune it in game. Roughly a quarter to a third of the rating
  was safe for a cold planer.
- When the belts stop, keep them running a few seconds after the pickup stops so they empty into the truck,
  instead of stopping both at once.

## Maps (sites)

- A site is `sites\<id>\<id>.toml` in the profile folder, plus the images and tree list it names.
- **Changing a site's ground or its machines makes old saves refuse to load** ("was made against another ground or
  other machines"). Start a new game to test each change, and keep a copy of any save that matters.
- **The ground grid is 0.25 m**, with heights sloping between points, so no wall is truly vertical: it always takes one
  cell to fall. Corners of a box fitted into a hole can cut into that slope. Check boxes against the interpolated
  height, not the nearest cell.
- **Loose ground slides from cell to cell and ignores the machine standing there.** Material heaped around a sunken
  hopper creeps in underneath it. Keep solid ground close under the hopper and hard against its rim.
- `[[attachment]]` rows start mod machines on the map: `kind`, `x`, `z`, `yaw_deg`, `own = "owned"`. `[avatar]` sets where the
  player starts.
- **A hauler can start loaded:** `fill = "<material>"` in its row, with `fill_m3` to set the amount. Ores pour out
  normally. `fill = "rock"` makes one solid lump that never tips out.
- **For a bed of boulders,** place them one by one with a `rock_brush` row (`pile = true`, `margin = 0`, and
  `darts = [[x, z, y, qx, qy, qz, qw, hx, hy, hz, variant], ...]`) just above the bed floor. They settle in, tip out and
  go through a crusher.
- Join road and ramp pads carefully. Where a level pad overlapped the top of a ramp we got a step almost 1 m high.
  Check the finished height profile along every route.

- **Rivers and culverts** (our river of 4 m3 a second runs its whole course and the pipes load; laying them is not yet tested):
  - A river is ground you carve, plus a `spring` row with a `rate` in m3 a second at its head, plus `water_level` rows down
    its bed so it starts full. A `spring` takes a level or a `rate`, never both. Let the bed fall all the way to the map's edge.
  - The game has culvert pipes: `attachment` rows named `pipe` (10.67 m long, 1.6 m bore) and `pipe_small` (7.11 m,
    1.07 m). Players move them with a tow chain, and water flows once a pipe is unhooked and settled.
  - None of the task kinds the game names is for pipes. Score the rebuilt road with a `level` task instead.
  - If players fill the crossing without pipes the river backs up. Make the road the lowest way over, so it does not spill
    into a pit. Check it by finding the lowest route for the water on the height map.
- Boulders rest on a deck that loose dirt falls through, so do not give a grated load-out an ore that has to be blasted.

## Multiplayer

- Everyone needs the same version of each mod. **Auto-installers replace a newer local mod with the pack's older one**, and
  the game then runs the old build without a word. Look at the log's `loaded '<id>' <version>` line before hunting a bug.
- A guest's bad ping or a busy host can hold up work the host's game does (ground edits, slabs), so don't take that for a script fault.
- When a script works only on the simulating game, test it as host and as guest.

## Mod loader extras (terrain editing)

The community mod loader (github.com/veilednet/DirtTownModLoader) adds Extended Luau: `terrain.dig`,
`terrain.fill`, `terrain.height`, `terrain.material`, `loader.session()`, `loader.is_host()` and more. Notes:

- Extended Luau and modder mode are settings in `Dirt Town\mod_configs\mod_loader.ini`. A loader update can reset
  them, so check that file after updating.
- `terrain.dig` and `terrain.fill` work only on the host's game. In multiplayer, do ground edits where
  `loader.is_host()` is true.
- Prefer relative `dig` and `fill`. `terrain.flatten` dug holes in game.
- `terrain.height` lags a few ticks after an edit, so never size a correction from a height read just after a
  dig.
- Ground cells hold at most 4 material layers. A fill onto a full cell thickens the top layer, so new material can
  come up as the old one. `terrain.material` reports only the surface.
- **To put a new material on a full cell, dig and fill it in the same tick.** The edits stack, the height never changes and nothing slides
  in. Go deeper each time the surface still reads as the old material (we use 0.3, 0.7, 1.5, 3 and 5 m, fills of 1 m at most, and wait
  20 ticks before reading), and only then build up. Dug in one tick and filled in a later one, loose ground slid in from
  the sides and left holes 2 to 3 m deep beside the work. (Tested in game: 319 swaps on dumped ground, none failed.)
- Material ids differ per site (the site's materials list index), so probe rather than hard-code. Give each test
  dab its own spot: overlapping dabs bury each other.
- A dig radius of 0.13 m touches one 0.25 m cell exactly, with no soft edge.

## Respect other people's work

- Many Workshop and community models carry no license. Ask the author before converting or republishing theirs,
  and credit them in `mod.toml`.
- Keep trademarked logos (for example manufacturer badges) off published mods.
- Use other mods as technique references. Write your own code and geometry rather than copying files.
