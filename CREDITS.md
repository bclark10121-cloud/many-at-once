# Credits

Many at Once is an original game. The fight maths, the start screen's clouds, shadows and reeds and the sound effects
are made in code for this game. No personal names here (G1.11).

## Music (found through the Patch.gg asset library)

- Start screen: "Truth in the Stones" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1700059), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/).
  Changes for this game: cut to its first 3 minutes with a 4 second fade out, level set to about -18 LUFS with its peaks under -1 dBTP (G5.28), converted to Ogg Vorbis. File `audio/title.ogg`.
- Play: "Hot Pursuit" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1700084), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/).
  Changes for this game: level set to about -18 LUFS with its peaks under -1 dBTP (G5.28), converted to Ogg Vorbis. File `audio/play.ogg`.

## Font

- Title font: Barrio by The Barrio Project Authors, from Google Fonts (https://fonts.google.com/specimen/Barrio). Licensed under the SIL Open Font License, Version 1.1 (`fonts/OFL-Barrio.txt`, https://openfontlicense.org).
  File `fonts/title.woff2`.

## Made for this game

- Pictures: the start screen backdrop (`art/title_backdrop.webp`, from `art_src/reference/title_backdrop.jpg`) and the app icon (the sling and glove, `icon_src/`), made with Google Gemini for this game. Our own.
- The start screen scene, Cloud shadows: the clouds, their shadows, the reeds and the birds drawn in code over the backdrop (`scripts/title_art.gd`). Our own.
- The herder and the grazers (from 0.3): original reference views made with Google Gemini for this game (`art_src/reference/`), turned into 3D models with Meshy (licence Private, our own) and rendered into the sprites in `art/sprites/` with Blender by `tools/sprites/` (G8.5). The herder's moves come from Meshy's motion library with the model. From 0.5.1 her staff drawings render from `art_src/models/herder_meshy_staff.glb`, the same model with more moves from that library, and the crook is modeled in code by `tools/sprites/render_staff.py`. Our own.
- The skitter and the crier (from 0.6.0): the running lake bird and the pouch heron. Original pictures and reference views made with Google Gemini for this game (`art_src/zones/`, `art_src/reference/`), turned into 3D models with Meshy (licence Private, our own), then rigged, posed and rendered in Blender by `tools/sprites/render_birds.py`.
- The spitter (from 0.6.1): the frilled newt. Original pictures and reference views made with Google Gemini for this game, turned into a 3D model with Meshy (licence Private, our own), then painted, rigged and posed in Blender by `tools/sprites/render_newt.py`. Its mud is drawn in code by `tools/sprites/make_mud.py`.
- The champions' cord and tassels (from 0.7.0): built in code and rendered in Blender by `tools/sprites/render_tassels.py`, packed by `tools/sprites/make_tassels.py`. Our own.
- The reed beds (from 0.6.1): the reeds, bundles, boat, planks and mud ground are cut from original pictures made with Google Gemini for this game (`art_src/reference/props_reeds.jpg` and `tex_mud.jpg`).
- The near pasture (from 0.3): its ground, walls, pens, town wall and props are painted level art made with Google Gemini (nano banana pro) for this game (`art_src/reference/`), turned into textures and props in `art/level/` by `tools/level/make_level_art.py` and laid out by `scripts/pasture_art.gd`. Our own.
- The town (from 0.4): its buildings, the minibus, the chest and the other props are painted level art made with Google Gemini (nano banana pro) for this game (`art_src/reference/town_*.jpg`), cut into `art/level/` by `tools/level/make_level_art.py`. Our own.
- The four town keepers (from 0.4): painted with Google Gemini (nano banana pro) for this game (`art_src/reference/town_keepers.jpg`), cut into `art/keepers/` by `tools/level/make_keeper_art.py`. Their sway is drawn in code (`scripts/keeper_draw.gd`). Our own.
- The skill pictures and the knotted cords (from 0.5): painted with Google Gemini (nano banana pro) for this game (`art_src/skills/`), cut into `art/skills/` by `tools/level/make_skill_art.py`. Our own.
- The staffs (from 0.5.1): the three staffs in the bag and the swing and Sweep pictures on the bar, painted with Google Gemini (nano banana pro) for this game (`art_src/staff/`), cut into `art/items/` and `art/hud/` by `tools/make_item_art.py` and `tools/make_hud_art.py`. Our own.
- Sound effects: Leather and stone, made in code by `tools/make_sfx_game.py` (`audio/bow.wav`, `heavy.wav` and `hit.wav` to `bag.wav`, and from 0.2 `audio/item_drop.wav`, `item_good.wav`, `item_gold.wav` and `equip.wav`). From 0.3.1 `bow.wav` (a bowstring snap and a short arrow hiss) takes the place of the sling sound and `heavy.wav` is a deeper string thrum. `miss.wav` (a soft wooden thock into turf) plays when an arrow misses. Our own.
- The sounds of the wet pasture (0.6.0): `audio/cry.wav`, `patter.wav`, `chirp.wav` and `wade.wav`, made in code by `tools/make_sfx_birds.py`. Our own.
- The sounds of the reed beds (0.6.1): `audio/cheeks.wav`, `audio/mud_step.wav`, `audio/plank_step.wav`, `audio/rustle.wav`, `audio/spit.wav` and `audio/splat.wav`, made in code by `tools/make_sfx_reeds.py`. Our own.
- The sounds of the champions (0.7.0): `audio/champ_wake.wav`, `champ_crouch.wav`, `champ_land.wav`, `champ_fuse.wav`, `champ_burst.wav`, `champ_thick.wav` and `champ_fall.wav`, made in code by `tools/make_sfx_champions.py`. Our own.
- The menu sounds `audio/click.wav`, `audio/blip.wav` and `audio/pick.wav`, made in code by the studio starter. Our own.

## Tools

- Godot Engine 4.7. https://godotengine.org (MIT licence)
- Blender 5.3, for the sprite renders. https://www.blender.org (GPL, a tool only: nothing of Blender ships in the game)
