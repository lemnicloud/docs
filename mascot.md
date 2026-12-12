# Mascot

The angelbase mascot is **Basu-chan** (nickname Basu), a slender chibi anime girl who is half angel and half daemon. The split is a nod to Beastie, the FreeBSD daemon, because angelbase runs apps in FreeBSD jails. She sits on a fluffy cloud.

![Basu-chan](assets/mascot/mascot.jpg)

## Name

**Basu-chan**, nickname **Basu**. "Basu" is "base" said the Japanese way, an echo of angelbase. The -chan is affectionate: she is the familiar helper perched on the landing page, not a formal emblem. The product mark stays the pixel cloud; she is the girl.

## At a glance

She is split down the middle as you look at her:

- **Angel side** (viewer's left): turquoise hair, a turquoise eye, and a white feathered wing.
- **Daemon side** (viewer's right): purple hair, a purple eye, a purple bat wing, and a single purple horn.

A turquoise halo sits tilted over the angel side, like a sideways cap. She wears a seifuku: a white top, a purple sailor collar with white stripes, a turquoise ribbon bow on the chest, a purple pleated skirt, white socks, and brown loafers. The style is sticker-like anime illustration: thick clean outlines, flat colors, and (in the reference sticker) a white background.

She appears in four official renditions, which share the same design and should be read together:

| Rendition | What it is | Where |
| --- | --- | --- |
| Sticker | The reference sheet above | `docs/assets/mascot/mascot.jpg` (1024×1024 JPEG) |
| Hero perch | WebP art, upper body only, peeking over the demo window | `frontend/src/assets/hero/{peek,duck,pop}.webp` and their `@2x` copies |
| Closing illustration | Full-body painted figure on a small cloud, rising in the beam | `frontend/src/assets/hero/ascend.webp` and `ascend@2x.webp` |
| Pixel art | Script-drawn poses on her cloud, used around the landing page and on the side rail | `frontend/dev/mascot/draw.ts` → `frontend/src/components/mascot-art.ts` |

The palettes below are the ones to copy. The sticker and the closing illustration are pictures, so their pixels will not match the swatches exactly.

## Design sheet

**Silhouette.** A slim chibi with a large round head, a short split bob, one small horn on the daemon side only, a tilted halo, and two unmatched wings: a long feathered angel wing and a smaller bat wing. In the sticker, the pixel art, and the closing illustration she sits or stands on a fluffy cloud. The hero perch is only the part that shows above the demo window: head, wings, collar, bow, and hands on the frame.

**Halo.** Turquoise ring, worn tilted and shifted toward the angel side. In the pixel art it is a ring with a thinner back rim, tilted about 16° over the angel side (`HCX` 20, against a head center of 32). With a hard hat on, the halo floats above the hat and the horn pokes through the hat. In the original vector perch the ring was an ellipse at (434, 48), radius 86×22, rotated −7°, in turquoise `#6fcbd6` with a navy outline and a soft glow; the halo sits toward the angel side.

**Horn.** Only one, and only on the daemon side. It is small. In the pixel art it curves out from her head and its tip curls back in, tapering to a point. In the perch art it is the original small horn: a short back-curving shape filled with `#8a64d0`, a navy outline, two navy ridge lines, and a light ridge in `#b294e6`. In the closing illustration the same idea is a single sharp purple horn on the purple side, curving back and then up, with ridge lines. Do not grow extra horns, except that in the underworld pixel pose she may hold Beastie's trident instead.

**Wings.** The angel wing (viewer's left) is white and feathered: a fan of long feathers with a scalloped row of coverts. The bat wing (viewer's right) is purple, with an arm bone, a small claw at the wrist, finger bones, and a scalloped membrane. The bat wing must stay clearly smaller than the angel wing. When the hero perch wings were sized to the pixel art, the spans were 1.210 (angel) and 0.965 (bat) of head width, a bat/angel ratio of **0.797**, matching the pixel art or a little smaller; keep that relationship in all three perch poses. Both wings hinge behind her shoulders, below the hair.

**Hair.** A short bob, split at the midline: turquoise on the angel side, purple on the daemon side, not a mirror image. In the hero perch the angel side falls straight and soft; the daemon side flares out into a flicked point. Bangs and side locks follow the same split. Each eye matches its side.

**Outfit.** A regular seifuku, not a costume redesign. White top, purple sailor collar with white stripes, turquoise ribbon bow on the chest, purple pleated skirt, white socks, brown loafers. In the closing illustration the skirt has a white stripe near the hem. Sleeves are white; cuffs follow the collar (purple) or, on the angel-side hand in the perch, pick up the ribbon color.

**Bow.** A turquoise ribbon tied on the chest, in front of the collar. On the hero perch the bow sits at the demo window's top edge and is tucked behind the frame (the art is clipped at the window's top edge). Hands and cuffs may hang over the frame; the bow itself should not sit in front of the editor.

**Cloud.** A small fluffy lilac-white cloud under her in the sticker, the pixel art, and the closing illustration. The product mark (the haloed pixel cloud) is not her, and neither are the small section-label puffs (`PixelPuff`).

## Palettes

### Hero perch

The shipped perch is WebP raster art: `frontend/dev/hero/export.py` crops Grok's pictures in `frontend/dev/hero/grok/`, clamps the green fringe, and exports each pose at 1× and 2× with her head at 85 CSS pixels. The palette below is the original vector design target for those poses; the tokens are gone with the vector source, so treat the hex values as the reference, not literal code coordinates.

| Role | Hex | Original token |
| --- | --- | --- |
| Navy outline | `#1e1b5e` | `INK` |
| Skin | `#fcefe9` | `C.skin` |
| Skin shade | `#f1d9cf` | `C.skinShade` |
| Turquoise hair | `#6fcbd6` | `C.teal` |
| Turquoise hair (deep / back) | `#5fb8c9` | `C.tealDeep` |
| Turquoise hair lines | `#4fb0c2` | `C.tealLine` |
| Purple hair | `#9b7ad8` | `C.purple` |
| Purple hair (deep / back) | `#8564c8` | `C.purpleDeep` |
| Purple hair lines | `#7a58c0` | `C.purpleLine` |
| Angel-wing fill | `#ffffff` | `C.wing` |
| Angel-wing feather bands | `#c8eaef` | (inline) |
| Bat-wing membrane | `#a080de` | (inline) |
| Bat-wing membrane (deep) | `#8664ca` | (inline) |
| Bat-wing bones / light strip | `#b99be9` | (inline) |
| Bat-wing claw | `#cdb6f2` | (inline) |
| Horn fill | `#8a64d0` | (inline) |
| Horn light ridge | `#b294e6` | `C.batLight` |
| Collar | `#a58ae0` | `C.collar` |
| Ribbon bow | `#72cbd8` | `C.ribbon` |
| Angel iris | `#3fbfd0` → `#1f8aa0`, highlight `#8fe3ea` | `C.irisL` / `irisLDeep` |
| Daemon iris | `#9a6ad6` → `#5a32a0`, highlight `#d0b4f4` | `C.irisR` / `irisRDeep` |
| Blush | `#f4a9bd` | `C.blush` |
| Blush line / mouth | `#e57f9c`, mouth fill `#d9566f` | `C.blushLine` |
| Pop sparkle | `#ffe9a8` (and white) | (inline) |

### Pixel art

From `frontend/dev/mascot/draw.ts` (`PAL` / `MASCOT_COLORS`). One or two shades per color, under a one-pixel dark outline. Do not invent extra shades.

| Role | Hex | Key |
| --- | --- | --- |
| Outline | `#2e1f57` | `K` |
| Soft line | `#5b3f99` | `k` |
| Turquoise hair | `#7ee8e4`, `#3fc4cf`, `#258fa8`, highlight `#d9fffb` | `C` `c` `d` `1` |
| Purple hair | `#c09af2`, `#9a6fe0`, `#7348c4`, highlight `#efe2ff` | `V` `v` `x` `2` |
| Skin | `#fff1e8`, shade `#f5cbbb`, blush `#f7a3bd` | `S` `s` `B` |
| Angel eye | `#2cc8d2`, deep `#0f6f86`, highlight `#a6f7f3` | `A` `a` `Z` |
| Daemon eye | `#a368ec`, deep `#4f2aa0`, highlight `#cba8ff` | `M` `q` `4` |
| Eye white / teeth | `#ffffff` | `Y` |
| Mouth | `#e0607a` | `m` |
| Shirt / socks | `#ffffff`, shirt shade `#e4def6`, sock shade `#dcd5f0` | `W` `w` `O` `Q` |
| Collar and skirt | `#9b6cf0`, shade `#7647d1` | `U` `u` |
| Bow | `#5fe6e0`, shade `#2aa9bd`, highlight `#d0fffb` | `R` `r` `3` |
| Loafers | `#8a5636`, sole `#5c351f`, highlight `#b07a52` | `N` `n` `o` |
| Angel wing | `#ffffff`, shade `#e1d9f7`, inner outline `#c3b7e8` | `F` `f` `e` |
| Bat wing | `#8a5ad6`, bone `#a984ec` | `X` `J` |
| Halo | `#2cc8d2`, highlight `#e6fffc`, back rim `#1d8c9c` | `T` `E` `5` |
| Horn | `#8f5fe0`, light `#b896f5`, root `#5f36b0` | `H` `h` `i` |
| Cloud | `#f6f2ff`, mid `#ddd2fb`, underside `#bfb0ef` | `L` `P` `p` |
| Hard hat | `#f5c542`, shade `#b8860b`, highlight `#ffe58a` | `y` `D` `6` |

Prop greys and extras used by some poses: metal `#c9c2d9` / `#8a829a` (`g` `G`), sweat `#9fe8ff` (`b`), gift accent `#e07ba0` (`z`).

The product mark (the haloed pixel cloud in the logo) is a different sprite, with its own colors: outline `#7a62d6`, cloud `#c4b5ff`, highlight `#efeaff`, face `#3b2a6b`, cheeks `#f27fae`, halo `--brand-turquoise`. Do not treat those as Basu-chan's palette.

### Closing illustration

`ascend.webp` is a painted full-body drawing in the perch art's style, not a flat swatch sheet. Stay close to the palette above: navy outline near `#1e1b5e`, turquoise and purple hair, white feathered wing, smaller purple bat wing, seifuku, turquoise halo. The background is transparent. In the page she gets a turquoise glow, and in dark mode a faint light rim so the navy outline does not sink into the night (`theme.css`, `.ascend-girl`).

## Appearances and assets

Paths are relative to the parent directory that holds this repository and the component repositories. Generators live in the frontend repository. Change the scripts, not the generated output, when redrawing the perch or the pixel art.

| Asset | Size | Used by | Notes |
| --- | --- | --- | --- |
| `docs/assets/mascot/mascot.jpg` | 1024×1024 | This sheet | Sticker reference, white background. |
| `frontend/src/assets/hero/peek.webp` | 350×158 CSS (700×316 at 2×) | `DemoPerch` in `frontend/src/pages/Landing.tsx` | Default perch: open eyes, smile, both hands on the frame. |
| `frontend/src/assets/hero/duck.webp` | 291×128 CSS (582×256 at 2×) | `DemoPerch` | She ducks to read; mouth is a small "o"; eyes glance down. |
| `frontend/src/assets/hero/pop.webp` | 350×158 CSS (700×316 at 2×) | `DemoPerch` | She pops up: angel-side wink, open mouth, peace sign on the daemon side, one hand on the frame. |
| `frontend/src/assets/hero/ascend.webp` | 409×432 | `AscendBeam` in `frontend/src/components/descent.tsx` | Closing-card figure, 1×. |
| `frontend/src/assets/hero/ascend@2x.webp` | 818×864 | `AscendBeam` (`srcSet`) | Same picture, 2×. |
| `frontend/dev/hero/export.py` | | Exports the three perch poses from `dev/hero/grok/` to WebP | Prints each pose's CSS size, window-edge offset and left offset for `PEEKS`. Hands are drawn over the edge; everything else is clipped to it. |
| `frontend/dev/mascot/draw.ts` | | Writes `frontend/src/components/mascot-art.ts` (`bun dev/mascot/draw.ts`) | Pixel generator. `--preview DIR` also writes every pose and frame. |
| `frontend/src/components/mascot-art.ts` | | `pixel-scene.tsx` | Generated. Do not edit by hand. |
| `frontend/src/components/pixel-scene.tsx` | | Landing, companion, monitoring, heaven gate | `PixelMascot`, `PixelMiniMascot` (16×13 head), `SmithPixels` (16×21 smith), `PeekingHouse`, `PixelPuff`. |
| `frontend/src/components/descent.tsx` | | Closing beam and side companion | `AscendBeam`, `Companion`. |

**Hero perch.** On wide screens (`lg` and up) she peeks over the top-right of the demo editor, just left of Deploy, hanging up from the window's top edge. `PEEK_WIDTH` is a 150 CSS-pixel box; each pose has its own exported size, window-edge offset and left offset in `PEEKS` (`peek` and `pop` 350×158 at `-113px`, `duck` 291×128 at `-82px`). Between 1024px and 1279px she is scaled to 0.88 from the top right so the angel wing clears the hero copy. Poses swap instantly (opacity only, no fade). She bobs 2px on a 3.6s loop (held still when `prefers-reduced-motion` is set). In dark mode a faint light rim keeps her navy outline readable.

**Closing illustration.** She stands full-length on a small cloud in the beam of the closing card (`#ascend`), one hand waving, the other on her hip, wings out, halo on, no tail. The image is `width` 409 `height` 432, shown at `clamp(11.5rem, 28svh, 16.5rem)` tall, or `clamp(14.5rem, 34svh, 20rem)` from the `md` breakpoint up. Turquoise motes rise in the beam. With reduced motion she is already at the top of the beam.

**Pixel companion.** On viewports 1400px and wider she rides the depth gauge in the right margin (`Companion`): `wave` in heaven, `trident` once she passes the horizon into the underworld, `angel` from the closing card back up. On smaller screens (`sm` through 1399px) the same poses wait in the bottom-right corner, and step aside for the footer. This is the same `PixelMascot` as the rest of the page.

**Other pixel spots** (details and motion in [frontend.md](frontend.md#mascot)):

- Feature cards: `lock`, `scale`, `drive`, `network`, `sleep`, `database` (hops on hover).
- Deploy steps: `branch` over Check out, `hardhat` over Build, `rain` over Roll out.
- Volumes slider: `lock`, next to the Encrypted label; the FreeBSD database tile also uses `drive`.
- Logs & monitoring: `PixelMiniMascot` by the HTTP chart; `panic` during a burst of 502s.
- Hero without the demo: `SmithPixels`, the standing smith in a hard hat at the heaven-gate forge.
- FreeBSD service tiles: her mini head peeks over the highlighted house (`PeekingHouse`).
- Section labels use `PixelPuff`, the small mark-like cloud, not the girl.

## Poses

### Hero perch (`DemoPerch`)

Wired in `frontend/src/pages/Landing.tsx`. The window is hidden below 1024px, and so is she.

| Pose | File | When | Face and hands |
| --- | --- | --- | --- |
| `peek` | `peek.webp` | Default, and when she comes back from a duck | Smile, both eyes open, both hands gripping the frame. Small sparkles. |
| `duck` | `duck.webp` | While the visitor types in the demo, and if left alone for 30 seconds | Head dropped, mouth a small "o", eyes glancing down, both hands on the frame. |
| `pop` | `pop.webp` | Pointer or focus on Deploy | She rises slightly, angel-side wink, open mouth, daemon-side peace sign; only the angel-side hand stays on the frame. White and gold sparkles. |

A pointer move over the window wakes her from the idle duck. Pose changes should stay instant.

### Pixel art

A pose is her eyes, her mouth, where her arms are, and any props. Animations are two-frame channels: `px-blink-*` (eyes shut for a moment every few seconds), `px-toggle-*` (a steady swap), `px-flap-*` (wings), plus prop classes for rain (`pixel-drip`), Zs (`pixel-zz`), and a sparkle (`pixel-twinkle`). With `prefers-reduced-motion`, every pose holds its first frame.

Sizes below are the cropped sprite in her own pixels, from `MASCOT_SPRITES`. Her body's origin is the same in every pose: the cloud's bottom is at `oy + 63`, its middle at `ox + 32`.

| Pose | Size (w×h) | What she does |
| --- | --- | --- |
| `plain` | 67×64 | Sits on her cloud and blinks. |
| `wave` | 67×64 | Waves her daemon-side hand over the bat wing. |
| `branch` | 67×64 | Holds up a git branch like a wand; a sparkle twinkles by it. |
| `hardhat` | 67×70 | A hard hat on, her halo floating over it and her horn through it; swings a hammer. |
| `rain` | 67×67 | Arms up and happy; her cloud rains drops. |
| `lock` | 67×64 | Winks with a finger to her lips, by a padlock: a secret. |
| `scale` | 68×64 | Two small copies of her stand on her cloud and wave. |
| `drive` | 67×64 | Hugs a drive in her lap. |
| `network` | 72×64 | A tin-can phone at her ear, its string over to a little house. |
| `sleep` | 67×64 | Asleep, Zs rising, while a gear turns beside her. |
| `database` | 67×64 | A present with a database on it; its lid pops open. |
| `trident` | 67×64 | Holds Beastie's trident, with a cat smile. |
| `angel` | 73×64 | Arms up and happy, wings flapping. |

Mini sprites, drawn by hand in `draw.ts`: head 16×13 (`PixelMiniMascot`; `panic` squeezes her eyes shut, with a wail and a sweat drop), standing 16×21 (`MINI_STAND` for the `scale` minis; `SmithPixels` is the hard-hat variant).

### Closing illustration

One stance, not a named pose in code: full body, standing on her cloud in the beam, angel-side hand waving, daemon-side hand on her hip, wings open, halo on, sharp ridged horn, seifuku and loafers, no tail. Do not swap this out for the pixel `angel` pose in the beam; the rail companion still uses pixel `angel` when the reader reaches the closing card.

## Drawing rules

Do:

- Keep her chibi and slim, with a large head, big eyes set low, a small mouth, and blush.
- Keep the left/right split: turquoise angel, purple daemon, as you look at her.
- Draw only one horn, only on the daemon side.
- Keep the bat wing clearly smaller than the angel wing, around a **0.797** span ratio (see Design sheet).
- Keep the halo turquoise, tilted, and shifted to the angel side.
- Keep the seifuku and the turquoise chest bow. On the perch, tuck the bow behind the editor frame.
- Use the palettes above. Pixel art stays at one or two shades per color, under the dark outline.
- Give the angel wing visible feathers; do not reduce it to a blank white sail.
- Let the two sides differ in silhouette (straight soft hair on the angel side, a flicked point on the daemon side; unmatched wings). Do not mirror one side to make the other.
- Stay consistent with this sheet when adding a new pose or a new rendition.

Do not:

- Add a second horn, or put a horn on the angel side.
- Put turquoise on daemon features (horn, bat wing), or purple on the halo.
- Add a tail in new art. The sticker, the pixel generator, the perch, and the closing illustration are all tailless. A painted tail stub on an earlier closing figure was removed on purpose; do not bring it back. The pixel companion was left alone during that cleanup, and the current `draw.ts` sprites also have no tail. Do not add one there to "match" anything.
- Give her headphones, a holographic or KAngel-style outfit, or long ribbon twintails. Do not make her resemble KAngel.
- Redraw her as a realistic adult, a super-deformed blob, or a logo-like mark. The pixel cloud with a halo is the mark; she is the girl.
- Edit `mascot-art.ts` by hand, or treat uncommitted experiments in `frontend/dev/hero/export.py` and the pictures in `frontend/dev/hero/grok/` as the source of truth. The shipped perch is the committed `peek` / `duck` / `pop` WebPs; the shipped closing figure is the committed WebPs.
- Put the chest bow in front of the demo window on the perch.
- Make the bat wing as large as, or larger than, the angel wing.
- Change the pixel clouds, the corner companion, or the rail mascot when the task is only the closing illustration (or the other way around), unless you are asked to.

## Personality and voice (proposal)

The name is decided; the voice below is a proposal for copy, alt text, and any future lines she might say.

Basu-chan is curious and close by. She perches on the editor to watch the code, ducks in when someone starts typing, cheers when Deploy is about to be pressed, and dozes if she is left alone. She is one girl with two habits, not two characters: the angel side is careful (is this safe to ship, is the jail shut, is the secret locked), and the daemon side is impatient to go out to the edge. angelbase is both of those things, so she is too.

She talks in short, warm lines, a little teasing, never corporate. She can say "deploy", "jail", or "edge" the way a teammate would, not the way a slogan would. The -chan is for us and for casual copy; on the page she does not need to announce her name.

Sample lines (proposal):

- "I'll watch the editor. You write."
- "Typing? I'm coming closer."
- "Deploy? Wings out."
- "Quiet for a while... I'll just rest my eyes."
- "Heaven is for serving. The underworld is for the build."
- "Safe on this side, fast on the other. You get both."
- "The jail is locked. That's a good thing."
- "Edge is up. I'm already there."

## Lore (proposal)

Treat this as flavor for the landing's heaven / underworld descent, not as product copy that has to appear on the site.

Basu-chan is the spirit of the base: the layer everything else sits on. Her angel half is the open sky, the public URL, light mode, and the safe path. Her daemon half is a bow to Beastie and to the jail she helps keep: the forge, the edge, dark mode, and the work that happens under the horizon. She walks the reader down from the hero sky, picks up the trident in the underworld, and rises in the beam when a service comes back to life. She does not pick a side. The whole point of her is that the platform is both a soft landing and a sharp edge.
