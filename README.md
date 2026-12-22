# Island Survival

A kid-friendly 3D survival and building game that runs in the browser. You wake up in a sunny clearing on a tropical island, gather what the island gives you, and build a cozy hut to sleep in.

Everything is in one file, `index.html`. It uses [three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) from cdnjs and the Baloo 2 font from Google Fonts.

## Play

Open `index.html` in a browser, or turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch) and open the page link.

**Phone:** drag on the left side of the screen to walk, drag on the right side to look around.
**Computer:** W A S D or the arrow keys to walk, drag with the mouse to look, scroll to zoom.

| Key | Action |
| --- | --- |
| E or Space | Main action (pick up, shake tree, bonk, give, cook, eat) or Place |
| F | Take back a built thing |
| H | Hold or put away a stick |
| B | Bag |
| C | Build |
| L | Lie down or get up |
| R or Q | Turn while placing |
| Esc | Close a panel or stop placing |

Progress saves automatically in the browser.

**Home screen:** on the GitHub Pages link, use Share → Add to Home Screen (iPhone) or Add to home screen / Install app (Android) to get the island icon. It opens full screen like an app.

## What's on the island

- **Gathering:** sticks, leaves, stones, flowers, seashells, cloth, coconuts from palm trees, berries from bushes and crabs on the beach. Everything goes into a 16-space bag.
- **Building:** Leaf Bed, Posts, Stick Frame, Leaf Roof, Cloth Roof, Stick Wall, Stone Block (stack up to 5 high, joins onto posts), Campfire, Stone Ring, Leaf Canopy, Torch, Stool, Table, Flag, Flower Garden and Sandcastle.
- **Huts:** in Build → Shelter, place a free **Hut Plan** to lay a green outline of a hut (turn it to choose the door side). Then make 4 Posts, 3 Stick Walls, a Stick Frame and a Leaf Roof, stand in the outline and tap the big button to add each part. You can also build a hut freely: 4 posts in a square, a Stick Frame, then a Leaf or Cloth Roof.
- **Stone House Plan:** a big two-room house. It needs 6 Posts, 5 Stone Walls, 2 Stick Frames and 2 Leaf Roofs. A Stone Wall is made from 1 Stone Block, 2 Stones and 1 Vine.
- **Vines:** drop from leafy trees now and then, and sometimes fall when you shake a tree.
- **One plan at a time:** while a plan is on the island, the Shelter tab shows its progress and a **Cancel plan** button. Cancelling removes the green outline; parts already added stay.
- **Build tabs:** Shelter, Fire, Food and Home.
- **Food:** berries, coconut meat (break a coconut with a stone), Berry Salad (1 coconut shell + 5 berries), and Crab on a Stick that you cook at a campfire. Food can be held, eaten or given to someone.
- **Fire:** campfires are hot to walk into. Strong wind blows from the north and blows a campfire away unless a stone or stick wall stands on its north side, or it has a Stone Ring. Rain puts fires out unless they are under a hut roof or a Leaf Canopy. Stand within the warm circle (2.5 stick lengths) to dry off.
- **Weather and night:** a day and night cycle, dark beaches at night, bats, random rain that makes you wet and cold, and gusts of wind.
- **Wolf:** from day 4 a wolf may come. Hold a stick and bonk it 3 times to chase it off, or feed it to make it a friend. Wolves stay away from fire.
- **Girl or boy:** pick your character on the title screen.

## Online play

Tap **Host online game** on the title screen to open your island. Anyone else who opens the game sees it in the lobby list and taps **Join**. Everyone shares the host's island: builds, the wolf, time of day, wind and rain. Each player keeps their own bag.

- **On GitHub Pages (or any website):** online play goes through [Supabase Realtime](https://supabase.com/docs/guides/realtime) using the project set in `SUPA` near the end of `index.html`. That key is Supabase's *publishable* key, which is meant to be public. The game uses Realtime channels only (no database tables).
- **Inside Claude:** online play uses Claude's built-in live room for people the page is shared with.
- **Free plan notes:** Supabase's free plan allows about 100 Realtime messages per second for the whole project and 2 million a month. The game sends player updates only when something changes (about 5 a second while moving) to stay well inside that. Free projects are paused after about a week with no activity; open the Supabase dashboard to wake it up.
