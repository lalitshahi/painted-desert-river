# Painted Desert River

**[Play in your browser](https://lalitshahi.github.io/painted-desert-river/)**

This is a recreation of the desert river scene from [@pradeepXkapoor](https://x.com/pradeepXkapoor/status/2137226519349281210): a swipe across dry desert ground reveals a winding river and the plants that grow along its banks.

Built with **Claude Opus 5.6** as a single self-contained WebGL2 page. Requires a browser with WebGL2 support.

## How to interact

Click and drag your mouse, or drag a finger on a touchscreen, across the desert to draw a river. Release to let the water and plants return to dry sand.

If you don't interact, the page plays a looping 20-second demonstration. Sound starts only after your first interaction. Reload the page to return to the demonstration.

You can also download `index.html` and open it directly in Chrome. Add `?demo=1` to the URL to play the demonstration.

## Credits

The Painted World style prompt and concept come from [@pradeepXkapoor](https://x.com/pradeepXkapoor/status/2137226519349281210).

## Prompts

### Initial prompt

~~~~text
Create a **Painted World**: a small patch of a living place, painted in real 3D brushstrokes on bare cream paper. One hand gesture changes it, and the change is the wonder.

## YOUR SCENE

- **Place:** a sun-baked red-rock desert canyon floor in late afternoon, backed by layered flat-faced sandstone cliffs and boulders, scattered dry scrub and warm terracotta sand.
- **Gesture:** draw a slow, sweeping S-curve with the fingertip from the mouth of the canyon cliffs down across the dry sand to the lower-left edge.
- **Reveal:** where the fingertip drags, the dry sand carves open into a deep winding riverbed that fills with cool blue-teal flowing water and shimmering light; along both banks, lush multi-toned green reeds, sedges, shrubs and a few tiny purple wildflowers grow in stages from damp earth, then shoots, then full swaying banks.
- **Return:** when the hand lets go, after holding the full oasis long enough to enjoy it, the water slowly recedes and dries back into damp earth, the reeds wither and fade back into sand, and the desert settles softly back to its quiet opening state with drifting warm light.

## THE LOOK

**Paint, not a filter**
- Build the picture from hundreds of thousands of separate brushstrokes laid on 3D forms. Never render a normal scene and put a paint effect over it.
- Each stroke is one flat, mixed colour, chosen at its middle from the light, the shadow and the material there. No gradients inside a stroke.
- Strokes follow the form: down a wall, along a trunk, with the flow of water, the way grass leans.
- Strokes stay fixed to their surface as it moves. They never swim, flicker or pop. They fade in and out.
- Put a solid underpainting beneath them in the same colours, so no dark gaps show.
- Use broad strokes for big calm areas and small ones only where the eye should rest. Show fine bristle marks and slightly raised paint that catches the light.

**Paper and edge**
- The background is empty warm cream paper, about #F1EADB, with a faint grain. No sky, no backdrop, no frame.
- The scene is one island of paint, filling about 90% of the width.
- Its edge is ragged, made by the ends of real strokes. Never a clean cut, a soft blur or a vignette.
- Tall things, such as a tree trunk, dissolve into loose strokes before they reach the edge of the picture.

**Light**
- One clear sun direction. Light does most of the storytelling.
- Split every surface into two families: warm, clean light and cool, coloured shade (blue, violet or blue-green).
- Shadows are long and soft-edged, and they describe the ground they fall on. Shade is never black or grey.
- Avoid the default orange sunset, glow, lens effects and floating dust.

**Colour**
- Natural colours, just lively enough to feel alive. Not dull, not vibrant, never neon.
- If the picture looks flat, lift the muted colours a little and leave the strong ones alone. Never tint the paper.
- Vary the hue inside each mass. Lit grass leans yellow-green, shaded grass leans blue-green.
- Hold greens and oranges back, because they turn garish first.
- Keep a few small accents, such as some flowers or one red cloth, and place each one on purpose.

**Composition**
- Look down at the scene from a raised, fixed camera, as if at a small world on a table, but never like a toy or a plastic model.
- One clear hero. Everything else supports it.
- Make it full, with a foreground, a middle, a background and small things to find on a second look.
- Leave large quiet areas beside the detailed ones. If in doubt, take something away.
- It must read in one second, even at thumbnail size.

**Shapes**
- Give every main form a silhouette you chose. No potato rocks, plain boxes, perfect circles or repeated copies.
- Rock has flat faces, straight layers and deep shaded cracks. Holes look dug and worn. Walls are uneven.
- Plants grow as one big mass with a few stragglers, in mixed heights, leans and ages. No equal tufts, no even scatter.
- Animals are real, calm and well observed. No cartoon faces, mascots or jokes.

## THE MOVEMENT

- One gesture, shown by a small, soft, pale circle where the fingertip touches.
- The hand moves the world, and the material answers with its own weight: turf folds, snow crumbles, stems bend from the foot, water finds its bed.
- The reveal arrives in stages, never all at once. For example: bare ground, then grass, then flowers.
- On release, the world returns by itself for a natural reason, then settles with a small follow-through.
- Everything flows. No sudden starts, dead stops, choppy steps or rushing.
- Something is always gently alive: breathing, a breeze, drifting shade, moving water.
- Hold the reveal long enough to enjoy it.

## THE SOUND

- Only quiet, close, natural sounds that belong to the scene and follow what happens in it. No music.
- Let the sound change with the reveal, as when the birds go quiet once the ground opens.

## WHAT TO MAKE (HEADLESS BUILD INSTRUCTIONS)

Build the complete, self-contained **playable offline HTML page** as `index.html` in the current directory, using pure **WebGL2** (no external CDN scripts, no stock images, no downloaded models, no build step required — just a single `index.html` that opens directly in Chrome).

Requirements for `index.html`:
1. **Canvas & framing**: Square 1:1 composition centered cleanly on the warm cream paper background (`#F1EADB`), filling the viewport cleanly at 1080x1080 (and responsive to any square or rectangular window, with paper extending seamlessly to the edges). No UI chrome, no buttons, no text overlays, no HUD, no borders — just the painted world on bare cream paper.
2. **Real 3D brushstrokes in WebGL2**:
   - Render hundreds of thousands (e.g., 120,000–250,000+) of instanced 3D brushstroke quads/ribbons placed directly on the 3D terrain heightfield, layered flat-faced sandstone cliffs, boulders, carved riverbed, flowing water surface, and multi-layered bank reeds/grasses/shrubs.
   - Include a solid painted underpainting mesh beneath the strokes in matching warm-lit / cool-violet-shaded colours so zero dark gaps show.
   - Give each stroke a realistic procedural bristle-textured alpha & subtle normal/impasto ridge so it catches the warm directional sunlight, with one flat mixed colour per stroke (no gradients inside a stroke), ragged brush-end island silhouette on the cream paper (no circular mask or soft vignette!), and broad strokes for calm sand vs finer strokes on cliff strata, water ripples, and reeds.
   - Ensure the WebGL2 shaders compile cleanly and run smoothly in Chromium (including software WebGL2 / SwiftShader without crashing or exceeding texture/buffer limits).
3. **Interactive + Seamless 20s Auto-Demo Loop**:
   - **Auto-demo mode**: When loaded with `?demo=1` (or automatically after 1.0s of no user input), play a seamless, looping **20-second** choreography that matches the Painted World film:
     - `0.0s–1.5s`: Calm sunlit desert canyon on cream paper, subtle drifting cloud shadow & gentle breeze on dry scrub.
     - `1.5s–7.5s`: A small, soft, pale fingertip circle (translucent light circle with a delicate rim) enters near the canyon cliff mouth and draws a smooth, graceful S-curve down to the lower-left edge. The sand carves into a riverbed behind the fingertip; cool teal-blue water flows in from the canyon mouth along the carved channel; banks darken with moisture, then sprout low green shoots, then lush swaying reeds, sedges, and tiny violet wildflower accents in stages.
     - `7.5s–13.0s`: Fingertip lifts gently; hold the full, living desert oasis with shimmering flowing water strokes and gently swaying reeds.
     - `13.0s–18.5s`: The oasis naturally recedes — water thins and evaporates into damp sand, reeds gradually fold/fade back, dry sand reclaims the channel with subtle follow-through.
     - `18.5s–20.0s`: Quiet desert settled seamlessly back to the exact opening state so the 20s loop joins invisibly.
   - **Interactive mode**: On any mouse or touch pointerdown/move/up, immediately take over from auto-demo so the user can draw their own river path anywhere across the desert floor with the soft pale fingertip circle, watching the water and staged reeds bloom along their stroke and naturally dry back after release.
   - **Time handling**: Drive all animation from `performance.now()` inside `requestAnimationFrame` (clamping large `dt` spikes safely, but advancing cleanly on fixed 33.33ms virtual-time steps) so deterministic frame-by-frame recording at 30fps or 60fps produces buttery-smooth, flicker-free motion.
   - **Sound**: Synthesize quiet, close, natural Web Audio ambience (soft desert wind, trickling water swelling with river fullness, gentle rustling reeds) that stays muted until the user's first pointer/key interaction.

Do not stop after stills — build the full working `index.html` now, verify there are no JS or WebGL shader errors, and refine the visual craft until every paused frame looks like an authentic hand-painted gouache/oil miniature on bare cream paper.

## CHECK YOUR OWN WORK

Look at every picture whole, at thumbnail size and cropped close. Fix it if any answer is no:

- Can a stranger say what it is, and what changes, in one sentence?
- Does the reveal show something the opening did not promise?
- Does any close crop still look painted on purpose?
- Are light and shade two clear colour families, with no black, mud or neon?
- Is there a calm place for the eye to rest?
- Does the edge look like brush ends on paper?
- Does the movement flow from start to finish, with no pops or flicker?

Expect many rounds on the stills. The aim is the highest level of craft, without chaos or clutter.
~~~~

### Refinement prompt

~~~~text
You are refining the existing `index.html` (Painted World: Desert Canyon River) in this directory. Round 0 already works cleanly with zero errors, real 3D brushstrokes on cream paper, and a smooth 20s S-curve reveal/return loop.

Now push the art direction from "good prototype" to **gallery-grade gouache/oil craft** that matches or beats the very best Painted World pieces. Fix these 5 specific visual weaknesses while keeping everything that already works (zero errors, WebGL2 pure code, 20s `?demo=1` auto-demo loop + interactive mouse/touch drawing, virtual-time `performance.now()` compatibility):

1. **Natural Sandstone Mesas, Not Blocky Cubes**:
   - Replace the boxy, U-shaped "Lego castle wall" of rectangular stepped cubes at the back with **sculpted, weathered red-rock canyon buttresses / sandstone mesas** spanning the upper rim (about 25-30% of the island height, opening into a wide sunlit desert basin below).
   - Give the cliffs **deep vertical shaded clefts/chasm cracks**, smooth horizontal sedimentary rock strata painted with directional strokes, weathered slightly rounded/angled mesa crowns, and **tumbled talus boulders and scree** spilling naturally from the cliff base onto the sand.
   - Keep the cliffs warmer sunlit peach-ochre (`#E8B084`, `#D68E64`) on lit faces and rich cool plum-violet (`#6B546E`, `#856578`) in the deep vertical clefts and shadowed faces.

2. **Bold Light-and-Dark Value Masses on the Desert Floor (Brush Authority)**:
   - Right now the desert floor is too uniform in value and covered in even small dabs.
   - Paint the desert floor with **broad, confident, sweeping strokes** and **strong three-value light/dark planning**:
     - Bright sunlit cream-ochre sand (`#F3D5A5`, `#EBC28E`) across the lit upper-center and right flats.
     - Rich warm terracotta-rose sand (`#D68E73`, `#C77C64`) in the lower/mid slopes.
     - **Sweeping, soft-edged cool mauve-violet shadows** (`#8E6E78`, `#A58086`) cast from the cliffs and a large drifting cloud shadow sweeping gently across the basin — so even the opening frame at t=0.5s has dramatic light-and-dark poster composition!
   - Add small, well-placed desert life with crisp long shadows: weathered boulders, dry desert scrub bushes, tufts of dry grass, and tiny stones along the basin floor so the scale reads instantly.

3. **Deep Carved Cut-Banks & Luminous Flowing Water**:
   - When the fingertip carves the S-curve river, give the channel **real 3D depth**: steep shaded earthen cut-banks on the bends with dark warm-umber/plum shadow beneath the lip, so the water sits *down inside* the carved earth rather than looking painted on top.
   - Upgrade the water colour from flat cyan to **rich painterly river water**: deep dark slate-teal (`#1B3B44`, `#264E58`) along the shaded banks and bends, contrasted with **luminous sky-silver / pale blue-grey reflection sweeps** (`#9ABBC4`, `#C7DBE0`) catching the light along the flowing current, plus subtle animated white-cream ripple/foam flecks over submerged river stones.

4. **Lush, Multi-Layered Oasis Vegetation**:
   - Make the staged bank bloom much richer and more organic across the inner S-bends (not a thin uniform border):
     - Stage 1: damp darkened terracotta/umber earth spreading from the water's edge.
     - Stage 2: low sunlit yellow-green sedges and grass tufts (`#98BA46`, `#B2CC5C`).
     - Stage 3: taller swaying vertical reeds, fuller deep blue-green shaded willow/tamarisk shrubs (`#2B5233`, `#3E6E3C`) especially nestled near the canyon mouth and river bends, casting soft shadows onto the water and sand, plus sparse tiny purple-violet wildflower dots placed purposefully.
   - Ensure the return phase (13.0s-18.5s) transitions gracefully back to dry sand without looking muddy or flickering.

5. **Authentic Ragged Dry-Brush Edge on Cream Paper**:
   - Break up the overly uniform/circular outer silhouette of the painted island.
   - Let the outer perimeter dissolve naturally into **loose, varied, sweeping brushstroke ends** (broad horizontal/diagonal dry-brush strokes of peach, ochre, and mauve-shadow fading unevenly onto the `#F1EADB` cream paper with subtle paper grain). Keep the island filling ~88-90% of the 1080x1080 frame with generous breathing room around the ragged edges.

Verify that `index.html` has zero syntax or WebGL2 shader errors and renders smoothly at 1080x1080. Preserve the exact 20s `?demo=1` auto-demo loop and interactive drawing.
~~~~
