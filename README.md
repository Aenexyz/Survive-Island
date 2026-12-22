# Island Survival

A kid-friendly, Minecraft-inspired 3D block sandbox survival game that runs in the browser. Everything is in one file, `index.html`, using [three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js).

The earlier non-block version of the game (huts, hut plans, crab cooking) is kept in [`classic/`](classic/index.html).

## Play

Open `index.html`, or turn on GitHub Pages (Settings → Pages → deploy from `main`) and open the link. On a phone, use Share → Add to Home Screen to get the island icon.

| | Phone | Computer |
| --- | --- | --- |
| Move | drag on the left side (push all the way to run) | W A S D, Shift to run |
| Look | drag on the right side | mouse (click the game to lock the mouse) |
| Mine / attack | press and hold on the right side | hold left mouse button |
| Place / use / eat | quick tap | right click (or F) |
| Jump / swim up | Jump button | Space |
| Hotbar | tap a slot | 1–9 or mouse wheel |
| Bag / Craft | buttons at the top right | E / C |
| Switch camera (first / third person) | Menu → Camera | V |
| Throw an item | press and hold a hotbar slot (keep holding to throw more) | Q |

## The world

- **Generated 200 × 200 block island** (64 blocks tall): mountains with snowy tops, forests, beaches, oceans and lakes, cave networks, and a flat forest clearing in the middle where you start.
- **Ores underground:** coal, iron, gold and gems. Deeper ores need better pickaxes.
- **Light:** sunlight and torch light spread block by block, so caves are dark and torches light them up.

## Survival

- **Health and hunger:** 10 hearts and 10 drumsticks. Hunger drops as you move; when it is nearly full your hearts heal. Running out of food hurts, but hunger alone won't knock you out.
- **Damage:** mobs, long falls and running out of air under water. When your hearts run out you faint and wake up at your bed (or the clearing) and **keep everything in your bag**.
- **Day and night:** a 10-minute day. At night, cartoon **Night Slimes** and **Grumbles** come out in the dark, on the surface and in caves. Torches stop them from appearing nearby, and they poof in the morning sun. Sleep in a bed at night to skip to morning and set your spawn.
- **Animals:** pigs, sheep and chickens wander the grass. They give pork, wool, mutton, chicken and feathers.

## Crafting

Open **Craft** (no grid needed). Recipes are grouped into Basics, Tools, Building and Furnace. Tools and building recipes need a **Crafting Table** nearby; smelting and cooking need a **Furnace** nearby.

- Basics: planks, sticks, crafting table, torches.
- Tools: pickaxe, axe, shovel and sword in wood, stone, iron and gem. Tools wear out.
- Building: furnace, bed (wool + planks), stone bricks, wool from feathers, bounce pad (slimeballs).
- Furnace: iron and gold ingots, glass, smooth stone, cooked pork, mutton and chicken.

## Online play

Tap **Host online game** on the title screen. Anyone else opening the game sees your world in the lobby list and taps **Join**. Guests download the host's world (the seed plus every block change), then everyone shares blocks, mobs, animals and the time of day. Each player keeps their own bag, health and hunger.

- **On GitHub Pages (or any website):** online play goes through [Supabase Realtime](https://supabase.com/docs/guides/realtime) using the project in `SUPA` inside `index.html` (a publishable key, meant to be public; no database tables are used).
- **Inside Claude:** online play uses Claude's built-in live room for people the page is shared with.
- **Supabase free plan:** players only send updates when something changes. Free projects pause after about a week with no activity; open the Supabase dashboard to wake it up.

Thrown items lie on the ground for 5 minutes. Anyone who walks over them picks them up; online, the host decides who got it first so items are never duplicated. In the Bag, **Drop on ground** throws a whole stack.

Progress saves automatically in the browser.
