---
name: maya-effects
description: Indian mythology Tholu Bommalata shadow-puppet shorts, 225+ coded components, cinematic lighting. Commands start/topics/script. Voice and theme only, no code SFX.
---

# MYTHIC PUPPET SKILL — FINAL (Alfaaz, updated 2026-12-17)
225+ detailed modelled components (kit+kit2+kit3+kit4+kit5), cinematic lighting,
theme-only audio, new-character/new-scene coding rule, start/topics/script workflow.

---
# SKILL: Mythic Puppet — Indian Mythology Shadow-Puppet Shorts

Build original 9:16 (1080×1920, 30 fps) mythology shorts in the traditional
Tholu Bommalata leather shadow-puppet genre: jointed profile puppets on a warm
backlit screen, code-drawn (canvas/Three.js where useful), no AI images/video,
no paid APIs. Study reference videos for *technique and format* only — never copy
another creator's exact artwork, characters, scripts, shots, branding or end cards.
Every asset and line of narration is original, facts verified in source texts
(Ramayana, Mahabharata, Puranas).

## Workflow commands
- **"start"** → confirm ready, ask: topics, or a topic of mine?
- **"topics"** → 10 clean, high-performing topic ideas: lesser-known episodes /
  origins / symbolism, each with a one-line paradox hook. No repeats of done topics.
- **"script"** (after topic chosen) → full plan in pipeline order (below) + script.
  Default: I write the script and generate local TTS voice. If user uploads a
  voiceover, sync every beat/caption to their audio word timings instead.
- **Build** → render MP4 + cover + title/caption/hashtags. One video per request.
  Never upload without explicit confirmation of destination/title/visibility.

## Production pipeline (exact order, every video)
1. **Title** — curiosity-gap promise ("Before Karna, This Armour Was on Someone Else").
2. **Story** — source-checked angle; list facts + text sources; note regional variants.
3. **Scripting** — see Script DNA. ~2.6 words/sec; 40 s ≈ 105 words; longer story
   episodes may run 2–3 min with the same DNA.
4. **Frames** — beat list: NEW frame/background every ~1.5–2.5 s, landing on spoken
   words, explaining what happens right then (wide → close-up → reaction/detail).
5. **Characters** — cast per frame, consistent identity/palette; build missing
   puppets/props as reusable code components.
6. **Actions** — living animation always (below); gestures land on their word.
7. **Captions** — Cinzel ALL-CAPS karaoke (below).
8. **Music** — original drone/theme bed only, ducked under voice. NO code-generated
   SFX sounds, ever.
9. **QA + render** — contact sheet every 0.5 s; inspect every frame; critique pass
   against this spec (border weight, static beats, collisions, caption timing);
   fix and re-render only what changed. Deliver MP4 + cover + posting text.

## Script DNA (from reference analysis)
- **Paradox hook (0–3 s):** a famous thing + a wrong-owner/wrong-place twist.
  "Karna's golden armour. Everyone knows it. But before him, that armour was on
  someone else's body."
- **Frame narrator:** a questioner + sage dialogue ("O sage… where did that armour
  come from?" / "O king, under that armour lay a mother's secret.") — gives exposition
  a voice and built-in cliffhangers.
- **Dramatic short sentences.** Present-tense scene painting: "Very tall. Matted hair,
  a beard, a staff in his hand. And such fire in him, as if he were burning."
- **Name-drop reveal:** describe first, name last ("…The sage Durvasa.").
- **Dialogue beats** in quotes; characters speak their own lines.
- **Mid-story rhetorical pivot** + **philosophical punchline** ("So ignorance never
  dies — it is only danced upon, for all time.").
- **Cliffhanger/loop ending:** end on the unanswered condition/question, or loop back
  to the hook image. Optional curtain close + next-episode tease (own branding only).

## Visual DNA
- **Puppets:** strict side profile, jointed limbs with visible pivot rivets, elongated
  almond eye, arched brow, long nose line, jewellery (sun earrings, necklaces, armlets),
  patterned garments (scale armour, dotted borders, floral dhoti/saree), hair in braid
  with pearl dots / matted locks / tall crown with sun medallion. Skin tones: warm
  leather browns/golds; ash-grey for Shiva, blue for Vishnu/Krishna. Thin dark outline,
  flat colour + soft inner glow, subtle leather grain.
- **Screen/stage:** warm amber backlight, radial glow behind focal point, vignette,
  floating dust motes. Scalloped temple arch + side pillars ONLY as light framing —
  hairline gold inset is the default; heavy borders are banned. Red theatre curtains
  for opening/closing reveals, diya row + audience silhouettes on curtain shots only.
- **Backgrounds (mood per beat):** dawn, day, heaven, night, forest (layered pine/
  banyan silhouettes), ocean (stylised waves), palace (arch, pillars, banners, lion
  throne), storm, fire (layered flame tongues), amber void for close-ups. Parallax
  layers: far silhouettes → mid architecture → puppet → foreground leaves/flames.
- **Props as heroes:** extreme close-ups of objects (sun medallion, earring, armour,
  water bowl, staff, kamandalu) fill the frame; sparkle glints on gold/gems.
- **Lighting:** single warm source, god-rays through arch/trees, rim glow on puppets,
  scenes darken/lighten with story mood (night blue, fire orange, dawn gold).
  Silhouette reveals: character first as shadow in doorway/sun, then lit detail.
- **Captions:** Cinzel (OFL), ALL CAPS, ~60 px, letter-spaced, bottom-third over soft
  dark gradient; karaoke: spoken white, current word cyan #A0F4E1, upcoming grey.
  Phrase chunks of 3–6 words, timed to voice.

## Animation & camera DNA
- **Camera never still:** slow push-in on every shot (1.00→1.06), punch-in on cuts,
  slow pans across wide scenes, tilt from prop close-up to face. Extreme close-up →
  pull-back reveals for gods/objects.
- **Transitions:** smooth crossfade/morph (0.16–0.3 s) between beats; object-match
  transitions (sun medallion → real sun; earring → armour). No hard flash cuts.
- **Puppet motion:** breathing, blinking, head turns, arm gestures on dialogue words,
  walk cycle with counter-swing, fly leg-kicks, pray sway, dance poses (Nataraja:
  raised leg, four arms, flame ring). Anticipation dip before leaps/throws, squash on
  landing, follow-through on hair/braid/tail/cape. Eased everything (GSAP principles).
- **Environment motion:** flickering flames/diyas, drifting clouds/dust, swaying
  garlands/leaves, rippling water, twinkling stars, birds crossing.
- **Timing:** visual change every ~1.5–2.5 s; gesture/impact frames land exactly on
  their spoken word; hold 0.4 s on punchline/reveal before curtain/loop.

## Tech
- Canvas renderer, draw(t) pure function of time, headless Chrome capture → ffmpeg
  H.264/AAC MP4. Three.js only for true-3D styles. Local TTS (Kokoro) + Whisper word
  timings, or user voiceover + Whisper alignment. Original synthesized theme music
  (tanpura/bansuri/veena/bells/tabla) — monetisation-safe; free-plan AI music is
  personal-use only, never in posted videos.
- Reference study (principles, respect licences): greensock/gsap-skills,
  lottiefiles/motion-design-skill, dylantarre/animation-principles,
  CloudAI-X/threejs-skills (MIT); remotion-dev/skills reference-only.

## Critique checklist (before delivery)
Border hairline? Background changed every beat? Any frozen puppet? Gestures on words?
Captions karaoke-synced? Hook in first 3 s? Punchline/cliffhanger landed? No copied
art/script/branding? Contact sheet inspected frame by frame?

## WORKFLOW v2 — restructured (Alfaaz, 2026-12-16) — THIS REPLACES ALL OLDER WORKFLOW NOTES
**Audio rule (hard): NO code-generated SFX sounds. Ever.** No whoosh/thud/sparkle/slide cues.
Audio = voice + theme music only, theme ducked under voice. (Cue system stays in code but
cue lists ship empty.)
**Commands:** "start" → ready check. "topics" → 10 paradox-hook ideas. Pick topic →
"script" → full plan below. Voice: mine (local TTS) or user's uploaded voiceover synced
by word timings. One video per request. Never upload without explicit confirmation.
**Generation order (show plan in this order unless Alfaaz says "just go"):**
1. Title — paradox/curiosity-gap promise.
2. Story — source-verified (text + chapter), variants noted, original retelling.
3. Script — hook → frame dialogue/short dramatic lines → describe-then-name reveal →
   quoted dialogue → pivot → philosophical punchline → cliffhanger/loop. ~2.6 words/s.
4. Frames — beat list, NEW background/frame every ~1.5-2.5 s on spoken words,
   wide → close-up → reaction/detail, explaining the story visually.
5. Characters — cast + palettes; build missing puppets/props as reusable kit code.
6. Actions — living animation (idle/walk/fly/talk/pray, breathing, blinking),
   gestures on words, anticipation/squash/follow-through, smooth crossfades,
   gentle camera push/pan. Clean hairline border, full-bleed, no heavy frame, no dais.
7. Captions — Cinzel ALL-CAPS karaoke (white/cyan/grey) over scene.
8. Music — theme only (our monetisation-safe theme default), ducked under voice. NO SFX.
9. QA + render — contact sheet, inspect every frame, critique vs spec, fix, render
   MP4 + cover + title/caption/hashtags.
**Prompting rule:** every generation request is processed through steps 1-9 above;
reference videos/repos are technique inspiration only — original art, script, branding.
## 13. V6 DETAILED MODELS UPGRADE (Alfaaz 2026-12-17: output not good enough)
Problem: characters not detailed, environment = simple flat background.
New standard: MODELLED scenes, never flat backdrop + puppet.
### Characters = detailed models
- Full anatomy: profile head with nose/lips/chin curve, almond eye + brow + ear,
  hair mass with strands/bun/crown tiers, neck, torso with chest curve, upper/
  forearm with elbow pivot rivet, hand with fingers, hip, thigh/shin, foot.
- Costume layers: dhoti/sari folds + border pattern, sash, armour scales,
  jewellery (necklace tiers, armlets, earrings, crown gems), weapon with detail.
- Surface: dotted/hatched Tholu pattern fills, rim light, drop shadow, translucency
  glow like backlit leather. Expression: brow/eye/mouth states.
- Scale: hero 55-75% frame height in close shots; crowd = smaller detailed variants.
### Environment = built set models (3+ depth layers, parallax)
- Foreground: pillars/arch edge, branches, diya row, rocks, grass tufts (blurred/dark).
- Midground stage: palace steps, temple gopuram tiers, forest trunks, river bank,
  battlefield chariots, cave mouth, ocean waves with foam — modelled shapes, not stripes.
- Background: sky gradient + sun/moon disc, mountains, palace skyline, clouds, stars.
- Props as models: throne, chariot+horses, boat, bow/arrow, conch, lotus, kalasha,
  tree with canopy+roots, elephant/peacock/serpent full bodies.
- Atmosphere: god-rays, dust motes, fireflies, mist bands, falling leaves/petals,
  flame/water motion. Lighting shifts per beat (dawn/noon/dusk/night/fire).
### Camera/composition
Parallax pan (fg faster than bg), push-in to prop/face detail, top-down map beat,
silhouette reveal in doorway/sun, object-match transition. New modelled set or
angle every 1.5-2.5s; never reuse same flat bg twice in a row.
### QA gate (reject render if)
Flat single-colour bg; puppet missing fingers/jewellery/folds; no fg layer;
no atmosphere motion; character <40% height in hero shot; static environment.

## Kit5 (2026-12-17) — 46 exports, kit5.js
Ravana, Kumbhakarna, rakshasa variants, Rahu, Ketu; Maa Kali, Lakshmi, Saraswati,
Durga, Parvati (sari/blouse/garlands/jewellery); sari/dhoti styles, gold jewellery,
hair/beard/moustache styles; baby Krishna/Ram, earth globe; all 10 Vishnu avatars;
Shani, Vayu; stars/mist, falling leaves, crow/birds, foreground grass, mist forest,
crocodile, mountains, cloud-tree-water, elements; king+singhasan, Shivlinga,
Ganesha, Kartikeya, Jagannath, detailed Hanuman. QA: mythic-v6-kit5-sheet.jpg.

### Kit4 cinematic (2026-12-17) — kit4.js, 54 exports
Birds flock/parrot/peacock/Garuda/crow/swan/owl; cinematic lighting vignette/
glow/bloom/god-rays/lamp pools/rim/chiaroscuro/colour grade; environment clouds
storm/monsoon/dawn/sunset/night/heaven/cosmic; timing skies sunrise..midnight;
environments rocky hills/forest/grassland/mahal inside/heaven/cosmic/palace/
flying chariot/riverbank/battlefield dawn; fight arrow/chakra/clash/shield/bow/
explosion/astra; movements hands/weapon swing/poseOffset/wind/gallop/trunk/tail;
parchmentMap glowing river + route dots; Hanuman stand/flying/kneeling/chest
Ram-Sita reveal/giant/Sanjeevani mountain. QA: mythic-v6-kit4-sheet.jpg (30 cells).

## COMPLETE LIBRARY MAP (2026-12-17) — kit + kit2 + kit3 + kit4 + kit5
225+ detailed components total. Import together:
`import * as K from './core/kit.js'`
`import * as K2 from './core/kit2.js'`
`import * as K3 from './core/kit3.js'`
`import * as K4 from './core/kit4.js'`
`import * as K5 from './core/kit5.js'`

### Kit2 detailed models (kit2.js, 64 components)
Sky shades + swaying grass field + ground shadows; layered sets: palace, temple
gopuram, forest, ocean, battlefield, cave, Himalaya; banyan/palm/pine trees,
fort + palace walls; throne, chariot + horses, boat, bow/arrow, conch, lotus,
kalasha, palm-leaf scripture, chakra, trishul, gada; god-rays, dust, fireflies,
mist, petals, rain, ice sparkle; rim/spot/fire/moon lighting, gold glint, flames,
ice crystals, water foam; mukut crown, necklace tiers, armlets, earrings, garland,
bangles; dhoti, sari, scale armour, tiger skin, royal robe; elephant, peacock,
Naga, lion, horse, monkey, cow, deer; detailed puppet (fingers/toes/expressions),
rishi, demon. QA: mythic-v6-kit2-sheet.jpg (26 cells).

### Kit3 buildings/deities (kit3.js, 61 components)
Sky shades, Surya disc, moon glow, aura light; long/contact shadows, silhouette;
realistic layered fire (embers, smoke, fire wall); palace, mandir + shikhara,
ashram, fort city, golden Lanka, Ayodhya, mandir interior; marigold garlands,
toran, lotus pond, flower clusters, blossom tree; gold murti + halo, diya + rows,
singhasan (lion armrests), temple bell; Ram bow/arrows/quiver, talwar, vajra,
spear, shield; Himalaya peaks, snow pines, rocks, peepal/mango; moving/blinking
eyes; Naga hood, Shesha, snake; Vishnu, Lakshmi, Brahma, Ram; detailed soldiers
+ formations; river, waterfall, ocean; snow/monsoon/spring/autumn/desert/
riverbank seasons; Nandi, Surya chariot. QA: mythic-v6-kit3-sheet.jpg (30 cells).

### New character / new scene rule (Alfaaz 2026-12-17)
If a script needs a character, scene, prop, animal, weapon, vehicle, season or
effect that is not in kit–kit5, do NOT reuse a wrong substitute and do NOT use a
flat background. Write NEW code first (character: anatomy, costume, ornaments,
palette, expressions, movements; scene: foreground + midground set + background +
atmosphere + lighting), add it to the library as a reusable component, QA it on a
contact sheet, then use it in the video. This rule is also in the Gemini master
prompt (GEMINI-MASTER-PROMPT.md).

---
## STYLE.md full
# Mythic Puppet: Indian mythology as shadow-puppet theatre, 9:16

Epic, warm, reverent. Stories from the Ramayana, Mahabharata, Bhagavatam and Puranas told as a
**Tholu Bommalata** leather shadow-puppet performance: translucent coloured puppets in profile against a
backlit amber screen, inside a temple arch with hanging oil lamps, elegant small Cinzel ALL-CAPS
karaoke captions, and a cut every 2-4 seconds.
Example to study and copy: `example/` = **HOW THE GANGA CAME TO EARTH** (41 s, 10 shots). Style sheet: `style-sheet.png`.

> **Originality note (do not break):** this is OUR OWN original take on the traditional, public-domain
> Tholu Bommalata folk art form and the general shadow-puppet mythology-short format. It is **not** Maya
> Effects' paid "Mythic Reel" kit, and nothing from that channel — no assets, scripts, shots, puppets or
> reference reels — may be downloaded, copied or recreated here. Every drawing is original code in
> `kit.js`; every script is an original retelling of a public-domain story, with sources in `script.json`.
> Take the *format* (puppet theatre + narration + timed captions), never another creator's work.

## 1. The look (rules from the sheet: do not break them)
- **One backlit screen, always.** Every shot is a puppet performance: warm amber radial glow (brightest
  behind the action), dark temple arch + pillars, perforated border dots, hanging oil lamps with flicker,
  a dark stage floor, and a lamp frieze under the captions so the lower third is never dead. Night beats
  use `dark: 0.35-0.5`, never a different background.
- **Palette (`MP` in kit.js):** ink `#2A1206` · cream `#FFE9BE` · amber `#E8930C` · gold `#F2B01E` ·
  crimson `#B51E2E` · teal `#0E7C7B` · river `#2FA8B8` / light `#9FE3E8` · skin `#C96F2E` ·
  Shiva blue-grey `#7E8FA6` · leaf `#3E7A2E`. Translucent fills (alpha ~0.95) with thick ink outlines and
  **punched-dot detailing** (cream/gold dots along borders, crowns, garments) — the leatherwork signature.
- **Puppets are always in profile**, ornate crown or hair, almond eye, jewellery, sash, patterned dhoti or
  skirt, articulated arms with joint rivets, and a visible control rod. They **bob and sway** like figures
  held on sticks (`bob` phase per puppet; never two puppets in sync). A soft offset shadow echo
  (`puppetShadow`) sells the screen — it must carry the SAME pose/arms as its puppet or stray limbs appear.
- **Colour means identity:** keep a character's skin/cloth/sash/crown identical in every shot (define a
  palette object per character in shots.js, like `KING` / `GODDESS` / `SHIVA`). Rivers are always teal;
  gold is divine light, lamps and jewellery; crimson is royalty, danger and lotus.
- Mood: epic and tender, never mocking. Treat deities and sacred stories with respect; no gore, no
  caricature. When a story has variants, pick the best-known telling and name the source.

## 2. Format
- **1080x1920, 30 fps, 30-45 s.** Lead silence 0.45 s, outro 0.9 s (in `script.json`).
- **Story shape:** wonder hook (the impossible image first: a river falling from heaven) → the human
  desire/prayer → the obstacle or warning → the divine turning point → the great visual set-piece
  (descent, battle, lifting, crossing) → the gentle resolution → the meaning in one line that loops to
  the hook ("she is a prayer, answered"). One line = one shot = one cut; a sentence usually spans 1-2 lines.
- **Narration:** a storyteller, not a lecturer: flowing sentences with connecting words, ~90-115 words.
  Kokoro `bm_george` (UK documentary) at speed ~1.05-1.12 is the house voice; `bm_fable` for a warmer
  storyteller feel, `af_heart` if a female narrator suits the story. Numbers spelled as said; Sanskrit
  names spelled for the voice first, captions second (check Whisper heard the name; respell if it mangles).
- Every fact/story beat is checked against the source text and listed in `script.json` "sources"
  (book + section, e.g. "Ramayana, Bala Kanda 42-44"). Original retelling only.

## 3. Captions (refined 2026-12-16, Alfaaz's direction)
Alfaaz rejected the big bold captions: this style uses **Cinzel** (the genre's font, OFL, in
`example/fonts/Cinzel.ttf`), **ALL CAPS**, small (**60 px** at 1080 wide, +3 px tracking), centred at
y 1440 over the dark stage floor, phrase-by-phrase. Karaoke colours: spoken words white `#FAFBFB`,
the word being spoken cyan `#A0F4E1`, upcoming words grey `#A3A09C`. Gentle fade, no pop.
`caps: "A RIVER FELL | FROM HEAVEN"` — `|` splits phrase cards (3-6 words each is fine now);
`*` markers are ignored for colour (timing drives it) but harmless to keep.
- Chunk first-words must match spoken words so timing lands on the word.
- Background music (2026-12-16): our own universal theme lives in `music/mythic-puppet-theme.wav`
  (90 s, tanpura/bansuri/veena/bells/tabla synthesized by `music/make_theme.py`, monetisation-safe)
  — default bed for published videos. Three Suno free-plan tracks (A divine, B epic, C temple
  morning) are in `music/suno/` for practice/inspiration only: free-plan = non-commercial, never
  in monetised videos. See `music/README.md`.

## 4. Engine map (`example/`)
Copied from Inside Out: `index.html`, `src/main.js`, `src/core/{lib,timing}.js` (captions.js is this style's own Cinzel karaoke version),
`tools/{capture.mjs,mix.py}`, fonts. The style lives in two files:
| file | gives you |
|---|---|
| `src/core/kit.js` | the puppet kit (below): `screen`, `lamp`, `puppet`, sets, river/waterfall |
| `src/shots.js` | **the per-video file**: character palettes + shot list (no sound cues — voice + theme only) |
| `script.json` | title, voice, speed, sources, lines `{text, caps}` |
Capture needs `CHROME=$HOME/workspace/.playwright-browsers/chromium_headless_shell-1193/chrome-linux/headless_shell`
on this VM (see SKILL.md section 0).

## 5. The component zoo (`kit.js`, `import * as K`)
**Stage** `K.screen(t, { glow:[x,y], dark, floorY, lamps })` — call first in every shot; put the glow
behind the hero. `K.lamp(x, y, t, s, chain)` hanging oil lamp (short `chain` for floor/frieze lamps).
**Puppet** `K.puppet({ x, y, s, flip, t, bob, skin, skinLight, cloth, cloth2, sash, crown, pose, armF, armB, legSwing, skirt, beard, trident, rod })`
- Origin = ground under the feet; ~800 px tall at `s:1` plus crown. Hero `s: 0.95-1.15`, supporting
  figures `s: 0.7-0.9`. Facing right; `flip: -1` faces left. Keep heads below y~180 and feet above y~1230.
- `crown: 'king' | 'goddess' | 'shiva' | 'brahma' | 'none'` — tiered mukut, goddess fan + lotus,
  Shiva's matted locks + crescent + serpent (+ third eye), Brahma = mukut + `beard: true`.
- `pose: 'stand' | 'pray' | 'sit' | 'kneel'` (`pray` is an arm setting, see below; sit = crossed legs +
  seated garment, for meditation/penance; kneel = supplicant).
- Arms are `[shoulder, elbow]` angles in radians from straight-down, rotating toward the facing side:
  prayer `[0.5, 2.85]` / far `[0.42, 2.95]` · blessing raised `[2.55, 0.35]` · warning/point `[1.4, 0.15]`
  · leading `[1.12, 0.28]` · dance raised `[2.5, 0.4]` with far arm back `[-0.8, 0.65]`. Interpolate with
  `lerp` + `eio(seg(...))` so gestures land on their word.
- `K.puppetShadow({...same options})` first, for the screen echo — **same pose and arms, always**.
**Sets & props** `K.sun(x,y,r,t)` · `K.moon(x,y,r)` · `K.mountain(x,baseY,w,h,color)` (snow cap) ·
`K.tree(x,baseY,s,t)` · `K.palace(x,baseY,s)` (silhouette, lit windows, flags) · `K.lotus(x,y,s,t)` ·
`K.conch(x,y,s,rot)` · `K.bow(x,y,s,rot)` (with arrow) · `K.sparkles(cx,cy,spread,t,n,rise)` (soul-flames,
divine light) · trident + damru via `trident: true` on a puppet.
**Monkey/vajra/cloud (added 2026-12-16 for Hanuman):** puppet options `monkey: true` (muzzle, big round ear, tuft), `tail: true` (curling tail), `tilt` (lean/fly rotation). `K.vajra(x,y,s,rot,t)` golden thunderbolt, `K.cloud(x,y,s,t)` puppet-stage cloud.
**Water** `K.river(pts, width, t, alpha)` — flowing ribbon along a centreline with sliding current dashes
(horizontal rivers, streams from hair, spirals into a bun). `K.waterfall(x, topY, botY, w, t)` — falling
column with streaks, droplets and foam. Keep widths modest (river 60-110, streams 16-30): a fat uniform
ribbon reads as a sausage; add intermediate points so it curves.
New story = new components in the same look (translucent fill, ink outline, punched dots), documented
here, checked full-size. Useful next builds: chariot, elephant, peacock, serpent (Naga), bow-and-arrow
shot, palace interior pillars, ocean waves, fire ring.

## 6. A shot
```js
const st = cut(5), whisper = Wd('whisper', 5) - st;
add({ id: 'S06', at: st, cam: [540, 720], note: 'river spirals into Shiva\'s hair bun',
  draw(lt, d, t) {
    K.screen(t, { glow: [500, 580] });
    K.mountain(520, 1215, 900, 400);
    const calm = eio(seg(lt, whisper - 0.3, whisper + 0.7));
    K.river([[860, 120], [745, 340], [640, 382], [498, 368]], lerp(92, 42, calm), t);
    K.puppetShadow({ ...SHIVA, ...PRAY, x: 455, y: 1175, s: 1.06, t, pose: 'sit' });
    K.puppet({ ...SHIVA, ...PRAY, x: 455, y: 1175, s: 1.06, t, pose: 'sit', bob: 3, trident: true });
  } });
```
Keep the hero and key action between y 200 and 1230 so captions (y 1250-1550) never cover them; the
stage floor and lamp frieze fill the rest by design.

**Audio:** voice + theme music only, theme ducked under voice. NO code-generated SFX
(whoosh/thud/sparkle/slide/etc.) — cue lists ship empty (Alfaaz, 2026-12-16).

## 7. QA pitfalls we've hit (check these first)
- **Shadow puppet with default arms** → stray dark limbs beside the hero. Pass the identical pose/arm
  options to `puppetShadow` as to `puppet`, every time.
- **Seated figure floating** above its crossed legs → the sit pose draws a seated garment connecting
  torso to legs; don't shrink it away, and check sit shots full-size.
- **River sausage** → a wide uniform ribbon on a straight path. Narrow it, add curve points, let width
  shrink as the water calms.
- **Prayer arms** → `[0.85, 1.65]` puts hands at waist height pointing forward; prayer needs the forearm
  folded back up: `[0.5, 2.85]`. Check hands actually meet at the chest.
- **Dead lower third** → if you move `floorY` or skip `screen()`, the caption zone floats on black.
  The frieze lamps need short chains or their chains cross the captions.
- **Sparkles invisible on amber** → they carry a halo now; still check soul/light beats full-size.
- **Crown side-flaps / cheek light covering the eye** → the almond eye is the puppet's soul; keep the
  face clear and check one full-size frame per character.
- Names the voice mangles (check `words.py` output: Whisper should hear every name) → respell in
  `text` ("Bhageeratha") while keeping caps readable.

## 8. Reference lessons + Alfaaz's decision (2026-12-16)
Alfaaz reviewed the free GrowithAST "Maya-Effect-AST" GitHub skill (a reverse-engineered copy-style
skill; no license file, requires the user's own recorded voice + storyboard approval) and chose:
**keep our Mythic Puppet style only** — do not install or run that repo's code. Lessons from its
measured style bible + NotebookLM analysis of the reference channel, to fold into future builds
(genre conventions only, never their art/scripts/branding):
- Darker shadow-box stage: heavy vignette, warm glow behind action, plain dark floor; pillars are
  our own temple framing, optional — a bare cloth backdrop reads closer to the genre.
- Captions: elegant small-caps serif (Cinzel, OFL) near the top, phrase-by-phrase, spoken word in
  cyan, as an alternative to the current bold yellow-word captions. Offer Alfaaz the choice per video.
- Hindi narration + English captions is the genre's winning formula; our Kokoro voices are English,
  so Hindi needs Alfaaz's own recording (words.py --audio) or a future Hindi voice.
- Longer stories work in this genre (60-100 s); visual change every ~2-3 s; camera always drifting.
- Red curtain close + follow line as outro; tanpura-style drone bed under narration.
- Story shape: paradox hook (no preamble) → dramatic short sentences + dialogue → mid-story
  rhetorical question → philosophical punchline → CTA. Sources: Ramayana / Mahabharata / Puranas,
  lesser-known episodes and symbolism over famous scenes.

## 9. Kit v2 — backgrounds, frames, assets (2026-12-16, Alfaaz: "too static, add new assets")
`K.screen(t, { bg, frame, glow, dark })`:
- **bg**: `amber` (classic) · `dawn` (pink-gold + birds + hill silhouettes) · `day` · `heaven`
  (cream clouds + sparkles) · `night` (indigo, stars, moon) · `forest` (green, tree line, fireflies)
  · `ocean` (teal waves) · `palace` (arched hall + marigold garland) · `storm` (purple, clouds, rain)
  · `fire` (ember glow + flames along floor). Change bg with the story beat — never one bg all video.
- **frame**: `temple` (arch+pillars) · `curtain` (red theatre curtains + valance, opening/closing)
  · `minimal` (thin gold border, sky/heaven shots) · `royal` (temple + garland + peacock fans).
- **New assets**: `stars birds fireflies rain lightning flames fireRing waves boat elephant`
  (with howdah) `peacock serpent` (Naga hood) `gopuram` (temple tower) `banyan garland rangoli`
  `rainbow comet diyaRow chariot`. Plus monkey/tail/tilt/vajra/cloud from the Hanuman build.
- Rule: every shot picks a bg+frame for its mood; opening/closing often `curtain`; grief/night
  beats `night`; divine sky `heaven`+`minimal`; blessing `palace`+`royal`.

## 10. Kit v3 — living puppets, full-bleed (2026-12-16, Alfaaz: "characters static, remove brown bottom")
Imported essential animation knowledge (MIT, read-only in ~/workspace/imports/): GSAP skills
(easing/timelines), LottieFiles motion-design (timing/choreography), Disney 12 principles
(anticipation, squash & stretch, follow-through, secondary action). HyperFrames/ffmpeg skills
not imported: our renderer already does HTML/canvas->MP4 + ffmpeg locally.
- **No brown dais by default**: `screen()` floor defaults to `'none'` — full-bleed scene to the
  bottom with a soft dark gradient + diya row; captions sit over the scene (y 1520). `floor:'stage'`
  restores the old dais/frieze only when a shot truly wants a stage.
- **Living puppets**: `anim: 'idle'|'walk'|'fly'|'talk'|'pray'` on every puppet — breathing,
  arm sway, walk cycle with counter-swing arms, fly leg-kicks, talk gestures, blinking eyes,
  tail wave. Never ship a frozen puppet; gestures still land on their word via arm interpolation.
- Helpers: `K.anticipate(u)` (dip before leap/throw), `K.settle(u)` (overshoot landing),
  `squash` option on puppets for impact/landing.
- **Visual beats rule (Alfaaz, 2026-12-16):** a NEW frame/background every ~1.5-2.5 s, not one
  shot per line. Each narration line gets 2-3 beats (wide -> close-up -> reaction/detail), each
  with its own bg/frame/camera explaining what is happening right then. Beats land on words
  (`Wd(...)`). A 40 s video = ~24-28 frames.

## 11. Kit v5 — clean frames + smooth motion (2026-12-16, Alfaaz: heavy border "disgusting")
- Default frame is now `'clean'`: hairline gold inset only. Temple/royal slimmed (translucent
  arch, 30px pillars), perforated dot borders removed, hanging lamps off unless `lamps:true`.
- Smooth transitions: 0.22 s crossfade between beats (no white flash), gentle camera punch.
- Graphics stay rich via bg gradients/backdrops/assets, NOT via heavy borders.

## 12. Reference-video analysis (2026-12-16, two Maya Effects shorts uploaded by Alfaaz)
Technique/format lessons only — never copy their art, scripts, shots, branding/end cards.
Full standalone skill: workspace/your_files/faceless-shorts/MYTHIC-PUPPET-SKILL.md
- Karna armour ep (166s) + Shiva Darukavana/Nataraja ep (177s), 1080x1920 30fps.
- Script DNA: paradox hook -> questioner/sage frame dialogue -> short present-tense
  sentences -> describe-then-name reveal -> quoted dialogue -> philosophical punchline
  -> cliffhanger question + curtain close.
- Visual: strict profile jointed puppets, pivot rivets, almond eye, sun-medallion
  jewellery, scale armour/dotted patterns, scalloped arch, layered forest/flames,
  prop extreme close-ups with glints, silhouette doorway/sun reveals, dust motes,
  god-rays, mood lighting shifts, diya row + audience silhouettes on curtain shots.
- Camera/motion: constant slow push/pan, punch-ins, crossfade/morph + object-match
  transitions (medallion->sun), environment always moving (flames, leaves, water).
- Apply within our clean-frame rule: hairline border default, arch/curtain as accents.

## WORKFLOW v2 — restructured (Alfaaz, 2026-12-16) — THIS REPLACES ALL OLDER WORKFLOW NOTES
**Audio rule (hard): NO code-generated SFX sounds. Ever.** No whoosh/thud/sparkle/slide cues.
Audio = voice + theme music only, theme ducked under voice. (Cue system stays in code but
cue lists ship empty.)
**Commands:** "start" → ready check. "topics" → 10 paradox-hook ideas. Pick topic →
"script" → full plan below. Voice: mine (local TTS) or user's uploaded voiceover synced
by word timings. One video per request. Never upload without explicit confirmation.
**Generation order (show plan in this order unless Alfaaz says "just go"):**
1. Title — paradox/curiosity-gap promise.
2. Story — source-verified (text + chapter), variants noted, original retelling.
3. Script — hook → frame dialogue/short dramatic lines → describe-then-name reveal →
   quoted dialogue → pivot → philosophical punchline → cliffhanger/loop. ~2.6 words/s.
4. Frames — beat list, NEW background/frame every ~1.5-2.5 s on spoken words,
   wide → close-up → reaction/detail, explaining the story visually.
5. Characters — cast + palettes; build missing puppets/props as reusable kit code.
6. Actions — living animation (idle/walk/fly/talk/pray, breathing, blinking),
   gestures on words, anticipation/squash/follow-through, smooth crossfades,
   gentle camera push/pan. Clean hairline border, full-bleed, no heavy frame, no dais.
7. Captions — Cinzel ALL-CAPS karaoke (white/cyan/grey) over scene.
8. Music — theme only (our monetisation-safe theme default), ducked under voice. NO SFX.
9. QA + render — contact sheet, inspect every frame, critique vs spec, fix, render
   MP4 + cover + title/caption/hashtags.
**Prompting rule:** every generation request is processed through steps 1-9 above;
reference videos/repos are technique inspiration only — original art, script, branding.

## 13. V6 DETAILED MODELS UPGRADE (Alfaaz 2026-12-17: output not good enough)
Problem: characters not detailed, environment = simple flat background.
New standard: MODELLED scenes, never flat backdrop + puppet.
### Characters = detailed models
- Full anatomy: profile head with nose/lips/chin curve, almond eye + brow + ear,
  hair mass with strands/bun/crown tiers, neck, torso with chest curve, upper/
  forearm with elbow pivot rivet, hand with fingers, hip, thigh/shin, foot.
- Costume layers: dhoti/sari folds + border pattern, sash, armour scales,
  jewellery (necklace tiers, armlets, earrings, crown gems), weapon with detail.
- Surface: dotted/hatched Tholu pattern fills, rim light, drop shadow, translucency
  glow like backlit leather. Expression: brow/eye/mouth states.
- Scale: hero 55-75% frame height in close shots; crowd = smaller detailed variants.
### Environment = built set models (3+ depth layers, parallax)
- Foreground: pillars/arch edge, branches, diya row, rocks, grass tufts (blurred/dark).
- Midground stage: palace steps, temple gopuram tiers, forest trunks, river bank,
  battlefield chariots, cave mouth, ocean waves with foam — modelled shapes, not stripes.
- Background: sky gradient + sun/moon disc, mountains, palace skyline, clouds, stars.
- Props as models: throne, chariot+horses, boat, bow/arrow, conch, lotus, kalasha,
  tree with canopy+roots, elephant/peacock/serpent full bodies.
- Atmosphere: god-rays, dust motes, fireflies, mist bands, falling leaves/petals,
  flame/water motion. Lighting shifts per beat (dawn/noon/dusk/night/fire).
### Camera/composition
Parallax pan (fg faster than bg), push-in to prop/face detail, top-down map beat,
silhouette reveal in doorway/sun, object-match transition. New modelled set or
angle every 1.5-2.5s; never reuse same flat bg twice in a row.
### QA gate (reject render if)
Flat single-colour bg; puppet missing fingers/jewellery/folds; no fg layer;
no atmosphere motion; character <40% height in hero shot; static environment.

### Kit2 implemented (2026-12-17) — example/src/core/kit2.js, 64 exports
sky2(dawn/day/dusk/night/storm), grassField, groundShadow; banyan, palmTree,
pineTree, fortWall, palaceWall, garland2; layered bgPalace/bgTemple(gopuram)/
bgForest/bgOcean/bgBattlefield/bgCave/bgHimalaya; throne, chariot(+horses),
boat2, bow2, conch2, lotus2, kalasha, scripture(palm-leaf), chakra, trishul,
gada; godRays, dustMotes, fireflies2, mist, petals, rain2, snowSparkle;
rimGlow, spotlight, fireGlow, moonlight; goldGlint, flames2, iceCrystals,
waterFoam; mukut, necklaces, armlet, earring, flowerGarland, bangles;
dhoti, sari, armour, tigerSkin, royalRobe; elephant2, peacock2, naga, lion2,
horse2, monkey2, cow2, deer2; detailedPuppet(dress/mood/arm opts), rishi, demon.
Import: `import * as K2 from './core/kit2.js'` alongside kit.js (unchanged).
QA sheet: workspace/your_files/faceless-shorts/mythic-v6-kit2-sheet.jpg (26 cells).

### Kit3 implemented (2026-12-17) — example/src/core/kit3.js, 61 exports
Import: `import * as K3 from './core/kit3.js'` alongside kit.js + kit2.js (unchanged).
Sky shades skyShades(dawn/day/dusk/night/storm/fire), suryaDisc, moonDisc, auraLight
(radial rays + halo rings); longShadow, contactShadow, silhouetteFigure;
realFire (layered flickering tongues, logs/coals, embers, smoke), fireWall;
buildings palaceComplex, mandirShikhara, ashramHut, fortCity, lankaGoldenCity,
ayodhyaSkyline, mandirInterior (sanctum/diya rows/bells); marigoldString,
toranGarland, lotusPond, flowerCluster(marigold/jasmine/hibiscus/lotus), blossomTree;
goldMurti (pedestal+halo), diyaLamp, diyaRow, singhasan (sun crest, lion armrests),
bell; weapons ramBow, arrow, quiver, talwar, vajra, spear, shield, weaponSet
(+ kit2 chakra/trishul/gada); himalayaPeaks, pineSnow, rocks, peepalTree, mangoTree;
almondEye/eyesPair (look left/centre/right + blink); nagaHood, sheshaCoil,
snakeSlither; vishnuFigure (blue, chakra/conch, Kaustubha), lakshmiFigure (sari,
lotus, falling gold coins), brahmaFigure (four-face suggestion, lotus seat,
kamandalu+scripture), ramFigure (bow+quiver); soldier (armour/helmet plume/shield,
spear-talwar-bow variants) + soldierFormation; riverFlow, waterfall, oceanWaves;
seasonSnow, seasonMonsoon, seasonSpring, seasonAutumn, desertScene, riverbankScene;
nandiBull (seated, bell collar, garland), suryaChariot (one wheel, horses, Aruna).
QA sheet: workspace/your_files/faceless-shorts/mythic-v6-kit3-sheet.jpg (30 cells).
Known limits: deity necks still slim, Surya horses partly cropped at cell edge,
Naga hood stylised oval — refine in first real video if Alfaaz wants.

## 14. New character/scene rule (Alfaaz 2026-12-17)
Script needs new character/scene/prop/animal/effect not in kit -> write new code
for it first as reusable component (design + movements / layered set + atmosphere),
QA sheet, add to library, then use. Never substitute wrong model or flat bg.
Applies to Gemini prompts too (GEMINI-MASTER-PROMPT.md updated).

### Kit5 implemented (2026-12-17) — example/src/core/kit5.js, 46 exports
Import: `import * as K5 from './core/kit5.js'`
Demons: ravana (10-head suggestion, armour), kumbhakarna (giant sleeping, Zzz),
rakshasa(style 0-3 horns/fangs/claws), rahu (eclipse), ketu (serpent tail).
Goddesses: maaKali (dark, skull garland, tongue, talwar/trishul), lakshmiDetailed
(sari+blouse, lotus, gold coins), saraswati (veena), durga (lion, weapons), parvati.
Dress/ornaments: sariStyles, dhotiStyles, goldJewellery, hairStyles
(topknot/long/beard+moustache/moustache).
Baby gods: babyKrishna (peacock feather, butter), babyRam; earthGlobe (Bhumi).
Dashavatara: avatarMatsya/Kurma/Varaha/Narasimha/Vamana/Parashurama/Ram/Krishna/
Buddha/Kalki + dashavatara grid. shaniDev (Saturn ring), vayuDev (wind swirls).
Nature: starsMist, fallingLeaves, crowBird, birdsVariants, foregroundGrass
(cinematic framing), mistForest, crocodile, mountainsScene, cloudTreeWater,
elementsIcons (fire/water/earth/air/ether).
Kings/gods: kingFigure (singhasan+sceptre), shivlinga (tripundra, diya row),
ganesha, kartikeya (peacock+vel), jagannath, hanumanDetailed (gada, tail, dhoti).
QA sheet: workspace/your_files/faceless-shorts/mythic-v6-kit5-sheet.jpg (36 cells).

### Kit4 cinematic implemented (2026-12-17) — example/src/core/kit4.js, 54 exports
Import: `import * as K4 from './core/kit4.js'` alongside kit/kit2/kit3 (unchanged).
All animated functions take t (seconds).
Birds (wing flap/glide): birdFlock (V formation), parrot, peacockFlight,
garudaSilhouette, crow, swan, owl (blink + look).
Cinematic lighting: vignette, lightGlow, bloomHalo, godRayShafts, lampGlowPool,
rimLightArc, chiaroscuro, colourGrade(dawn/dusk/night/noon/storm/fire/heaven).
Clouds per environment (drift): cloudPuff, cloudsEnv(storm/monsoon/dawn/sunset/
night/heaven/cosmic; rain/sparkle/stars included).
Timing skies: timingSky(sunrise/morning/noon/evening/sunset/dusk/night/midnight)
with sun/moon position + stars + matching clouds.
Environments: envRockyHills, envForest, envGrassland, envMahalInside (dark hall,
teal throne, gold pillars, lamp pools, dust, chiaroscuro), envHeaven (Indralok),
envCosmic (universe/multiverse planets+nebula), envPalaceExterior,
envFlyingChariotSky, envRiverbank, envBattlefieldDawn.
Fight moments: arrowFlight (trail), chakraThrow (spin), swordClashSpark,
shieldBlock, bowDrawPose, bowReleasePose, explosionBurst, divineAstraGlow.
Movements: handBlessing, handPointing, handHolding, weaponSwingArc,
poseOffset(walk/run/fly/bow/kneel/idle -> x/y/rot/leg/arm), windCloth, windHair,
windLeaves, animalGallopLegs, trunkSway, tailWave.
Map beat: parchmentMap (land, mountains, forests, glowing river, animated route
dots, compass rose).
Hanuman detailed: hanuman (crown mukut, garland, gada, tail curve, tilak, blink),
hanumanFlying (fist forward, wind cloth), hanumanKneeling (palms joined devotee),
hanumanChestReveal (Ram-Sita in chest glow), hanumanGiant (aura + vignette),
hanumanMountain (Sanjeevani mountain with glowing herbs on palm).
QA sheet: workspace/your_files/faceless-shorts/mythic-v6-kit4-sheet.jpg (30 cells).
Known limits: hands read small at sheet scale, palace exterior flat-ish,
chariot horses partly cropped in flying scene — refine in first real video.

---
## APPENDIX: FULL COMPONENT CODE (kit.js + kit2 + kit3 + kit4 + kit5)

### kit.js
```js
// Mythic Puppet kit — ORIGINAL code-drawn Tholu Bommalata-inspired shadow-puppet components.
// Translucent coloured-leather look: warm backlit screen, dark ink outlines, punched-dot detailing,
// profile puppets with articulated arms that bob/sway like figures held on sticks.
// Nothing here is copied from any channel or paid kit; every shape is drawn from scratch below.
import { ctx, W, H, clamp, lerp, seg, eo, eio, eob, rnd, TAU } from './lib.js';

export const MP = {
  ink: '#2A1206', inkSoft: '#4A2410', cream: '#FFE9BE', parchment: '#F6C877',
  amber: '#E8930C', amberDeep: '#B85C08', gold: '#F2B01E', goldLight: '#FFD968',
  crimson: '#B51E2E', crimsonDeep: '#7E1220', teal: '#0E7C7B', tealDeep: '#0A4F57',
  river: '#2FA8B8', riverLight: '#9FE3E8', skin: '#C96F2E', skinLight: '#E59A4E',
  shivaSkin: '#7E8FA6', shivaLight: '#A9BCD2', leaf: '#3E7A2E', earth: '#6B3A14',
};

// ---------- small helpers ----------
function path(pts, close = true) {
  ctx.beginPath(); ctx.moveTo(pts[0][0], pts[0][1]);
  for (let i = 1; i < pts.length; i++) ctx.lineTo(pts[i][0], pts[i][1]);
  if (close) ctx.closePath();
}
function shape(pts, fill, strokeW = 7, alpha = 1) {
  ctx.save(); ctx.globalAlpha = alpha; path(pts);
  ctx.fillStyle = fill; ctx.fill();
  if (strokeW) { ctx.strokeStyle = MP.ink; ctx.lineWidth = strokeW; ctx.lineJoin = 'round'; ctx.stroke(); }
  ctx.restore();
}
function curve(pts, fill, strokeW = 7, alpha = 1) { // smooth closed spline through the given points
  const P = pts.length > 2 && pts[0][0] === pts[pts.length - 1][0] && pts[0][1] === pts[pts.length - 1][1] ? pts.slice(0, -1) : pts;
  ctx.save(); ctx.globalAlpha = alpha; ctx.beginPath();
  const mid = (a, b) => [(a[0] + b[0]) / 2, (a[1] + b[1]) / 2];
  let m = mid(P[P.length - 1], P[0]); ctx.moveTo(m[0], m[1]);
  for (let i = 0; i < P.length; i++) { const n = mid(P[i], P[(i + 1) % P.length]); ctx.quadraticCurveTo(P[i][0], P[i][1], n[0], n[1]); }
  ctx.closePath(); ctx.fillStyle = fill; ctx.fill();
  if (strokeW) { ctx.strokeStyle = MP.ink; ctx.lineWidth = strokeW; ctx.lineJoin = 'round'; ctx.stroke(); }
  ctx.restore();
}
function disc(x, y, r, fill, strokeW = 0, alpha = 1) {
  ctx.save(); ctx.globalAlpha = alpha; ctx.beginPath(); ctx.arc(x, y, r, 0, TAU);
  ctx.fillStyle = fill; ctx.fill();
  if (strokeW) { ctx.strokeStyle = MP.ink; ctx.lineWidth = strokeW; ctx.stroke(); }
  ctx.restore();
}
function ell2(x, y, rx, ry, fill, rot = 0, strokeW = 0, alpha = 1) {
  ctx.save(); ctx.globalAlpha = alpha; ctx.beginPath(); ctx.ellipse(x, y, rx, ry, rot, 0, TAU);
  ctx.fillStyle = fill; ctx.fill();
  if (strokeW) { ctx.strokeStyle = MP.ink; ctx.lineWidth = strokeW; ctx.stroke(); }
  ctx.restore();
}
function seg2(x1, y1, x2, y2, w, color, alpha = 1) {
  ctx.save(); ctx.globalAlpha = alpha; ctx.beginPath(); ctx.moveTo(x1, y1); ctx.lineTo(x2, y2);
  ctx.strokeStyle = color; ctx.lineWidth = w; ctx.lineCap = 'round'; ctx.stroke(); ctx.restore();
}
/** punched-dot detailing along a straight run — the leatherwork signature */
function punch(x1, y1, x2, y2, n, r = 5, color = MP.cream, alpha = 0.9) {
  for (let i = 0; i < n; i++) { const u = n === 1 ? 0.5 : i / (n - 1); disc(lerp(x1, x2, u), lerp(y1, y2, u), r, color, 0, alpha); }
}
function punchArc(cx, cy, rad, a0, a1, n, r = 5, color = MP.cream, alpha = 0.9) {
  for (let i = 0; i < n; i++) { const a = lerp(a0, a1, n === 1 ? 0.5 : i / (n - 1)); disc(cx + Math.cos(a) * rad, cy + Math.sin(a) * rad, r, color, 0, alpha); }
}

// ---------- the backlit screen ----------
/** Warm amber glow, vignette, perforated border, temple arch + pillars, hanging oil lamps, stage floor.
 *  opts: { t, glow:[x,y], dark:0..1 (night), floorY, lamps:true } */
export const BGS = {
  amber:  ['#FFD98A', '#F0A83E', '#7A3E0A'], dawn:   ['#FFE3B3', '#F7A95C', '#8A3B4E'],
  day:    ['#FFF3C4', '#F5C65B', '#B86A16'], heaven: ['#FFF8E1', '#F2D38A', '#C98A3A'],
  night:  ['#C9D4FF', '#3A4470', '#141A33'], forest: ['#D8F0B0', '#6FA84E', '#1E4A2A'],
  ocean:  ['#BFEFFF', '#2E8FA8', '#0A3A52'], palace: ['#FFD9A0', '#C95A2E', '#5E1A1A'],
  storm:  ['#C9C4D8', '#6A6488', '#2A2438'], fire:   ['#FFD98A', '#E86A1E', '#6E1A08'],
};
export function screen(t = 0, o = {}) {
  const dark = o.dark ?? 0, floorY = o.floorY ?? 1210;
  const [gx, gy] = o.glow || [540, 640];
  const bg = BGS[o.bg] || BGS.amber, frame = o.frame || 'clean';
  ctx.fillStyle = bg[2]; ctx.fillRect(-320, -320, W + 640, H + 640);
  let g = ctx.createRadialGradient(gx, gy, 60, gx, gy, 1150);
  g.addColorStop(0, dark > 0.5 ? bg[1] : bg[0]);
  g.addColorStop(0.45, bg[1]);
  g.addColorStop(1, bg[2]);
  ctx.fillStyle = g; ctx.fillRect(-320, -320, W + 640, H + 640);
  backdrop(o.bg, t, floorY);
  // faint leather grain blotches (deterministic)
  for (let i = 0; i < 26; i++) {
    const x = rnd(i * 3 + 1) * W, y = rnd(i * 3 + 2) * 1250, r = 60 + rnd(i * 3 + 3) * 150;
    ell2(x, y, r, r * 0.55, i % 2 ? '#FFDF9E' : '#B86A16', rnd(i) * 3, 0, 0.07);
  }
  const sil = '#38190A';
  if (frame === 'curtain') { curtains(t, floorY); }
  else if (frame === 'minimal' || frame === 'clean') {
    // clean frame: one hairline gold inset + tiny corner diyas, nothing heavy
    ctx.save(); ctx.strokeStyle = MP.gold; ctx.globalAlpha = 0.5; ctx.lineWidth = 3;
    ctx.strokeRect(34, 34, W - 68, H - 68);
    ctx.globalAlpha = 0.28; ctx.lineWidth = 1.5; ctx.strokeRect(46, 46, W - 92, H - 92); ctx.restore();
  } else { // temple / royal
  // temple arch: scalloped top band + side pillars (dark silhouettes against the glow)
  shape([[-40, -40], [W + 40, -40], [W + 40, 54], [880, 96], [700, 58], [540, 104], [380, 58], [200, 96], [-40, 54]], sil, 0, 0.55);
  for (let i = 0; i < 9; i++) { const x = 90 + i * 112; disc(x, 66 + Math.sin(i / 8 * Math.PI) * 20, 7, MP.gold, 0, 0.7); }
  for (const sd of [-1, 1]) {
    const px = sd < 0 ? 18 : W - 18, inw = sd * -1;
    shape([[px, 60], [px + inw * 30, 60], [px + inw * 30, floorY + 30], [px, floorY + 30]], sil, 0, 0.5);
    shape([[px - inw * 2, 120], [px + inw * 40, 120], [px + inw * 34, 160], [px + inw * 2, 160]], sil, 0, 0.5); // capital
    
    punch(px + inw * 15, 220, px + inw * 15, floorY - 110, 14, 3.5, MP.gold, 0.45);
  }
  if (frame === 'royal') { garland(140, 210, W - 140, 210, t); peacockFan(120, 300, -1); peacockFan(W - 120, 300, 1); }
  }
  // perforated border just inside the frame
  // hanging oil lamps
  if (o.lamps === true) { lamp(120, 250, t, 0.9); lamp(W - 120, 250, t + 2.1, 0.9); }
  // floor: 'none' (default, full-bleed scene like the reference genre) or 'stage' (brown dais + frieze)
  if ((o.floor || 'none') !== 'stage') {
    const gg = ctx.createLinearGradient(0, floorY - 60, 0, H);
    gg.addColorStop(0, 'rgba(30,14,4,0)'); gg.addColorStop(1, 'rgba(30,14,4,0.72)');
    ctx.fillStyle = gg; ctx.fillRect(-40, floorY - 60, W + 80, H - floorY + 100);
    // vignette only, then return — no dais, no frieze, no bottom lamp row
    g = ctx.createRadialGradient(540, 900, 560, 540, 900, 1300);
    g.addColorStop(0, 'rgba(30,12,2,0)'); g.addColorStop(1, 'rgba(30,12,2,0.5)');
    ctx.fillStyle = g; ctx.fillRect(-320, -320, W + 640, H + 640);
    if (o.diyas !== false) diyaRow(1785, t, 7);
    return;
  }
  shape([[-40, floorY], [W + 40, floorY], [W + 40, H + 40], [-40, H + 40]], '#2E1507', 0, 0.97);
  punch(80, floorY + 26, W - 80, floorY + 26, 24, 5, MP.gold, 0.5);
  // bottom frieze: scalloped arches + a row of lamps under the captions
  for (let i = 0; i < 7; i++) { const x = 95 + i * 148;
    ctx.save(); ctx.beginPath(); ctx.arc(x, 1690, 62, Math.PI, 0); ctx.strokeStyle = MP.gold; ctx.globalAlpha = 0.5; ctx.lineWidth = 7; ctx.stroke(); ctx.restore();
    disc(x, 1690, 8, MP.gold, 0, 0.6); }
  punch(70, 1620, W - 70, 1620, 26, 5, MP.gold, 0.45);
  lamp(180, 1810, t + 0.7, 1.15, 55); lamp(540, 1835, t + 2.9, 1.3, 55); lamp(W - 180, 1810, t + 4.6, 1.15, 55);
  // vignette
  g = ctx.createRadialGradient(540, 820, 520, 540, 820, 1250);
  g.addColorStop(0, 'rgba(30,12,2,0)'); g.addColorStop(1, 'rgba(30,12,2,0.55)');
  ctx.fillStyle = g; ctx.fillRect(-320, -320, W + 640, H + 640);
}

/** hanging brass oil lamp with a flickering flame; chain goes up off-frame */
export function lamp(x, y, t = 0, s = 1, chain = 340) {
  const sway = Math.sin(t * 1.6 + x) * 6;
  ctx.save(); ctx.translate(x + sway, y); ctx.scale(s, s);
  seg2(0, -chain, 0, -26, 5, MP.inkSoft, 0.9);
  for (let i = 0; i < Math.floor(chain / 46); i++) disc(0, -chain + 20 + i * 44, 6, MP.gold, 0, 0.8);
  // glow
  const fl = 0.85 + Math.sin(t * 11 + x * 0.1) * 0.1 + Math.sin(t * 23 + x) * 0.05;
  let g = ctx.createRadialGradient(0, -6, 4, 0, -6, 130 * fl);
  g.addColorStop(0, 'rgba(255,214,110,0.85)'); g.addColorStop(1, 'rgba(255,160,40,0)');
  ctx.fillStyle = g; ctx.beginPath(); ctx.arc(0, -6, 130 * fl, 0, TAU); ctx.fill();
  // bowl
  curve([[-52, 0], [-40, 34], [40, 34], [52, 0], [26, -12], [-26, -12], [-52, 0]], MP.amberDeep, 6);
  ell2(0, -4, 40, 9, MP.goldLight, 0, 4);
  // flame (teardrop, leaning with the sway)
  const lean = Math.sin(t * 7 + x) * 5;
  curve([[0, -8], [-13, -30], [-6, -52 * fl], [lean, -74 * fl], [9, -50 * fl], [13, -28], [0, -8]], '#FFB52E', 0, 0.95);
  curve([[0, -10], [-6, -26], [-2, -40 * fl], [lean * 0.7, -52 * fl], [5, -38 * fl], [6, -24], [0, -10]], '#FFE9A8', 0, 0.95);
  ctx.restore();
}

// ---------- sky & sets ----------
export function sun(x, y, r = 78, t = 0) {
  const g = ctx.createRadialGradient(x, y, r * 0.3, x, y, r * 2.4);
  g.addColorStop(0, 'rgba(255,220,130,0.9)'); g.addColorStop(1, 'rgba(255,170,50,0)');
  ctx.fillStyle = g; ctx.beginPath(); ctx.arc(x, y, r * 2.4, 0, TAU); ctx.fill();
  for (let i = 0; i < 12; i++) { const a = i / 12 * TAU + t * 0.05; seg2(x + Math.cos(a) * r * 1.18, y + Math.sin(a) * r * 1.18, x + Math.cos(a) * r * 1.5, y + Math.sin(a) * r * 1.5, 9, MP.amber, 0.9); }
  disc(x, y, r, MP.goldLight, 7); disc(x, y, r * 0.78, MP.gold, 0);
  punchArc(x, y, r * 0.6, 0, TAU, 16, 5, MP.cream, 0.8);
}
export function moon(x, y, r = 62) {
  const g = ctx.createRadialGradient(x, y, r * 0.3, x, y, r * 2.2);
  g.addColorStop(0, 'rgba(255,240,200,0.55)'); g.addColorStop(1, 'rgba(255,230,180,0)');
  ctx.fillStyle = g; ctx.beginPath(); ctx.arc(x, y, r * 2.2, 0, TAU); ctx.fill();
  // crescent as a single cut-leather path (outer limb + inner bite), no compositing tricks
  ctx.save(); ctx.beginPath();
  ctx.arc(x, y, r, Math.PI * 0.42, Math.PI * 1.62, false);
  ctx.quadraticCurveTo(x + r * 0.55, y - r * 0.1, x + Math.cos(Math.PI * 0.42) * r, y + Math.sin(Math.PI * 0.42) * r);
  ctx.closePath(); ctx.fillStyle = MP.cream; ctx.fill();
  ctx.strokeStyle = MP.ink; ctx.lineWidth = 6; ctx.lineJoin = 'round'; ctx.stroke(); ctx.restore();
  disc(x - r * 0.42, y - r * 0.3, r * 0.09, MP.amber, 0, 0.8);
}
export function mountain(x, baseY, w = 760, h = 520, color = MP.tealDeep) {
  shape([[x - w / 2, baseY], [x - w * 0.3, baseY - h * 0.55], [x - w * 0.12, baseY - h * 0.72], [x, baseY - h],
    [x + w * 0.16, baseY - h * 0.68], [x + w * 0.34, baseY - h * 0.5], [x + w / 2, baseY]], color, 8, 0.94);
  // snow cap + punched contour lines
  shape([[x - w * 0.1, baseY - h * 0.8], [x, baseY - h], [x + w * 0.11, baseY - h * 0.78], [x + w * 0.04, baseY - h * 0.7], [x - w * 0.03, baseY - h * 0.76]], MP.cream, 6, 0.95);
  punch(x - w * 0.34, baseY - h * 0.42, x - w * 0.06, baseY - h * 0.66, 7, 5, MP.cream, 0.55);
  punch(x + w * 0.08, baseY - h * 0.6, x + w * 0.36, baseY - h * 0.38, 7, 5, MP.cream, 0.55);
}
export function tree(x, baseY, s = 1, t = 0) {
  ctx.save(); ctx.translate(x, baseY); ctx.scale(s, s);
  curve([[-16, 0], [-10, -120], [-26, -210], [-60, -260], [-30, -250], [-4, -190], [6, -120], [16, 0], [6, 6], [-6, 6], [-16, 0]], MP.earth, 6);
  const sway = Math.sin(t * 1.3 + x) * 5;
  for (const [cx, cy, r] of [[-70, -300, 86], [30, -350, 104], [105, -285, 76], [-5, -255, 82]]) {
    disc(cx + sway, cy, r, MP.leaf, 7, 0.92);
    punchArc(cx + sway, cy, r * 0.68, 0, TAU, 12, 5, MP.cream, 0.5);
  }
  for (let i = 0; i < 9; i++) disc(-90 + rnd(i + x) * 200 + sway, -380 + rnd(i * 7 + x) * 150, 9, MP.crimson, 3, 0.95);
  ctx.restore();
}
export function palace(x, baseY, s = 1) {
  ctx.save(); ctx.translate(x, baseY); ctx.scale(s, s);
  const sil = '#4A2410';
  shape([[-190, 0], [-190, -190], [190, -190], [190, 0]], sil, 0, 0.92);
  for (const [tx, th, tw] of [[-140, 330, 92], [0, 430, 116], [140, 330, 92]]) {
    shape([[tx - tw / 2, -180], [tx - tw / 2, -th], [tx + tw / 2, -th], [tx + tw / 2, -180]], sil, 0, 0.92);
    curve([[tx - tw * 0.62, -th], [tx - tw * 0.4, -th - 95], [tx, -th - 130], [tx, -th - 130], [tx + tw * 0.4, -th - 95], [tx + tw * 0.62, -th], [tx - tw * 0.62, -th]], sil, 0, 0.92);
    seg2(tx, -th - 128, tx, -th - 168, 6, MP.gold); disc(tx, -th - 176, 10, MP.gold, 3);
    shape([[tx, -th - 168], [tx + 52, -th - 152], [tx, -th - 134]], MP.crimson, 4, 0.95);
  }
  for (let i = 0; i < 5; i++) { const wx = -140 + i * 70; curve([[wx - 17, -40], [wx - 17, -105], [wx, -128], [wx, -128], [wx + 17, -105], [wx + 17, -40], [wx - 17, -40]], MP.goldLight, 0, 0.9); }
  ctx.restore();
}
export function lotus(x, y, s = 1, t = 0) {
  ctx.save(); ctx.translate(x, y + Math.sin(t * 1.8 + x) * 4); ctx.scale(s, s);
  for (const [a, len, col] of [[-0.85, 74, MP.crimson], [-0.42, 92, '#D6455A'], [0, 104, '#E86A7E'], [0.42, 92, '#D6455A'], [0.85, 74, MP.crimson]]) {
    ctx.save(); ctx.rotate(a);
    curve([[0, 0], [-24, -len * 0.55], [-12, -len], [0, -len - 14], [12, -len], [24, -len * 0.55], [0, 0]], col, 6, 0.95);
    ctx.restore();
  }
  disc(0, -16, 15, MP.gold, 4); punchArc(0, -16, 9, 0, TAU, 6, 3, MP.cream, 0.9);
  ctx.restore();
}
export function conch(x, y, s = 1, rot = 0) {
  ctx.save(); ctx.translate(x, y); ctx.rotate(rot); ctx.scale(s, s);
  curve([[-58, 26], [-66, -26], [-16, -52], [34, -44], [72, -16], [76, 8], [40, 34], [-14, 44], [-58, 26]], MP.cream, 7, 0.97);
  for (let i = 0; i < 4; i++) { ctx.save(); ctx.beginPath(); ctx.arc(-6 + i * 4, -2, 34 - i * 8, -1.2, 1.5); ctx.strokeStyle = MP.amber; ctx.lineWidth = 7; ctx.stroke(); ctx.restore(); }
  punch(-44, 22, 52, 18, 7, 4, MP.crimson, 0.8);
  ctx.restore();
}
export function bow(x, y, s = 1, rot = 0) {
  ctx.save(); ctx.translate(x, y); ctx.rotate(rot); ctx.scale(s, s);
  ctx.save(); ctx.beginPath(); ctx.arc(0, 0, 150, -1.15, 1.15); ctx.strokeStyle = MP.ink; ctx.lineWidth = 20; ctx.stroke();
  ctx.beginPath(); ctx.arc(0, 0, 150, -1.15, 1.15); ctx.strokeStyle = MP.amberDeep; ctx.lineWidth = 12; ctx.stroke(); ctx.restore();
  const ex = Math.cos(1.15) * 150, ey = Math.sin(1.15) * 150;
  seg2(ex, -ey, ex, ey, 4, MP.cream, 0.95);
  seg2(ex, 0, ex + 130, 0, 7, MP.earth); shape([[ex + 130, 0], [ex + 96, -13], [ex + 96, 13]], MP.gold, 4);
  ctx.restore();
}

/** flowing river ribbon along a wavy path; phase animates the current. pts = [[x,y],...] centreline */
export function river(pts, width = 90, t = 0, alpha = 0.92) {
  const draw = (w, color, a) => {
    ctx.save(); ctx.globalAlpha = a; ctx.beginPath();
    pts.forEach(([x, y], i) => { const yy = y + Math.sin(t * 2.2 + i * 1.4) * 7; i ? ctx.lineTo(x, yy) : ctx.moveTo(x, yy); });
    ctx.strokeStyle = color; ctx.lineWidth = w; ctx.lineCap = 'round'; ctx.lineJoin = 'round'; ctx.stroke(); ctx.restore();
  };
  draw(width + 16, MP.ink, alpha); draw(width, MP.teal, alpha); draw(width * 0.62, MP.river, alpha);
  // white current dashes sliding along the centreline
  ctx.save(); ctx.globalAlpha = alpha * 0.95;
  for (let i = 0; i < pts.length - 1; i++) {
    const [x1, y1] = pts[i], [x2, y2] = pts[i + 1], len = Math.hypot(x2 - x1, y2 - y1), n = Math.max(1, Math.floor(len / 130));
    for (let j = 0; j < n; j++) {
      const u = ((j + ((t * 0.55 + i * 0.37) % 1)) / n) % 1;
      const x = lerp(x1, x2, u), y = lerp(y1, y2, u) + Math.sin(t * 2.2 + i * 1.4) * 7;
      const an = Math.atan2(y2 - y1, x2 - x1);
      seg2(x - Math.cos(an) * 26, y - Math.sin(an) * 26, x + Math.cos(an) * 26, y + Math.sin(an) * 26, 9, MP.riverLight, 0.9);
    }
  }
  ctx.restore();
}
/** vertical falling-water column with droplets; top→bottom, width tapers */
export function waterfall(x, topY, botY, w = 150, t = 0, alpha = 0.94) {
  const pts = []; for (let i = 0; i <= 6; i++) pts.push([x + Math.sin(t * 3 + i * 1.7) * 16, lerp(topY, botY, i / 6)]);
  river(pts, w, t * 1.6, alpha);
  for (let i = 0; i < 22; i++) {
    const u = (rnd(i * 5) + t * (0.5 + rnd(i) * 0.5)) % 1;
    disc(x + (rnd(i * 9) - 0.5) * w * 1.7, lerp(topY, botY, u), 5 + rnd(i * 3) * 8, MP.riverLight, 0, alpha * (1 - u * 0.4));
  }
  // white current streaks racing down inside the column
  for (let i = 0; i < 13; i++) {
    const xoff = (rnd(i * 13) - 0.5) * w * 0.95, u = (rnd(i * 7) + t * (0.9 + rnd(i) * 0.6)) % 1;
    const y1 = lerp(topY, botY, u), y2 = Math.min(botY, y1 + 130 + rnd(i * 3) * 120);
    seg2(x + xoff + Math.sin(t * 3 + i) * 8, y1, x + xoff, y2, 11, MP.riverLight, alpha * 0.9);
  }
  // foam where it lands
  for (let i = 0; i < 8; i++) ell2(x + (i - 3.5) * w * 0.24, botY + 8 + Math.sin(t * 6 + i * 2) * 6, w * 0.2, 20, MP.cream, 0, 0, alpha * 0.85);
}
/** rising soul-flames / sparkles */
export function sparkles(cx, cy, spread, t, n = 14, rise = 340) {
  for (let i = 0; i < n; i++) {
    const u = (rnd(i * 11) + t * 0.14 * (0.7 + rnd(i))) % 1;
    const x = cx + (rnd(i * 7) - 0.5) * spread + Math.sin(t * 2 + i * 2.4) * 22, y = cy - u * rise;
    const a = Math.sin(u * Math.PI);
    disc(x, y, 16 + rnd(i * 3) * 10, MP.amber, 0, a * 0.35); disc(x, y, 9 + rnd(i * 3) * 8, MP.goldLight, 0, a * 0.98);
    disc(x, y, 4.5, '#FFF6DC', 0, a);
  }
}

// ---------- the puppet ----------
/**
 * Articulated profile puppet. Origin = ground under the feet; ~800px tall at s:1, facing right (flip:-1 faces left).
 * o: { x, y, s, flip, t, bob (phase), skin, skinLight, cloth, cloth2, sash,
 *      crown: 'king'|'goddess'|'shiva'|'brahma'|'none', pose:'stand'|'pray'|'sit'|'kneel',
 *      armF:[shoulder,elbow] angles rad (0=down, + = forward/up), armB:[...], legSwing, beard, trident, rod }
 * Angles are measured from straight-down, rotating toward the facing direction.
 */
export function puppet(o = {}) {
  const s = o.s ?? 1, flip = o.flip ?? 1, t = o.t ?? 0;
  const bob = Math.sin(t * 2.1 + (o.bob ?? 0)) * 9;
  const sway = Math.sin(t * 1.4 + (o.bob ?? 0)) * 0.022;
  const skin = o.skin || MP.skin, skinL = o.skinLight || MP.skinLight;
  const cloth = o.cloth || MP.crimson, cloth2 = o.cloth2 || MP.amber, sash = o.sash || MP.teal;
  const pose = o.pose || 'stand';
  // living motion (Disney principles): idle breathing/sway, walk cycle, fly kicks, talk gestures
  const anim = o.anim || 'idle', ph = t * (anim === 'walk' ? 7.5 : anim === 'fly' ? 5.5 : 2.2) + (o.bob ?? 0) * 1.7;
  const breathe = 1 + Math.sin(t * 2.0 + (o.bob ?? 0)) * 0.012;
  let armF = o.armF || [0.55, 0.7], armB = o.armB || [0.25, 0.5], legSwing = o.legSwing ?? 0, bobY = bob;
  if (anim === 'idle') { armF = [armF[0] + Math.sin(ph) * 0.07, armF[1] + Math.sin(ph * 0.9) * 0.06];
    armB = [armB[0] + Math.sin(ph + 1.4) * 0.06, armB[1] + Math.cos(ph) * 0.05]; }
  if (anim === 'walk') { legSwing = Math.sin(ph) * 0.85; bobY = Math.abs(Math.sin(ph)) * -14;
    armF = [armF[0] + Math.sin(ph) * 0.38, armF[1] + 0.25]; armB = [armB[0] - Math.sin(ph) * 0.38, armB[1] + 0.25]; }
  if (anim === 'fly') { legSwing = 0.55 + Math.sin(ph) * 0.4; bobY = Math.sin(ph * 0.7) * 16;
    armF = [armF[0] + Math.sin(ph) * 0.16, armF[1]]; armB = [armB[0] + Math.sin(ph + 0.8) * 0.16, armB[1]]; }
  if (anim === 'talk') { armF = [armF[0] + Math.sin(ph * 1.6) * 0.22, armF[1] + Math.sin(ph * 2.1) * 0.18];
    armB = [armB[0] + Math.cos(ph * 1.3) * 0.14, armB[1] + Math.sin(ph * 1.8) * 0.12]; }
  if (anim === 'pray') { bobY = Math.sin(ph * 0.8) * 7; }
  const squash = o.squash ?? 0;
  ctx.save(); ctx.translate(o.x ?? 540, (o.y ?? 1210) + bobY);
  ctx.scale(flip * s * (1 + squash * 0.4), s * breathe * (1 - squash));
  ctx.rotate(sway * flip + (o.tilt || 0) + (anim === 'talk' ? Math.sin(ph * 1.4) * 0.02 : 0));
  // control rod (held from below, like a real puppet)
  if (o.rod !== false) seg2(-6, -330, -26, 190, 9, MP.inkSoft, 0.85);
  const hipY = pose === 'sit' ? -215 : pose === 'kneel' ? -300 : -385;
  const shY = hipY - 185, headY = shY - 118;

  // ---- monkey tail (behind everything, curls up with a tuft) ----
  if (o.tail) {
    ctx.save(); ctx.lineCap = 'round';
    for (const [w, c] of [[30, MP.ink], [19, skin]]) {
      ctx.beginPath(); ctx.moveTo(-40, hipY + 30);
      ctx.bezierCurveTo(-190, hipY + 60, -235, hipY - 190, -150, hipY - 320 + Math.sin(t * 2.4 + (o.bob ?? 0)) * 16);
      ctx.strokeStyle = c; ctx.lineWidth = w; ctx.stroke();
    }
    ctx.restore();
    disc(-150, hipY - 330 + Math.sin(t * 2.4 + (o.bob ?? 0)) * 16, 24, skinL, 6);
  }
  // ---- far arm (behind torso) ----
  drawArm(-16, shY + 16, armB, skin, true);
  // ---- legs / lower garment ----
  if (pose === 'sit') {
    shape([[-62, hipY - 6], [62, hipY - 6], [134, -26], [-134, -26]], cloth, 8, 0.97);
    punch(-120, -52, 120, -52, 9, 5, MP.cream, 0.75);
    ell2(-52, -44, 108, 44, cloth2, -0.1, 8, 0.96); ell2(58, -40, 108, 44, cloth, 0.1, 8, 0.96);
    punch(-128, -62, 24, -26, 7, 5, MP.cream, 0.8); punch(-14, -22, 138, -58, 7, 5, MP.cream, 0.8);
    ell2(-112, -14, 40, 18, skin, -0.2, 6); ell2(124, -12, 40, 18, skin, 0.2, 6); // feet
    punchArc(-112, -26, 27, 3.4, 5.8, 5, 4, MP.gold); punchArc(124, -24, 27, 3.4, 5.8, 5, 4, MP.gold);
  } else if (pose === 'kneel') {
    shape([[-88, hipY + 30], [78, hipY + 30], [104, -58], [150, -40], [150, -6], [-70, -6], [-104, -70]], cloth, 8, 0.96);
    punch(-70, -44, 128, -30, 9, 5, MP.cream, 0.8);
    ell2(150, -16, 46, 20, skin, 0, 6);
  } else {
    const sw = legSwing;
    // far leg
    limb(-14, hipY + 40, -30 - sw * 55, -195, -44 - sw * 95, -14, skin, 48);
    ell2(-30 - sw * 95, -12, 46, 19, skin, 0, 6);
    // near leg (stepping forward)
    limb(22, hipY + 40, 66 + sw * 55, -200, 52 + sw * 95, -14, skinL, 52);
    ell2(70 + sw * 95, -12, 48, 20, skinL, 0, 6);
    punchArc(52 + sw * 95, -34, 27, 3.3, 5.9, 5, 4.5, MP.gold);
    // dhoti / skirt over the hips with a patterned border
    const flare = o.skirt ? 128 : 92;
    curve([[-58, hipY - 26], [-flare, hipY + 120], [-flare + 26, hipY + 196], [-30, hipY + 208], [58, hipY + 206], [flare, hipY + 150], [62, hipY - 26], [10, hipY - 44], [-58, hipY - 26]], cloth, 8, 0.97);
    punch(-flare + 34, hipY + 178, flare - 30, hipY + 168, 9, 5.5, MP.cream, 0.85);
    shape([[-60, hipY - 34], [64, hipY - 34], [64, hipY + 2], [-60, hipY + 2]], MP.gold, 6, 0.97); // waist belt
    disc(4, hipY - 16, 15, MP.crimson, 5);
  }
  // ---- torso (profile: curved back, proud chest) ----
  curve([[-52, hipY - 18], [-74, shY + 60], [-52, shY - 6], [-10, shY - 36], [44, shY - 32], [78, shY + 26], [68, hipY - 60], [46, hipY - 14], [-52, hipY - 18]], skin, 8, 0.97);
  // sash diagonal + chest band
  shape([[-48, shY + 8], [56, hipY - 44], [30, hipY - 8], [-52, shY + 66]], sash, 6, 0.95);
  punch(-38, shY + 30, 38, hipY - 34, 7, 5, MP.cream, 0.85);
  // necklaces
  punchArc(6, shY - 18, 52, 0.35, 2.5, 9, 6, MP.gold, 0.95);
  punchArc(6, shY - 18, 74, 0.45, 2.35, 9, 5, MP.cream, 0.9);
  disc(34, shY + 52, 13, MP.teal, 5);
  // ---- near arm ----
  drawArm(26, shY + 14, armF, skinL, false);
  // ---- head (profile) ----
  drawHead(6, headY, skin, skinL, o);
  if (o.trident) drawTrident(-118, hipY - 60, t);
  ctx.restore();

  function limb(x1, y1, x2, y2, x3, y3, color, w) {
    seg2(x1, y1, x2, y2, w + 13, MP.ink); seg2(x2, y2, x3, y3, w + 9, MP.ink);
    seg2(x1, y1, x2, y2, w, color); seg2(x2, y2, x3, y3, w - 6, color);
    disc(x2, y2, w * 0.42, color, 5); // joint rivet
    disc(x2, y2, 6, MP.gold, 3);
  }
  function drawArm(sx, sy, [a1, a2], color, far) {
    const ex = sx + Math.sin(a1) * 128, ey = sy + Math.cos(a1) * 128;
    const hx = ex + Math.sin(a1 + a2) * 118, hy = ey + Math.cos(a1 + a2) * 118;
    limb(sx, sy, ex, ey, hx, hy, far ? shade(color) : color, far ? 34 : 40);
    // bangles + hand (palm with finger fan)
    punchArc(hx, hy, 24, 0, TAU, 7, 4.5, MP.gold, 0.95);
    ell2(hx + 8, hy + 4, 27, 20, color, a1 + a2, 6);
    for (let i = 0; i < 3; i++) seg2(hx + 22, hy - 8 + i * 9, hx + 48, hy - 14 + i * 11, 8, color);
    return [hx, hy];
  }
  function shade(c) { return c === MP.skinLight ? MP.skin : c === MP.shivaLight ? MP.shivaSkin : c; }
  function drawHead(hx, hy, skinC, skinLc, oo) {
    ctx.save(); ctx.translate(hx, hy + 34); ctx.scale(1.2, 1.2); ctx.translate(-hx, -(hy + 34));
    // hair mass behind
    if (oo.crown === 'goddess') {
      curve([[hx - 26, hy - 62], [hx - 118, hy - 30], [hx - 142, hy + 130], [hx - 96, hy + 196], [hx - 58, hy + 90], [hx - 40, hy + 10], [hx - 26, hy - 62]], MP.inkSoft, 7, 0.97);
      punch(hx - 96, hy + 20, hx - 84, hy + 160, 6, 5, MP.gold, 0.8);
    } else {
      ell2(hx - 30, hy - 6, 52, 72, MP.inkSoft, 0.25, 7, 0.97);
    }
    // face profile: forehead → nose → lips → chin → jaw
    curve([[hx - 34, hy - 66], [hx + 26, hy - 78], [hx + 52, hy - 44], [hx + 50, hy - 18],
      [hx + 74, hy + 6], [hx + 56, hy + 18], [hx + 62, hy + 34], [hx + 48, hy + 44],
      [hx + 56, hy + 62], [hx + 30, hy + 86], [hx - 16, hy + 92], [hx - 44, hy + 52],
      [hx - 48, hy - 10], [hx - 34, hy - 66]], skinC, 8, 0.98);
    ell2(hx + 18, hy + 38, 18, 24, skinLc, 0.2, 0, 0.4); // cheek light
    // almond eye + brow (the puppet stare)
    const blink = ((t * 0.27 + (oo.bob ?? 0) * 0.13) % 1) < 0.035;
    if (blink) { seg2(hx + 14, hy - 14, hx + 46, hy - 18, 7, MP.ink); }
    else { ctx.save(); ctx.beginPath(); ctx.ellipse(hx + 30, hy - 16, 17, 10, -0.12, 0, TAU);
      ctx.fillStyle = MP.cream; ctx.fill(); ctx.strokeStyle = MP.ink; ctx.lineWidth = 6; ctx.stroke(); ctx.restore();
      disc(hx + 38, hy - 16, 7.5, MP.ink); disc(hx + 41, hy - 19, 2.6, '#FFF'); }
    ctx.save(); ctx.beginPath(); ctx.arc(hx + 28, hy - 30, 26, Math.PI * 1.08, Math.PI * 1.72);
    ctx.strokeStyle = MP.ink; ctx.lineWidth = 9; ctx.lineCap = 'round'; ctx.stroke(); ctx.restore();
    // lips + tilak
    seg2(hx + 50, hy + 40, hx + 62, hy + 42, 7, MP.crimson);
    if (oo.tilak !== false) { seg2(hx + 44, hy - 58, hx + 48, hy - 34, 7, MP.cream); disc(hx + 47, hy - 28, 5, MP.crimson); }
    // monkey muzzle + big round ear
    if (oo.monkey) {
      ell2(hx + 46, hy + 40, 34, 27, MP.cream, 0.1, 6, 0.97);
      disc(hx + 62, hy + 30, 5, MP.inkSoft);
      ctx.save(); ctx.beginPath(); ctx.arc(hx + 44, hy + 46, 18, 0.15, 2.4); ctx.strokeStyle = MP.crimson; ctx.lineWidth = 6; ctx.stroke(); ctx.restore();
      disc(hx - 26, hy - 8, 27, skinC, 7); disc(hx - 26, hy - 8, 15, MP.cream, 4);
      for (let i = 0; i < 3; i++) seg2(hx - 6 + i * 14, hy - 72, hx - 14 + i * 18, hy - 108, 8, MP.inkSoft);
    }
    // ear + earring
    if (!oo.monkey) { ell2(hx - 16, hy + 2, 11, 16, skinC, 0, 5); disc(hx - 16, hy + 2, 4, MP.inkSoft); }
    seg2(hx - 16, hy + 22, hx - 16, hy + 48, 5, MP.gold); disc(hx - 16, hy + 60, 12, MP.gold, 5); disc(hx - 16, hy + 60, 5, MP.crimson);
    if (oo.beard) {
      curve([[hx + 30, hy + 52], [hx + 78, hy + 108], [hx + 52, hy + 238], [hx + 8, hy + 268], [hx - 34, hy + 160], [hx - 36, hy + 80], [hx + 30, hy + 52]], MP.cream, 8, 0.98);
      punch(hx + 16, hy + 110, hx + 8, hy + 210, 5, 5, MP.amber, 0.8);
    }
    // crowns / hair
    if (oo.crown === 'king' || oo.crown === 'brahma') {
      const tiers = [[112, -64], [92, -118], [70, -168], [46, -212]];
      tiers.forEach(([w2, yy], i) => {
        shape([[hx - w2 / 2 - 8, hy + yy + 52], [hx + w2 / 2 + 14, hy + yy + 52], [hx + w2 / 2 - 4, hy + yy], [hx - w2 / 2 + 8, hy + yy]],
          i % 2 ? MP.amber : MP.gold, 7, 0.98);
        punch(hx - w2 / 2 + 8, hy + yy + 28, hx + w2 / 2, hy + yy + 28, Math.max(3, w2 / 18 | 0), 5, i % 2 ? MP.cream : MP.crimson, 0.9);
      });
      disc(hx - 58, hy - 34, 20, MP.gold, 6); disc(hx - 58, hy - 34, 8, MP.teal);
      disc(hx + 4, hy - 238, 17, MP.crimson, 6); disc(hx + 4, hy - 238, 7, MP.goldLight);
      punchArc(hx + 2, hy - 52, 58, Math.PI * 1.05, Math.PI * 1.95, 8, 5.5, MP.teal, 0.95);
    } else if (oo.crown === 'goddess') {
      shape([[hx - 52, hy - 48], [hx + 58, hy - 48], [hx + 40, hy - 104], [hx - 34, hy - 104]], MP.gold, 7, 0.98);
      punch(hx - 38, hy - 76, hx + 44, hy - 76, 6, 5.5, MP.crimson, 0.95);
      for (let i = 0; i < 5; i++) { const a = -0.7 + i * 0.35; seg2(hx + 2, hy - 100, hx + 2 + Math.sin(a) * 74, hy - 100 - Math.cos(a) * 74, 8, MP.gold); disc(hx + 2 + Math.sin(a) * 82, hy - 100 - Math.cos(a) * 82, 11, i % 2 ? MP.teal : MP.crimson, 5); }
      punchArc(hx + 2, hy - 40, 56, Math.PI * 1.05, Math.PI * 1.95, 8, 5.5, MP.cream, 0.95);
      lotus(hx - 62, hy - 58, 0.42, t);
    } else if (oo.crown === 'shiva') {
      // matted locks piled high + crescent moon + serpent
      ell2(hx - 8, hy - 92, 62, 58, MP.inkSoft, 0.15, 8, 0.98);
      ell2(hx - 2, hy - 148, 48, 46, '#5A3418', -0.1, 8, 0.98);
      ell2(hx + 4, hy - 196, 34, 34, MP.inkSoft, 0.1, 8, 0.98);
      punchArc(hx - 8, hy - 92, 46, 0.4, 5.6, 10, 5, MP.gold, 0.75);
      punchArc(hx - 2, hy - 148, 34, 0.4, 5.6, 8, 5, MP.cream, 0.7);
      ctx.save(); ctx.translate(hx + 60, hy - 188); ctx.rotate(0.95); moon(0, 0, 24); ctx.restore();
      // third eye
      ell2(hx + 40, hy - 44, 7, 13, MP.cream, 0, 4); disc(hx + 40, hy - 44, 4, MP.crimson);
      // serpent around the neck
      ctx.save(); ctx.beginPath(); ctx.arc(hx + 2, hy + 96, 56, 0.2, 2.7); ctx.strokeStyle = MP.ink; ctx.lineWidth = 24; ctx.stroke();
      ctx.beginPath(); ctx.arc(hx + 2, hy + 96, 56, 0.2, 2.7); ctx.strokeStyle = MP.leaf; ctx.lineWidth = 15; ctx.stroke(); ctx.restore();
      ell2(hx + 58, hy + 116, 20, 14, MP.leaf, 0.5, 5); disc(hx + 66, hy + 110, 4, MP.crimson);
    }
    ctx.restore();
  }
  function drawTrident(x, y, tt) {
    seg2(x, y + 330, x, y - 300, 13, MP.ink); seg2(x, y + 330, x, y - 300, 7, MP.gold);
    for (const dx of [-52, 0, 52]) {
      ctx.save(); ctx.beginPath(); ctx.moveTo(x, y - 250);
      ctx.quadraticCurveTo(x + dx * 1.25, y - 330, x + dx, y - 430 - (dx === 0 ? 46 : 0));
      ctx.strokeStyle = MP.ink; ctx.lineWidth = 17; ctx.lineCap = 'round'; ctx.stroke();
      ctx.beginPath(); ctx.moveTo(x, y - 250);
      ctx.quadraticCurveTo(x + dx * 1.25, y - 330, x + dx, y - 430 - (dx === 0 ? 46 : 0));
      ctx.strokeStyle = MP.gold; ctx.lineWidth = 9; ctx.stroke(); ctx.restore();
      shape([[x + dx, y - 486 - (dx === 0 ? 46 : 0)], [x + dx - 15, y - 424 - (dx === 0 ? 46 : 0)], [x + dx + 15, y - 424 - (dx === 0 ? 46 : 0)]], MP.goldLight, 5);
    }
    disc(x, y - 238, 17, MP.crimson, 5);
    // damru drum tied to the shaft
    shape([[x - 30, y - 196], [x + 30, y - 196], [x + 10, y - 158], [x + 30, y - 120], [x - 30, y - 120], [x - 10, y - 158]], MP.crimson, 6, 0.97);
    punch(x - 22, y - 188, x + 22, y - 188, 4, 4, MP.cream); punch(x - 22, y - 128, x + 22, y - 128, 4, 4, MP.cream);
  }
}

/** soft dark echo of a puppet on the screen behind it (draw first, offset) */
export function puppetShadow(o = {}) {
  ctx.save(); ctx.globalAlpha = 0.14;
  puppet({ ...o, x: (o.x ?? 540) + 22, y: (o.y ?? 1210) + 10, skin: '#38190A', skinLight: '#38190A', cloth: '#38190A', cloth2: '#38190A', sash: '#38190A', rod: false });
  ctx.restore();
}

/** Indra's vajra: a golden thunderbolt with crackling arcs */
export function vajra(x, y, s = 1, rot = 0, t = 0) {
  ctx.save(); ctx.translate(x, y); ctx.rotate(rot); ctx.scale(s, s);
  const bolt = [[18, -150], [-42, 10], [-2, 10], [-26, 150], [52, -30], [10, -30]];
  shape(bolt, MP.goldLight, 7, 0.98);
  shape([[10, -110], [-22, -2], [2, -2], [-12, 92], [30, -22], [4, -22]], MP.gold, 0, 0.9);
  for (let i = 0; i < 5; i++) {
    const a = i / 5 * TAU + t * 3, r1 = 95 + Math.sin(t * 17 + i * 2.4) * 22;
    seg2(Math.cos(a) * 55, Math.sin(a) * 55, Math.cos(a) * r1, Math.sin(a) * r1, 6, MP.cream, 0.85);
  }
  ctx.restore();
}

/** soft puppet-stage cloud */
export function cloud(x, y, s = 1, t = 0) {
  ctx.save(); ctx.translate(x + Math.sin(t * 0.4 + x) * 12, y); ctx.scale(s, s);
  for (const [cx, cy, r] of [[-95, 18, 58], [-30, -22, 78], [48, -14, 68], [105, 20, 50], [0, 26, 72]])
    ell2(cx, cy, r, r * 0.62, MP.cream, 0, 6, 0.92);
  punch(-110, 34, 120, 34, 8, 5, MP.amber, 0.7);
  ctx.restore();
}

// ---------- backgrounds, frames & new assets (v2, 2026-12-16) ----------
function backdrop(bg, t, floorY) {
  if (!bg || bg === 'amber') return;
  if (bg === 'night') { stars(t); moon(845, 330, 58); }
  if (bg === 'dawn' || bg === 'day') { birds(t, 5); for (let i = 0; i < 3; i++) mountain(180 + i * 380, floorY + 6, 620, 240 + i * 60, 'rgba(90,40,30,0.35)'); }
  if (bg === 'heaven') { for (let i = 0; i < 5; i++) cloud(140 + (i % 3) * 400, 300 + i * 190, 0.85, t + i * 2); sparkles(540, 700, 800, t, 16, 700); }
  if (bg === 'forest') { for (let i = 0; i < 6; i++) tree(90 + i * 185, floorY + 4, 0.75 + (i % 3) * 0.22, t + i); fireflies(t); }
  if (bg === 'ocean') { waves(floorY - 130, t, 3); }
  if (bg === 'palace') { for (let i = 0; i < 3; i++) { const x = 200 + i * 340;
      ctx.save(); ctx.beginPath(); ctx.moveTo(x - 110, floorY); ctx.lineTo(x - 110, 520);
      ctx.quadraticCurveTo(x, 330, x + 110, 520); ctx.lineTo(x + 110, floorY);
      ctx.strokeStyle = 'rgba(70,20,10,0.55)'; ctx.lineWidth = 26; ctx.stroke(); ctx.restore(); }
    garland(160, 300, W - 160, 300, t); }
  if (bg === 'storm') { for (let i = 0; i < 4; i++) cloud(160 + (i % 2) * 700, 260 + i * 150, 1.0, t + i); rain(t); }
  if (bg === 'fire') { for (let i = 0; i < 7; i++) flames(90 + i * 155, floorY + 8, 0.8 + (i % 3) * 0.3, t + i); }
}
function curtains(t, floorY) {
  for (const sd of [-1, 1]) {
    const x0 = sd < 0 ? -30 : W + 30, inw = -sd;
    for (let i = 0; i < 5; i++) {
      const wdt = 150 - i * 22, sway = Math.sin(t * 1.3 + i) * 6;
      curve([[x0, -30], [x0 + inw * wdt, 200], [x0 + inw * (wdt - 46) + sway, 700], [x0 + inw * (wdt - 20), floorY + 20], [x0, floorY + 20]],
        i % 2 ? MP.crimsonDeep : MP.crimson, 5, 0.97);
    }
    punch(x0 + inw * 128, 240, x0 + inw * 108, floorY - 60, 12, 6, MP.gold, 0.8);
  }
  // valance with scallops + gold fringe
  shape([[-40, -40], [W + 40, -40], [W + 40, 120], [-40, 120]], MP.crimson, 0, 0.98);
  for (let i = 0; i < 8; i++) { const x = 75 + i * 132; disc(x, 122, 62, MP.crimson, 0, 0.98); disc(x, 168, 9, MP.gold, 0, 0.9); }
  punch(70, 92, W - 70, 92, 22, 6, MP.gold, 0.85);
}
export function garland(x1, y1, x2, y2, t = 0) {
  const n = 26;
  for (let i = 0; i <= n; i++) { const u = i / n, x = lerp(x1, x2, u), y = lerp(y1, y2, u) + Math.sin(u * Math.PI) * 120;
    disc(x, y, 17, i % 3 === 0 ? MP.crimson : i % 3 === 1 ? '#F28C13' : MP.gold, 4, 0.97);
    disc(x, y, 6, MP.cream, 0, 0.9); }
}
function peacockFan(x, y, flip) {
  for (let i = 0; i < 7; i++) { const a = -1.1 + i * 0.36, ex = x + Math.sin(a) * 150 * flip, ey = y - Math.cos(a) * 150;
    seg2(x, y, ex, ey, 7, MP.tealDeep); ell2(ex, ey, 24, 34, MP.teal, a * flip, 5); disc(ex, ey, 11, MP.gold); disc(ex, ey, 5, '#27408B'); }
}
export function stars(t = 0, n = 70) {
  for (let i = 0; i < n; i++) { const x = rnd(i * 7 + 1) * W, y = 120 + rnd(i * 7 + 2) * 950;
    const tw = 0.45 + 0.55 * Math.abs(Math.sin(t * 2 + i * 1.7));
    disc(x, y, 2.5 + rnd(i) * 3.5, MP.cream, 0, tw); }
}
export function birds(t = 0, n = 5) {
  for (let i = 0; i < n; i++) {
    const x = ((rnd(i * 3) * 1200 + t * (26 + i * 7)) % 1350) - 130, y = 260 + rnd(i * 5) * 320 + Math.sin(t * 2 + i) * 16;
    const f = Math.sin(t * 9 + i * 2) * 14;
    ctx.save(); ctx.beginPath(); ctx.moveTo(x - 30, y + f); ctx.quadraticCurveTo(x - 8, y - 12, x, y);
    ctx.quadraticCurveTo(x + 8, y - 12, x + 30, y + f);
    ctx.strokeStyle = MP.inkSoft; ctx.lineWidth = 6; ctx.lineCap = 'round'; ctx.stroke(); ctx.restore();
  }
}
export function fireflies(t = 0, n = 26) {
  for (let i = 0; i < n; i++) {
    const x = rnd(i * 11) * W + Math.sin(t * 0.9 + i * 2.3) * 40, y = 350 + rnd(i * 13) * 800 + Math.cos(t * 0.7 + i) * 30;
    const a = 0.35 + 0.65 * Math.abs(Math.sin(t * 2.4 + i * 1.9));
    disc(x, y, 9, 'rgba(255,230,130,0.35)', 0, a); disc(x, y, 3.5, '#FFE98A', 0, a);
  }
}
export function rain(t = 0, n = 90) {
  ctx.save(); ctx.strokeStyle = 'rgba(220,232,255,0.5)'; ctx.lineWidth = 4; ctx.lineCap = 'round';
  for (let i = 0; i < n; i++) { const x = rnd(i * 17) * (W + 200) - 100, y = ((rnd(i * 19) * 1300 + t * 900) % 1300) + 80;
    ctx.beginPath(); ctx.moveTo(x, y); ctx.lineTo(x - 12, y + 42); ctx.stroke(); }
  ctx.restore();
}
export function lightning(x, y, s = 1, t = 0) {
  if (Math.sin(t * 7.3) < 0.55) return;
  vajra(x, y, s, 0.15, t);
}
export function flames(x, baseY, s = 1, t = 0) {
  for (let i = 0; i < 3; i++) {
    const h = (120 + i * 46) * s * (0.9 + Math.sin(t * 9 + i * 2 + x) * 0.14), wdt = (46 - i * 10) * s;
    curve([[x - wdt, baseY], [x - wdt * 0.5, baseY - h * 0.55], [x + Math.sin(t * 7 + i) * 12, baseY - h],
      [x + wdt * 0.5, baseY - h * 0.55], [x + wdt, baseY]], ['#E86A1E', '#F28C13', '#FFD968'][i], 0, 0.92);
  }
}
export function fireRing(cx, cy, r, t = 0) {
  for (let i = 0; i < 14; i++) { const a = i / 14 * TAU; flames(cx + Math.cos(a) * r, cy + Math.sin(a) * r * 0.32 + 30, 0.62, t + i); }
}
export function waves(y, t = 0, rows = 3) {
  for (let r2 = 0; r2 < rows; r2++) {
    ctx.save(); ctx.beginPath();
    for (let x = -40; x <= W + 40; x += 20) { const yy = y + r2 * 64 + Math.sin(x * 0.02 + t * 2.2 + r2 * 1.6) * 16;
      x === -40 ? ctx.moveTo(x, yy) : ctx.lineTo(x, yy); }
    ctx.lineTo(W + 40, 1260); ctx.lineTo(-40, 1260); ctx.closePath();
    ctx.fillStyle = r2 % 2 ? 'rgba(20,110,140,0.75)' : 'rgba(47,168,184,0.8)'; ctx.fill(); ctx.restore();
    punch(60, y + r2 * 64 + 22, W - 60, y + r2 * 64 + 22, 18, 5, MP.cream, 0.55);
  }
}
export function boat(x, y, s = 1, t = 0) {
  ctx.save(); ctx.translate(x, y + Math.sin(t * 1.8) * 8); ctx.scale(s, s); ctx.rotate(Math.sin(t * 1.8) * 0.03);
  curve([[-190, 0], [-140, 74], [140, 74], [190, 0], [120, -26], [-120, -26]], MP.earth, 7, 0.98);
  punch(-150, 30, 150, 30, 9, 6, MP.gold, 0.9);
  seg2(0, -20, 0, -270, 10, MP.inkSoft);
  curve([[6, -262], [120, -190], [6, -96]], MP.cream, 6, 0.97);
  shape([[0, -270], [64, -248], [0, -226]], MP.crimson, 5);
  lamp(-150, -46, t, 0.8, 40); lamp(150, -46, t + 2, 0.8, 40);
  ctx.restore();
}
export function elephant(x, y, s = 1, t = 0, flip = 1) {
  ctx.save(); ctx.translate(x, y); ctx.scale(flip * s, s);
  const sway = Math.sin(t * 2.2) * 8;
  for (const [lx, ph] of [[-120, 0], [-55, 1.6], [70, 3.1], [135, 4.7]])
    limb2(lx, -190, lx + Math.sin(t * 2.4 + ph) * 16, -8, '#7E8FA6', 54);
  ell2(0, -265, 215, 138, '#93A7BC', 0, 8, 0.98);
  punch(-180, -330, 180, -330, 11, 6, MP.gold, 0.85);
  // howdah (royal seat)
  shape([[-95, -385], [95, -385], [75, -300], [-75, -300]], MP.crimson, 7, 0.98);
  punch(-80, -345, 80, -345, 7, 6, MP.cream, 0.9);
  shape([[-70, -385], [0, -480], [70, -385]], MP.gold, 6, 0.97);
  disc(215, -300, 92, '#93A7BC', 8, 0.98); // head
  ell2(168, -310, 52, 74, '#7E8FA6', 0.2, 7, 0.98); // ear
  disc(248, -322, 10, MP.ink); disc(252, -326, 3.5, '#FFF');
  ctx.save(); ctx.beginPath(); ctx.moveTo(288, -268);
  ctx.bezierCurveTo(360, -210, 350 + sway, -80, 300 + sway, -28);
  ctx.strokeStyle = MP.ink; ctx.lineWidth = 52; ctx.lineCap = 'round'; ctx.stroke();
  ctx.beginPath(); ctx.moveTo(288, -268);
  ctx.bezierCurveTo(360, -210, 350 + sway, -80, 300 + sway, -28);
  ctx.strokeStyle = '#93A7BC'; ctx.lineWidth = 40; ctx.stroke(); ctx.restore();
  ctx.save(); ctx.beginPath(); ctx.moveTo(272, -232); ctx.quadraticCurveTo(340, -196, 362, -238);
  ctx.strokeStyle = MP.cream; ctx.lineWidth = 17; ctx.lineCap = 'round'; ctx.stroke(); ctx.restore();
  ctx.beginPath(); ctx.moveTo(-212, -300); ctx.quadraticCurveTo(-262, -180, -240 + sway, -90);
  ctx.strokeStyle = '#7E8FA6'; ctx.lineWidth = 16; ctx.stroke();
  ctx.restore();
  function limb2(x1, y1, x2, y2, c, w) { seg2(x1, y1, x2, y2, w + 12, MP.ink); seg2(x1, y1, x2, y2, w, c); ell2(x2, y2 - 4, 36, 16, c, 0, 6); }
}
export function peacock(x, y, s = 1, t = 0, flip = 1) {
  ctx.save(); ctx.translate(x, y); ctx.scale(flip * s, s);
  peacockFan(-70, -120, -1);
  ell2(0, -105, 105, 62, '#1E6FA8', -0.25, 7, 0.98);
  punch(-70, -130, 60, -90, 6, 6, MP.gold, 0.9);
  ctx.save(); ctx.beginPath(); ctx.moveTo(78, -140); ctx.quadraticCurveTo(128, -240, 118, -318);
  ctx.strokeStyle = MP.ink; ctx.lineWidth = 40; ctx.lineCap = 'round'; ctx.stroke();
  ctx.beginPath(); ctx.moveTo(78, -140); ctx.quadraticCurveTo(128, -240, 118, -318);
  ctx.strokeStyle = '#1E6FA8'; ctx.lineWidth = 29; ctx.stroke(); ctx.restore();
  disc(122, -330, 34, '#1E6FA8', 6); disc(134, -338, 6, MP.ink);
  shape([[150, -330], [196, -318], [150, -308]], MP.gold, 5);
  for (let i = 0; i < 3; i++) { seg2(122, -360, 104 + i * 18, -408, 6, MP.teal); disc(104 + i * 18, -414, 10, MP.teal, 4); }
  seg2(-20, -52, -26, -4, 9, MP.amberDeep); seg2(34, -52, 42, -4, 9, MP.amberDeep);
  ctx.restore();
}
export function serpent(x, y, s = 1, t = 0, flip = 1) {
  ctx.save(); ctx.translate(x, y); ctx.scale(flip * s, s);
  for (let i = 0; i < 3; i++) ell2(-i * 24, -34 - i * 44, 190 - i * 42, 46, i % 2 ? MP.leaf : '#2E6B34', 0, 7, 0.98);
  punch(-150, -60, 150, -60, 10, 6, MP.gold, 0.85);
  const sway = Math.sin(t * 2.6) * 18;
  ctx.save(); ctx.beginPath(); ctx.moveTo(60, -120);
  ctx.bezierCurveTo(150, -240, 120 + sway, -360, 170 + sway, -452);
  ctx.strokeStyle = MP.ink; ctx.lineWidth = 74; ctx.lineCap = 'round'; ctx.stroke();
  ctx.beginPath(); ctx.moveTo(60, -120);
  ctx.bezierCurveTo(150, -240, 120 + sway, -360, 170 + sway, -452);
  ctx.strokeStyle = MP.leaf; ctx.lineWidth = 60; ctx.stroke(); ctx.restore();
  // hood
  ell2(178 + sway, -478, 86, 104, '#2E6B34', 0.15, 8, 0.98);
  ell2(188 + sway, -478, 56, 76, MP.cream, 0.15, 0, 0.55);
  disc(196 + sway, -500, 9, MP.crimson); disc(232 + sway, -462, 7, MP.ink);
  seg2(248 + sway, -448, 292 + sway, -436, 7, MP.crimson);
  seg2(292 + sway, -436, 310 + sway, -452, 5, MP.crimson); seg2(292 + sway, -436, 312 + sway, -424, 5, MP.crimson);
  ctx.restore();
}
export function gopuram(x, baseY, s = 1) {
  ctx.save(); ctx.translate(x, baseY); ctx.scale(s, s);
  const tiers = 7;
  for (let i = 0; i < tiers; i++) {
    const wdt = 340 - i * 40, yy = -i * 92;
    shape([[-wdt / 2, yy], [wdt / 2, yy], [wdt / 2 - 22, yy - 92], [-wdt / 2 + 22, yy - 92]],
      i % 2 ? '#8A4A2E' : '#A85A30', 6, 0.97);
    punch(-wdt / 2 + 26, yy - 46, wdt / 2 - 26, yy - 46, Math.max(3, wdt / 52 | 0), 7, MP.gold, 0.9);
    disc(0, yy - 46, 15, MP.crimson, 5);
  }
  shape([[-26, -tiers * 92], [26, -tiers * 92], [0, -tiers * 92 - 78]], MP.gold, 6);
  disc(0, -tiers * 92 - 92, 14, MP.crimson, 5);
  shape([[-44, 0], [44, 0], [44, -150], [0, -196], [-44, -150]], MP.inkSoft, 6, 0.98);
  ctx.restore();
}
export function banyan(x, baseY, s = 1, t = 0) {
  ctx.save(); ctx.translate(x, baseY); ctx.scale(s, s);
  for (const dx of [-150, -70, 0, 80, 160]) {
    ctx.save(); ctx.beginPath(); ctx.moveTo(dx * 0.35, -330);
    ctx.quadraticCurveTo(dx, -200, dx + Math.sin(t + dx) * 6, 0);
    ctx.strokeStyle = MP.earth; ctx.lineWidth = dx === 0 ? 58 : 26; ctx.lineCap = 'round'; ctx.stroke(); ctx.restore();
  }
  for (const [cx, cy, r] of [[-190, -400, 130], [-60, -480, 160], [90, -470, 150], [210, -390, 120], [0, -380, 150]])
    ell2(cx, cy, r, r * 0.72, MP.leaf, 0, 7, 0.97);
  for (let i = 0; i < 16; i++) disc(-260 + rnd(i * 3) * 520, -540 + rnd(i * 5) * 220, 8, i % 3 ? MP.crimson : MP.gold, 3, 0.9);
  ctx.restore();
}
export function rangoli(cx, cy, r, t = 0) {
  ctx.save(); ctx.translate(cx, cy); ctx.scale(1, 0.36); ctx.rotate(t * 0.05);
  for (let ring = 3; ring >= 1; ring--) {
    punchArc(0, 0, r * ring / 3, 0, TAU, ring * 10, 9, [MP.crimson, MP.gold, MP.teal][ring - 1], 0.9);
    for (let i = 0; i < ring * 6; i++) { const a = i / (ring * 6) * TAU;
      ell2(Math.cos(a) * r * (ring - 0.5) / 3, Math.sin(a) * r * (ring - 0.5) / 3, 26, 13,
        [MP.gold, MP.crimson, MP.cream][ring - 1], a, 4, 0.9); }
  }
  disc(0, 0, 20, MP.crimson, 5); ctx.restore();
}
export function rainbow(x, y, r, t = 0) {
  const cols = ['#E84A3A', '#F28C13', '#FFD968', '#3E9B4F', '#2E8FA8', '#5A4A9B'];
  cols.forEach((c, i) => { ctx.save(); ctx.beginPath(); ctx.arc(x, y, r - i * 26, Math.PI, 0);
    ctx.strokeStyle = c; ctx.globalAlpha = 0.75; ctx.lineWidth = 24; ctx.stroke(); ctx.restore(); });
}
export function comet(x, y, s = 1, t = 0) {
  const g = ctx.createRadialGradient(x, y, 4, x, y, 90 * s);
  g.addColorStop(0, 'rgba(255,255,240,0.95)'); g.addColorStop(1, 'rgba(160,200,255,0)');
  ctx.fillStyle = g; ctx.beginPath(); ctx.arc(x, y, 90 * s, 0, TAU); ctx.fill();
  for (let i = 0; i < 5; i++) seg2(x, y, x - (240 + i * 40) * s, y - (90 - i * 26) * s, 9 - i, 'rgba(220,238,255,0.8)');
  disc(x, y, 17 * s, '#FFF', 0, 0.98);
}
export function diyaRow(y, t = 0, n = 7) {
  for (let i = 0; i < n; i++) lamp(110 + i * (W - 220) / (n - 1), y, t + i * 1.3, 0.95, 36);
}
export function chariot(x, y, s = 1, t = 0, flip = 1) {
  ctx.save(); ctx.translate(x, y); ctx.scale(flip * s, s);
  for (const wx of [-120, 130]) {
    disc(wx, -78, 78, MP.earth, 8, 0.98); disc(wx, -78, 58, MP.amber, 5, 0.98);
    for (let i = 0; i < 6; i++) { const a = i / 6 * TAU + t * 2.4;
      seg2(wx, -78, wx + Math.cos(a) * 56, -78 + Math.sin(a) * 56, 9, MP.inkSoft); }
    disc(wx, -78, 17, MP.gold, 5);
  }
  curve([[-210, -150], [-190, -300], [150, -300], [215, -170], [150, -128], [-150, -128]], MP.crimson, 8, 0.98);
  punch(-170, -215, 180, -215, 10, 7, MP.gold, 0.95);
  seg2(-170, -300, -170, -560, 11, MP.inkSoft);
  shape([[-170, -560], [-40, -520], [-170, -478]], '#F28C13', 6, 0.97);
  disc(-170, -578, 16, MP.gold, 5);
  seg2(190, -180, 330, -150, 13, MP.earth);
  ctx.restore();
}

/** anticipation: dip back before the action, then overshoot (Disney principle 2 + follow-through) */
export const anticipate = (u) => u < 0.28 ? -Math.sin(u / 0.28 * Math.PI) * 0.16 : 1 - Math.pow(1 - (u - 0.28) / 0.72, 3);
export const settle = (u) => 1 - Math.exp(-5 * u) * Math.cos(u * 14) * (1 - u);
```

### kit2.js
```js
// Mythic Puppet V6 kit2 — detailed original modelled components (2026-12-17).
// Grass, sky, layered sets, props, atmosphere, lighting, ornaments, dresses,
// animals, textures, trees, walls, rishi, demon, detailed puppet helpers.
// All shapes original code-drawn; technique only, no copied art/branding.
import { ctx, W, H, clamp, lerp, rnd, TAU } from './lib.js';
import { MP } from './kit.js';
const INK='#2A1206';
function P(pts,fill,sw=6,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(pts[0][0],pts[0][1]);for(let i=1;i<pts.length;i++)ctx.lineTo(pts[i][0],pts[i][1]);ctx.closePath();ctx.fillStyle=fill;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.lineJoin='round';ctx.stroke();}ctx.restore();}
function CV(pts,fill,sw=6,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();const m=(x,y)=>[(x[0]+y[0])/2,(x[1]+y[1])/2];let s=m(pts[pts.length-1],pts[0]);ctx.moveTo(s[0],s[1]);for(let i=0;i<pts.length;i++){const n=m(pts[i],pts[(i+1)%pts.length]);ctx.quadraticCurveTo(pts[i][0],pts[i][1],n[0],n[1]);}ctx.closePath();ctx.fillStyle=fill;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.lineJoin='round';ctx.stroke();}ctx.restore();}
function D(x,y,r,f,sw=0,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.arc(x,y,r,0,TAU);ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.stroke();}ctx.restore();}
function E(x,y,rx,ry,f,rot=0,sw=0,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.ellipse(x,y,rx,ry,rot,0,TAU);ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.stroke();}ctx.restore();}
function L(x1,y1,x2,y2,w,c,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.strokeStyle=c;ctx.lineWidth=w;ctx.lineCap='round';ctx.stroke();ctx.restore();}
function dots(x1,y1,x2,y2,n,r=4,c='#FFE9BE',a=.9){for(let i=0;i<n;i++){const u=n==1?.5:i/(n-1);D(lerp(x1,x2,u),lerp(y1,y2,u),r,c,0,a);}}
function grad(y0,y1,stops){const g=ctx.createLinearGradient(0,y0,0,y1);stops.forEach(s=>g.addColorStop(s[0],s[1]));return g;}
function at(x,y,s,flip,fn){ctx.save();ctx.translate(x,y);ctx.scale(s*flip,s);fn();ctx.restore();}

// ---------- SKY / GRASS ----------
export function sky2(kind='day',t=0){
 const pal={dawn:['#FFE3B3','#F7A95C','#8A3B4E'],day:['#FFF3C4','#8ED0E8','#2E7FA8'],dusk:['#FFD98A','#E86A3A','#5E2A4E'],night:['#2A3A6E','#141A33','#070B1E'],storm:['#9A94B8','#5A5478','#2A2438']}[kind]||['#FFF3C4','#8ED0E8','#2E7FA8'];
 ctx.fillStyle=grad(0,H,[[0,pal[0]],[.5,pal[1]],[1,pal[2]]]);ctx.fillRect(-300,-300,W+600,H+600);
 if(kind==='night'||kind==='storm')for(let i=0;i<90;i++)D(rnd(i*3)*W,rnd(i*3+1)*900,2+rnd(i)*3,'#FFF8E1',0,.5+.5*Math.sin(t*2+i));
 const sx=kind==='dusk'?820:kind==='dawn'?260:540,sy=kind==='day'?300:520;
 if(kind!=='night'){const g=ctx.createRadialGradient(sx,sy,20,sx,sy,420);g.addColorStop(0,'rgba(255,240,180,.95)');g.addColorStop(1,'rgba(255,180,60,0)');ctx.fillStyle=g;ctx.fillRect(sx-450,sy-450,900,900);D(sx,sy,86,'#FFD968',6);D(sx,sy,64,'#FFF3C4');}
 else{D(800,300,62,'#F6EBC8',6);D(825,285,52,pal[1]);}
 for(let i=0;i<6;i++){const cx=((rnd(i*7)*1400+t*12*(i%3+1))%1400)-160,cy=140+rnd(i*7+1)*420,s=.7+rnd(i)*.9;
  ctx.save();ctx.globalAlpha=kind==='storm'?.75:.55;E(cx,cy,120*s,42*s,'#FFFFFF');E(cx-70*s,cy+16*s,80*s,34*s,'#FFFFFF');E(cx+80*s,cy+14*s,90*s,36*s,'#FFFFFF');ctx.restore();}
 if(kind==='storm')for(let i=0;i<5;i++)E(150+i*220,120+((i*67)%80),190,70,'#3A3452',0,0,.8);
}
export function grassField(y=1400,t=0,seed=1){
 ctx.fillStyle=grad(y,H,[[0,'#6FA84E'],[1,'#1E4A2A']]);ctx.fillRect(-300,y,W+600,H-y+300);
 for(let i=0;i<340;i++){const x=rnd(seed*100+i*3)*W,gy=y+rnd(seed*100+i*3+1)*(H-y),h=26+rnd(i)*70,sw=Math.sin(t*1.6+i)*8;
  L(x,gy,x+sw,gy-h,4,i%3?'#3E7A2E':'#8FD06A',.9);}
 for(let i=0;i<36;i++){const x=rnd(seed*50+i*5)*W,gy=y+40+rnd(i*5+1)*(H-y-60);D(x,gy,7,['#FFD43B','#FF8FA3','#FFFFFF'][i%3]);D(x,gy,3,'#E8930C');}
}
export function groundShadow(x,y,rx,ry=26,a=.35){E(x,y,rx,ry,'#1A0A02',0,0,a);}

// ---------- TREES / WALLS ----------
export function banyan(x,baseY,s=1,t=0){at(x,baseY,s,1,()=>{
 P([[-28,0],[-16,-300],[16,-300],[30,0],[70,0],[22,-60],[-24,-60],[-74,0]],'#5A3418');
 for(let i=-2;i<=2;i++)L(i*18,-290,i*120,-430-Math.abs(i)*-30,20,'#5A3418');
 for(let i=0;i<26;i++){const cx=(rnd(i*3)-.5)*560,cy=-480+rnd(i*3+1)*180;E(cx,cy,95,58,i%2?'#2E6B26':'#3E8A34',rnd(i),5,.96);}
 for(let i=0;i<9;i++){const hx=-240+i*60;L(hx,-430+((i*37)%70),hx+Math.sin(t+i)*10,-180-((i*53)%120),5,'#4A2A10',.8);}
 dots(-20,-40,20,-40,5,4,'#8A5A28');});}
export function palmTree(x,baseY,s=1,t=0,flip=1){at(x,baseY,s,flip,()=>{
 ctx.save();ctx.strokeStyle='#7A4A22';ctx.lineWidth=30;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(0,0);ctx.quadraticCurveTo(60,-260,150,-470);ctx.stroke();ctx.restore();
 for(let i=0;i<7;i++){const a=-2.7+i*.55+Math.sin(t+i)*.03;ctx.save();ctx.strokeStyle=i%2?'#2E7A34':'#3E9A44';ctx.lineWidth=13;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(150,-470);ctx.quadraticCurveTo(150+Math.cos(a)*190,-470+Math.sin(a)*150-60,150+Math.cos(a)*320,-470+Math.sin(a)*220+90);ctx.stroke();ctx.restore();}
 D(132,-448,20,'#6B3A14',5);D(168,-442,18,'#6B3A14',5);});}
export function pineTree(x,baseY,s=1){at(x,baseY,s,1,()=>{P([[-16,0],[16,0],[10,-130],[-10,-130]],'#4A2A10');
 for(let i=0;i<4;i++){const w=190-i*38,y=-110-i*105;P([[-w,y],[w,y],[0,y-190]],i%2?'#1E5A3A':'#2E7A4A');}
 E(0,-545,34,22,'#FFFFFF');});}
export function fortWall(x,y,w=900,h=340){at(x,y,1,1,()=>{
 P([[-w/2,0],[w/2,0],[w/2,-h],[-w/2,-h]],'#9A6A42');
 for(let i=0;i<Math.floor(w/90);i++)P([[-w/2+i*90,-h],[-w/2+i*90+52,-h],[-w/2+i*90+52,-h-56],[-w/2+i*90,-h-56]],'#8A5A34');
 for(let r=0;r<4;r++)for(let i=0;i<Math.floor(w/110);i++)L(-w/2+i*110+(r%2)*55,-40-r*76,-w/2+i*110+(r%2)*55+86,-40-r*76,4,'#6B4426',.65);
 CV([[-80,0],[-80,-170],[0,-250],[80,-170],[80,0]],'#2A1206');CV([[-58,0],[-58,-150],[0,-214],[58,-150],[58,0]],'#4A2410');
 dots(-w/2+40,-h+36,w/2-40,-h+36,18,5,'#FFD968');});}
export function palaceWall(x,y,w=980,h=520,t=0){at(x,y,1,1,()=>{
 P([[-w/2,0],[w/2,0],[w/2,-h],[-w/2,-h]],'#C97A4A');
 P([[-w/2,-h],[w/2,-h],[w/2+30,-h-46],[-w/2-30,-h-46]],'#7E1220');
 for(let i=-1;i<=1;i++){const ax=i*w/3.2;CV([[ax-92,0],[ax-92,-300],[ax,-410],[ax+92,-300],[ax+92,0]],'#38190A');
  CV([[ax-68,0],[ax-68,-280],[ax,-362],[ax+68,-280],[ax+68,0]],'#FFE9BE',5,.92);
  L(ax,-362,ax,-40,6,'#B85C08');L(ax-68,-220,ax+68,-220,6,'#B85C08');}
 for(let i=0;i<12;i++)D(-w/2+50+i*(w-100)/11,-h+44,8,'#FFD968',3);
 garland2(-w/2+40,-h+90,w/2-40,-h+90,t);});}
export function garland2(x1,y1,x2,y2,t=0){for(let i=0;i<=22;i++){const u=i/22,x=lerp(x1,x2,u),y=lerp(y1,y2,u)+Math.sin(u*Math.PI)*90+Math.sin(t*2+u*6)*4;
 D(x,y,15,i%2?'#F28C13':'#FFD43B',3);D(x,y,6,'#B51E2E');}}

// ---------- LAYERED BACKGROUNDS ----------
function hills(y,c1,c2){P([[-300,y],[-80,y-260],[220,y-120],[520,y-330],[820,y-150],[1120,y-300],[1380,y]],c1,0,.85);
 P([[-300,y+60],[160,y-120],[480,y+10],[800,y-150],[1380,y+40]],c2,0,.9);}
export function bgPalace(t=0){sky2('dawn',t);hills(1250,'#8A5A7A','#5E3A52');
 at(540,1280,1.15,1,()=>{palaceWall(0,0,980,520,t);
  for(const sd of[-1,1]){P([[sd*430,-520],[sd*540,-520],[sd*510,-820],[sd*460,-820]],'#B85C3A');
   CV([[sd*430,-820],[sd*540,-820],[sd*485,-960]],'#7E1220');D(sd*485,-975,18,'#FFD968',4);}
  P([[-150,-566],[150,-566],[95,-800],[-95,-800]],'#D98A52');CV([[-150,-800],[150,-800],[0,-990]],'#B51E2E');D(0,-1005,20,'#FFD968',4);});
 grassField(1320,t,3);}
export function bgTemple(t=0){sky2('day',t);hills(1220,'#7AA86A','#4A7A44');
 at(540,1300,1,1,()=>{for(let i=0;i<7;i++){const w=760-i*92,y=-i*118;P([[-w/2,-y*0+ -i*0],[w/2,0],[w/2-42,-118],[-w/2+42,-118]].map(p=>[p[0],p[1]-i*118]),i%2?'#C97A4A':'#D98A52');
   for(let j=0;j<9-i;j++)D(-w/2+60+j*(w-120)/Math.max(1,8-i),-i*118-58,13,'#FFD968',3);}
  CV([[-86,0],[-86,-230],[0,-330],[86,-230],[86,0]],'#2A1206');D(0,-880,26,'#FFD968',5);L(0,-880,0,-790,8,'#B85C08');});
 grassField(1340,t,5);}
export function bgForest(t=0){sky2('dawn',t);hills(1180,'#4A7A52','#2E5A34');
 for(let i=0;i<7;i++)pineTree(60+i*165,1240,.75+rnd(i)*.5);
 banyan(180,1420,1.05,t);banyan(920,1440,.9,t+2);grassField(1380,t,7);fireflies2(t,18);}
export function bgOcean(t=0){sky2('dusk',t);
 ctx.fillStyle=grad(980,H,[[0,'#2FA8B8'],[1,'#0A3A52']]);ctx.fillRect(-300,980,W+600,H-980+300);
 for(let r=0;r<7;r++)for(let i=0;i<9;i++){const x=i*140+((r%2)*70)+Math.sin(t*1.4+r)*22,y=1040+r*118;
  ctx.save();ctx.strokeStyle='#DFF7FA';ctx.globalAlpha=.75;ctx.lineWidth=9;ctx.lineCap='round';ctx.beginPath();ctx.arc(x,y,52,Math.PI*1.08,Math.PI*1.92);ctx.stroke();ctx.restore();}
 waterFoam(540,1500,1.6,t);}
export function bgBattlefield(t=0){sky2('storm',t);hills(1200,'#6A5A52','#4A3A34');
 fortWall(540,1260,1080,300);
 ctx.fillStyle=grad(1260,H,[[0,'#9A6A42'],[1,'#4A2A12']]);ctx.fillRect(-300,1260,W+600,H-1260+300);
 for(let i=0;i<26;i++){const x=rnd(i*3)*W,y=1320+rnd(i*3+1)*480;L(x,y,x+30,y-70,6,'#3A2410');P([[x+30,y-70],[x+86,y-58],[x+34,y-38]],i%2?'#B51E2E':'#E8930C',4);}
 mist(t,1250);}
export function bgCave(t=0){sky2('night',t);hills(1300,'#3A3452','#241E38');
 CV([[60,1500],[90,700],[300,430],[540,360],[800,440],[990,720],[1020,1500]],'#4A3A34');
 CV([[250,1500],[300,900],[430,700],[650,700],[790,920],[830,1500]],'#120A18');
 for(let i=0;i<8;i++)P([[300+i*62,760+((i*41)%60)],[330+i*62,760+((i*41)%60)],[315+i*62,900+((i*67)%130)]],'#6A5A52',4);
 fireGlow(540,1380,1.2,t);flames2(540,1460,1,t);}
export function bgHimalaya(t=0){sky2('dawn',t);
 for(let i=0;i<4;i++){const x=80+i*300,h=620+((i*173)%260);P([[x-260,1280],[x,1280-h],[x+280,1280]],i%2?'#7E8FA6':'#5E748E');
  P([[x-92,1280-h+210],[x,1280-h],[x+98,1280-h+220],[x+40,1280-h+170],[x,1280-h+225],[x-44,1280-h+165]],'#FFFFFF',4);}
 ctx.fillStyle=grad(1280,H,[[0,'#EAF4FA'],[1,'#9FC4D8']]);ctx.fillRect(-300,1280,W+600,H-1280+300);
 for(let i=0;i<8;i++)pineTree(70+i*140,1400,.55+rnd(i)*.3);
 snowSparkle(t,40);}

// ---------- PROPS ----------
export function throne(x,y,s=1){at(x,y,s,1,()=>{groundShadow(0,8,230,30);
 P([[-190,0],[190,0],[160,-70],[-160,-70]],'#7E1220');P([[-150,-70],[150,-70],[125,-140],[-125,-140]],'#B51E2E');
 CV([[-150,-140],[-170,-560],[-90,-700],[0,-650],[90,-700],[170,-560],[150,-140]],'#8A4A1E');
 CV([[-112,-170],[-126,-520],[-70,-620],[0,-578],[70,-620],[126,-520],[112,-170]],'#C97A2E');
 for(let i=0;i<7;i++)D(-90+i*30,-300-((i%2)*70),13,'#FFD968',3);
 D(0,-700,34,'#F2B01E',6);D(0,-700,16,'#B51E2E',4);
 for(const sd of[-1,1]){P([[sd*150,-140],[sd*225,-140],[sd*215,-300],[sd*160,-300]],'#7E1220');D(sd*192,-322,34,'#F2B01E',6);E(sd*192,-322,16,22,'#B51E2E');}
 dots(-140,-105,140,-105,9,6,'#FFD968');});}
export function chariot(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{groundShadow(60,14,430,36);
 horse2(330,-8,.82,t,1);horse2(470,6,.9,t+1,1);
 L(-40,-190,250,-230,12,'#6B3A14');L(-40,-150,270,-180,10,'#6B3A14');
 CV([[-260,-120],[-280,-360],[-120,-430],[90,-400],[130,-200],[60,-110]],'#B51E2E');
 CV([[-225,-165],[-238,-330],[-110,-385],[65,-362],[95,-215],[35,-155]],'#E8930C');
 dots(-210,-200,80,-200,8,7,'#FFD968');
 P([[-120,-400],[-95,-640],[55,-640],[85,-400]],'#7E1220');CV([[-130,-640],[95,-640],[-18,-790]],'#F2B01E');D(-18,-805,17,'#FFD968',4);
 for(const wx of[-150,70]){D(wx,-72,78,'#6B3A14',8);D(wx,-72,54,'#C97A2E',5);for(let i=0;i<8;i++){const a=i/8*TAU+t*2;L(wx,-72,wx+Math.cos(a)*52,-72+Math.sin(a)*52,7,'#38190A');}D(wx,-72,17,'#FFD968',4);}
 L(-18,-640,-18,-300,7,'#38190A');P([[-18,-640],[105,-612],[-18,-575]],'#FF8C1A',4);});}
export function boat2(x,y,s=1,t=0){at(x,y,s,1,()=>{const bob=Math.sin(t*1.7)*10;ctx.translate(0,bob);groundShadow(0,86,330,26,.25);
 CV([[-330,-30],[-250,72],[250,72],[340,-44],[250,-8],[-240,-8]],'#7A4A22');
 CV([[-280,-18],[-215,44],[215,44],[285,-26],[210,2],[-205,2]],'#A86834');
 dots(-230,22,230,22,11,6,'#FFD968');
 L(0,-10,0,-430,13,'#4A2A10');CV([[8,-425],[215,-300],[8,-150]],'#FFE9BE');CV([[-8,-400],[-165,-290],[-8,-165]],'#F6C877');
 P([[0,-430],[92,-408],[0,-382]],'#B51E2E',4);E(-330,-48,42,26,'#F2B01E',-.5,5);E(342,-58,42,26,'#F2B01E',.5,5);});}
export function bow2(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);
 ctx.save();ctx.strokeStyle='#6B3A14';ctx.lineWidth=20;ctx.lineCap='round';ctx.beginPath();ctx.arc(0,0,300,-1.15,1.15);ctx.stroke();
 ctx.strokeStyle='#F2B01E';ctx.lineWidth=7;ctx.beginPath();ctx.arc(0,0,286,-1.05,1.05);ctx.stroke();ctx.restore();
 const tx=Math.cos(1.15)*300,ty=Math.sin(1.15)*300;L(tx,-ty,tx,ty,4,'#FFE9BE');
 L(-190,0,330,0,9,'#8A5A28');P([[330,0],[262,-24],[278,0],[262,24]],'#D9E4EA',4);
 P([[-190,0],[-285,-42],[-255,0],[-285,42]],'#B51E2E',4);D(0,0,24,'#F2B01E',5);});}
export function conch2(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);
 CV([[-190,70],[-150,-90],[30,-170],[190,-90],[230,40],[110,130],[-80,140]],'#FFF6E2');
 CV([[-120,55],[-95,-55],[25,-110],[135,-55],[160,28],[75,88],[-55,92]],'#F6D9A8');
 for(let i=0;i<4;i++){ctx.save();ctx.strokeStyle='#C98A5A';ctx.lineWidth=8;ctx.beginPath();ctx.arc(-30+i*18,5,105-i*20,-1.2,1.5);ctx.stroke();ctx.restore();}
 E(205,28,58,38,'#E8B88A',.4,6);dots(-150,-40,120,-95,7,6,'#F2B01E');goldGlint(40,-90,1);});}
export function lotus2(x,y,s=1,t=0){at(x,y,s,1,()=>{const o=.85+Math.sin(t*1.3)*.12;
 for(let i=-2;i<=2;i++){ctx.save();ctx.rotate(i*.42*o);CV([[0,0],[-58,-120],[0,-245],[58,-120]],i==0?'#FF8FA3':'#F26D8D');CV([[0,-24],[-30,-105],[0,-195],[30,-105]],'#FFD1DC',4);ctx.restore();}
 E(0,-8,105,34,'#B51E2E',0,5);dots(-70,-12,70,-12,7,6,'#FFD968');});}
export function kalasha(x,y,s=1){at(x,y,s,1,()=>{groundShadow(0,8,130,20);
 CV([[-105,0],[-130,-120],[-70,-215],[70,-215],[130,-120],[105,0]],'#C9562E');
 CV([[-78,-18],[-96,-112],[-50,-185],[50,-185],[96,-112],[78,-18]],'#E87A3A');
 E(0,-222,82,30,'#8A3A1E',0,6);D(0,-285,58,'#6B8A3A',6);
 for(let i=-2;i<=2;i++){ctx.save();ctx.rotate(i*.5);CV([[0,-300],[-24,-410],[0,-500],[24,-410]],'#2E7A34');ctx.restore();}
 dots(-92,-95,92,-95,8,7,'#FFD968');dots(-70,-150,70,-150,6,6,'#FFE9BE');goldGlint(-42,-130,.8);});}
export function scripture(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);groundShadow(0,64,260,22,.25);
 for(let i=0;i<3;i++)P([[-270,-38+i*30],[270,-58+i*30],[270,-8+i*30],[-270,12+i*30]],i%2?'#E8C88A':'#F6DFA8');
 L(0,-70,0,52,7,'#B51E2E');D(0,-8,17,'#F2B01E',4);
 for(let r=0;r<2;r++)for(let i=0;i<12;i++)L(-235+i*40,-28+r*34,-212+i*40,-32+r*34,5,'#5A3418',.8);
 D(-270,-8,18,'#8A5A28',5);D(270,-28,18,'#8A5A28',5);});}
export function chakra(x,y,s=1,t=0){at(x,y,s,1,()=>{ctx.rotate(t*2.4);
 D(0,0,150,'rgba(255,180,40,.28)');D(0,0,118,'#F2B01E',8);D(0,0,82,'#FFE9BE',6);D(0,0,34,'#B51E2E',6);
 for(let i=0;i<16;i++){const a=i/16*TAU;P([[Math.cos(a-.09)*112,Math.sin(a-.09)*112],[Math.cos(a)*172,Math.sin(a)*172],[Math.cos(a+.09)*112,Math.sin(a+.09)*112]],'#FFD968',4);}
 for(let i=0;i<8;i++){const a=i/8*TAU;L(Math.cos(a)*36,Math.sin(a)*36,Math.cos(a)*78,Math.sin(a)*78,8,'#B85C08');}
 goldGlint(52,-70,1.1);});}
export function trishul(x,y,s=1){at(x,y,s,1,()=>{L(0,260,0,-260,18,'#8A9AA8');L(0,260,0,-260,7,'#E8F2F8');
 P([[-30,-240],[0,-520],[30,-240]],'#C9D8E4');P([[-18,-270],[0,-455],[18,-270]],'#EAF4FA',4);
 for(const sd of[-1,1]){ctx.save();ctx.strokeStyle='#AFC4D4';ctx.lineWidth=24;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(0,-190);ctx.quadraticCurveTo(sd*150,-190,sd*150,-380);ctx.stroke();ctx.restore();
  P([[sd*150-24,-365],[sd*150,-500],[sd*150+24,-365]],'#C9D8E4');}
 D(0,-150,28,'#F2B01E',5);E(58,-105,34,48,'#C97A2E',.3,5);dots(-16,180,16,180,3,5,'#FFD968');});}
export function gada(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);L(0,300,0,-120,26,'#8A5A28');L(0,300,0,-120,9,'#C98A5A');
 CV([[-95,-110],[-120,-300],[-55,-430],[0,-465],[55,-430],[120,-300],[95,-110]],'#F2B01E');
 CV([[-62,-145],[-80,-290],[-34,-390],[0,-415],[34,-390],[80,-290],[62,-145]],'#FFD968',5);
 for(let i=0;i<5;i++)dots(-78+i*8,-180-i*52,78-i*8,-180-i*52,7,6,'#B85C08');
 D(0,-478,24,'#B51E2E',5);goldGlint(-38,-330,1);});}

// ---------- ATMOSPHERE / LIGHTING / TEXTURES ----------
export function godRays(x,y,t=0,n=7){ctx.save();ctx.globalCompositeOperation='screen';
 for(let i=0;i<n;i++){const a=-.75+i*(1.5/(n-1))+Math.sin(t*.5+i)*.03;
  P([[x,y],[x+Math.sin(a-.07)*1500,y+Math.cos(a-.07)*1500],[x+Math.sin(a+.07)*1500,y+Math.cos(a+.07)*1500]],'rgba(255,225,150,.14)',0);}
 ctx.restore();}
export function dustMotes(t=0,n=44){for(let i=0;i<n;i++){const x=(rnd(i*3)*W+Math.sin(t*.7+i)*36+W)%W,y=(rnd(i*3+1)*1500-t*18*(1+rnd(i))%1500+1500)%1500+80;
 D(x,y,2.5+rnd(i*3+2)*5,'#FFE9BE',0,.35+.35*Math.sin(t*2+i));}}
export function fireflies2(t=0,n=26){for(let i=0;i<n;i++){const x=(rnd(i*5)*W+Math.sin(t*.9+i*2)*70+W)%W,y=500+rnd(i*5+1)*1050+Math.cos(t*1.2+i)*42;
 const g=ctx.createRadialGradient(x,y,1,x,y,34);g.addColorStop(0,'rgba(220,255,150,.95)');g.addColorStop(1,'rgba(220,255,150,0)');ctx.fillStyle=g;ctx.fillRect(x-36,y-36,72,72);D(x,y,4,'#F4FFB0');}}
export function mist(t=0,y=1200){for(let i=0;i<6;i++){const x=((rnd(i*7)*1400+t*26*(i%2?1:-1))%1500+1500)%1500-200;
 E(x,y+i*66,360,44,'#FFFFFF',0,0,.16);E(x+180,y+24+i*66,260,34,'#FFFFFF',0,0,.12);}}
export function petals(t=0,n=34){for(let i=0;i<n;i++){const x=(rnd(i*3)*W+Math.sin(t*1.4+i)*80+t*22)% (W+120)-60,y=(rnd(i*3+1)*1900+t*(46+rnd(i)*50))%2050-60;
 E(x,y,17,9,i%3?'#FFB7C9':'#FF8FA3',t*1.6+i,2,.92);}}
export function rain2(t=0,n=110){ctx.save();ctx.strokeStyle='rgba(210,235,255,.65)';ctx.lineWidth=4;ctx.lineCap='round';
 for(let i=0;i<n;i++){const x=(rnd(i*3)*(W+300)-150+t*130)%(W+300)-150,y=(rnd(i*3+1)*2100+t*980)%2100-100;
  ctx.beginPath();ctx.moveTo(x,y);ctx.lineTo(x-17,y+58);ctx.stroke();}ctx.restore();}
export function snowSparkle(t=0,n=46){for(let i=0;i<n;i++){const x=(rnd(i*3)*W+Math.sin(t+i)*44+W)%W,y=(rnd(i*3+1)*1900+t*64)%2000-40;
 D(x,y,3+rnd(i)*5,'#FFFFFF',0,.85);if(i%5==0)goldGlint(x,y,.45,'#DFF4FF');}}
export function rimGlow(x,y,r,c='rgba(255,210,110,'){const g=ctx.createRadialGradient(x,y,r*.25,x,y,r);g.addColorStop(0,c+'0)');g.addColorStop(.78,c+'.5)');g.addColorStop(1,c+'0)');ctx.fillStyle=g;ctx.fillRect(x-r,y-r,r*2,r*2);}
export function spotlight(x,y,tx,ty,w=260){P([[x-34,y],[x+34,y],[tx+w,ty],[tx-w,ty]],'rgba(255,240,190,.22)',0);
 E(tx,ty,w,w*.24,'rgba(255,240,190,.28)');D(x,y,30,'#FFE9BE',5);}
export function fireGlow(x,y,s=1,t=0){const r=(330+Math.sin(t*7)*26)*s;const g=ctx.createRadialGradient(x,y,10,x,y,r);
 g.addColorStop(0,'rgba(255,190,70,.75)');g.addColorStop(.55,'rgba(232,106,30,.34)');g.addColorStop(1,'rgba(232,106,30,0)');
 ctx.fillStyle=g;ctx.fillRect(x-r,y-r,r*2,r*2);}
export function moonlight(x=800,y=300){godRays(x,y,0,5);rimGlow(x,y,300,'rgba(190,215,255,');}
export function goldGlint(x,y,s=1,c='#FFF3B0'){at(x,y,s,1,()=>{P([[0,-52],[11,-11],[52,0],[11,11],[0,52],[-11,11],[-52,0],[-11,-11]],c,0,.95);D(0,0,9,'#FFFFFF');});}
export function flames2(x,baseY,s=1,t=0){at(x,baseY,s,1,()=>{fireGlow(0,-90,1,t);
 for(let i=-2;i<=2;i++){const h=250-Math.abs(i)*42+Math.sin(t*9+i*2)*34,w=64-Math.abs(i)*8;
  CV([[i*58-w,0],[i*58-w*.55,-h*.55],[i*58+Math.sin(t*7+i)*24,-h],[i*58+w*.55,-h*.5],[i*58+w,0]],i%2?'#E86A1E':'#F28C13',4,.94);
  CV([[i*58-w*.45,0],[i*58,-h*.62],[i*58+w*.45,0]],'#FFD43B',0,.9);}
 E(0,4,190,30,'#5A2408',0,4);});}
export function iceCrystals(x,y,s=1){at(x,y,s,1,()=>{for(let i=-2;i<=2;i++){const h=300-Math.abs(i)*58;
 P([[i*72-48,0],[i*72,-h],[i*72+48,0]],i%2?'#BFE8F8':'#DFF6FF');P([[i*72,0],[i*72,-h],[i*72+48,0]],'#8ED0E8',4,.75);
 L(i*72,-h+26,i*72-20,-70,5,'#FFFFFF',.85);}goldGlint(0,-260,.8,'#EAFBFF');});}
export function waterFoam(x,y,s=1,t=0){at(x,y,s,1,()=>{for(let i=0;i<22;i++){const fx=(rnd(i*3)-.5)*620,fy=(rnd(i*3+1)-.5)*130+Math.sin(t*2+i)*7;
 E(fx,fy,34+rnd(i)*46,13+rnd(i*2)*10,'#FFFFFF',0,0,.72);}dots(-260,0,260,0,13,6,'#DFF7FA',.8);});}

// ---------- ORNAMENTS / DRESSES ----------
export function mukut(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);
 for(let i=0;i<4;i++){const w=210-i*38,yy=-i*78;CV([[-w/2,-yy*0-i*0],[w/2,0],[w/2-22,-86],[-w/2+22,-86]].map(p=>[p[0],p[1]-i*78]),i%2?'#F2B01E':'#FFD968');
  dots(-w/2+26,-i*78-42,w/2-26,-i*78-42,7-i,7,i%2?'#B51E2E':'#0E7C7B');}
 D(0,-352,30,'#B51E2E',6);goldGlint(0,-352,.8);
 for(const sd of[-1,1]){E(sd*118,-28,22,52,'#F2B01E',sd*.25,5);D(sd*118,32,12,'#B51E2E',4);}});}
export function necklaces(x,y,s=1){at(x,y,s,1,()=>{for(let i=0;i<3;i++){ctx.save();ctx.strokeStyle=i==1?'#FFE9BE':'#F2B01E';ctx.lineWidth=13-i*2;
 ctx.beginPath();ctx.arc(0,-66,86+i*42,.25,Math.PI-.25);ctx.stroke();ctx.restore();
 for(let j=0;j<7;j++){const a=.45+j*(Math.PI-.9)/6;D(Math.cos(a)*(86+i*42),-66+Math.sin(a)*(86+i*42),9,i%2?'#B51E2E':'#0E7C7B',3);}}
 D(0,118,24,'#B51E2E',5);goldGlint(0,118,.65);});}
export function armlet(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);E(0,0,58,30,'#F2B01E',0,6);E(0,0,40,18,'#FFD968',0,4);
 dots(-42,0,42,0,5,6,'#B51E2E');D(0,30,13,'#0E7C7B',4);});}
export function earring(x,y,s=1){at(x,y,s,1,()=>{D(0,0,17,'#F2B01E',5);L(0,14,0,58,6,'#F2B01E');
 CV([[-30,58],[30,58],[16,128],[-16,128]],'#FFD968');dots(-18,92,18,92,3,6,'#B51E2E');D(0,146,12,'#FFE9BE',4);});}
export function flowerGarland(x,y,s=1,t=0){at(x,y,s,1,()=>{for(let i=0;i<=16;i++){const a=.25+i*(Math.PI-.5)/16;
 const gx=Math.cos(a)*128,gy=-70+Math.sin(a)*210+Math.sin(t*2+i)*3;D(gx,gy,21,i%2?'#F28C13':'#FFD43B',4);D(gx,gy,8,'#B51E2E');}
 lotus2(0,158,.42,t);});}
export function bangles(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);for(let i=0;i<5;i++){E(0,i*24-48,52,20,['#B51E2E','#F2B01E','#0E7C7B','#FFD43B','#B51E2E'][i],0,5);}});}
export function dhoti(x,y,s=1,c='#FFE9BE',border='#B51E2E'){at(x,y,s,1,()=>{
 CV([[-105,-190],[105,-190],[135,150],[42,205],[-18,60],[-72,205],[-140,140]],c);
 P([[-140,140],[-72,205],[-58,168],[-122,112]],border,4);P([[135,150],[42,205],[30,166],[112,118]],border,4);
 for(let i=-2;i<=2;i++)L(i*38,-178,i*48,150,5,'#C98A5A',.75);
 P([[-112,-218],[112,-218],[105,-168],[-105,-168]],border);dots(-88,-193,88,-193,7,6,'#FFD968');});}
export function sari(x,y,s=1,c='#B51E2E'){at(x,y,s,1,()=>{
 CV([[-88,-260],[82,-260],[128,190],[55,235],[-95,225],[-132,120]],c);
 CV([[-88,-260],[92,-210],[40,-40],[-58,60],[-105,-90]],'#E8930C',5,.92);
 P([[-132,120],[-95,225],[55,235],[70,192],[-82,182],[-112,96]],'#F2B01E',4);
 for(let i=0;i<6;i++)dots(-80+i*8,-120+i*48,70-i*4,-80+i*48,5,5,'#FFE9BE',.8);
 P([[-92,-282],[88,-282],[82,-242],[-86,-242]],'#F2B01E');});}
export function armour(x,y,s=1){at(x,y,s,1,()=>{
 CV([[-118,-250],[118,-250],[142,90],[70,170],[-70,170],[-142,90]],'#8A9AA8');
 for(let r=0;r<6;r++)for(let i=0;i<5;i++){const sx=-92+i*46+(r%2)*22,sy=-205+r*56;
  ctx.save();ctx.strokeStyle='#5E748E';ctx.lineWidth=6;ctx.beginPath();ctx.arc(sx,sy,27,0,Math.PI);ctx.stroke();ctx.restore();D(sx,sy+8,5,'#FFD968');}
 D(0,-118,42,'#F2B01E',6);D(0,-118,20,'#B51E2E',4);P([[-126,132],[126,132],[104,190],[-104,190]],'#6B3A14');dots(-88,161,88,161,7,6,'#FFD968');});}
export function tigerSkin(x,y,s=1){at(x,y,s,1,()=>{
 CV([[-115,-180],[115,-180],[140,150],[40,205],[-30,70],[-80,205],[-145,130]],'#E8930C');
 for(let i=0;i<9;i++){const sx=-95+rnd(i*3)*190,sy=-130+rnd(i*3+1)*280;L(sx,sy,sx+42,sy+26,11,'#2A1206',.85);}
 P([[-120,-208],[120,-208],[112,-162],[-112,-162]],'#38190A');dots(-88,-185,88,-185,7,5,'#FFE9BE');});}
export function royalRobe(x,y,s=1,c='#5E2A7A'){at(x,y,s,1,()=>{
 CV([[-105,-270],[105,-270],[150,210],[60,250],[-70,245],[-150,190]],c);
 CV([[-105,-270],[-18,-270],[-38,230],[-105,210]],'#F2B01E',5,.9);CV([[105,-270],[24,-270],[48,235],[112,205]],'#F2B01E',5,.9);
 for(let i=0;i<8;i++)D(-58+(i%2)*116,-180+Math.floor(i/2)*96,13,'#FFD968',3);
 P([[-150,190],[-70,245],[60,250],[150,210],[138,168],[48,205],[-62,202],[-136,150]],'#B51E2E',4);});}

// ---------- ANIMALS ----------
export function elephant2(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{groundShadow(0,10,330,34);
 for(const lx of[-170,-80,110,195]){P([[lx-38,-250],[lx+38,-250],[lx+30,0],[lx-32,0]],'#7E8FA6');dots(lx-24,-28,lx+24,-28,3,7,'#FFE9BE');}
 CV([[-270,-430],[-180,-590],[150,-610],[285,-500],[270,-300],[120,-225],[-180,-235],[-285,-320]],'#93A8BC');
 CV([[-120,-560],[30,-585],[90,-450],[20,-300],[-105,-330],[-150,-460]],'#B9C9D8'); // ear
 ctx.save();ctx.strokeStyle='#7E8FA6';ctx.lineWidth=52;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(270,-470);
 ctx.quadraticCurveTo(390,-390+Math.sin(t*2)*18,355,-180);ctx.stroke();ctx.restore();
 CV([[300,-405],[430,-350],[405,-300],[295,-330]],'#FFF6E2'); // tusk
 D(205,-500,17,'#1A1A1E');D(211,-507,6,'#FFFFFF');
 P([[-150,-600],[130,-610],[105,-430],[-125,-425]],'#B51E2E');dots(-110,-520,95,-525,7,8,'#FFD968');
 CV([[-95,-610],[75,-615],[35,-735],[-55,-730]],'#F2B01E');L(-275,-480,-335,-220+Math.sin(t*3)*20,13,'#5E748E');});}
export function peacock2(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{groundShadow(0,8,210,24);
 for(let i=-4;i<=4;i++){const a=-Math.PI/2+i*.3+Math.sin(t*1.5+i)*.02;
  L(-30,-190,-30+Math.cos(a)*390,-190+Math.sin(a)*390,10,'#0E7C7B');
  const ex=-30+Math.cos(a)*405,ey=-190+Math.sin(a)*405;E(ex,ey,42,58,'#12A5A0',a+Math.PI/2,5);E(ex,ey,24,36,'#F2B01E',a+Math.PI/2);E(ex,ey,13,22,'#243B8A',a+Math.PI/2);}
 CV([[-95,-205],[75,-250],[130,-120],[55,-25],[-75,-35],[-125,-125]],'#1450A0');
 CV([[70,-235],[105,-390],[165,-430],[205,-385],[150,-300],[115,-190]],'#12A5A0');
 D(168,-402,42,'#12A5A0',5);P([[202,-408],[262,-390],[204,-372]],'#F2B01E',4);D(178,-412,9,'#1A1A1E');
 for(let i=-1;i<=1;i++){L(168,-440,168+i*34,-505,5,'#1450A0');D(168+i*34,-515,13,'#F2B01E',3);}
 L(-20,-30,-28,0,8,'#6B3A14');L(42,-28,52,0,8,'#6B3A14');});}
export function naga(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{groundShadow(0,12,300,30);
 for(let i=0;i<3;i++)E(0,-38-i*62,255-i*52,58,i%2?'#2E7A4A':'#3E9A5A',0,6);
 ctx.save();ctx.strokeStyle='#2E7A4A';ctx.lineWidth=72;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(60,-170);
 ctx.quadraticCurveTo(150,-360+Math.sin(t*2)*16,105,-520);ctx.stroke();ctx.restore();
 CV([[105,-520],[-20,-700],[105,-790],[235,-690]],'#3E9A5A');CV([[105,-565],[35,-685],[105,-740],[178,-682]],'#BFE8B0',5);
 E(105,-610,62,78,'#E8C88A',0,6);D(82,-635,10,'#B51E2E');D(128,-635,10,'#B51E2E');
 P([[88,-565],[122,-565],[105,-520]],'#B51E2E',4);L(105,-520,105,-455,7,'#D62839');L(105,-455,82,-420,6,'#D62839');L(105,-455,128,-420,6,'#D62839');
 dots(-180,-90,180,-90,9,7,'#FFD968');});}
export function lion2(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{groundShadow(0,10,320,32);
 for(const lx of[-180,-95,130,205])P([[lx-36,-230],[lx+36,-230],[lx+30,0],[lx-34,0]],'#C97A2E');
 CV([[-260,-400],[-140,-520],[190,-520],[285,-410],[240,-240],[60,-195],[-190,-210],[-275,-300]],'#E8930C');
 for(let i=0;i<18;i++){const a=i/18*TAU;E(255+Math.cos(a)*128,-430+Math.sin(a)*128,58,78,i%2?'#8A3A0E':'#B85C08',a,4);}
 D(255,-430,104,'#F2B25C',6);D(218,-462,13,'#1A1A1E');D(292,-462,13,'#1A1A1E');
 P([[238,-415],[272,-415],[255,-388]],'#7E2A1E',4);ctx.save();ctx.strokeStyle='#7E2A1E';ctx.lineWidth=7;ctx.beginPath();ctx.arc(255,-382,38,.25,Math.PI-.25);ctx.stroke();ctx.restore();
 L(-260,-430,-370,-250+Math.sin(t*3)*24,16,'#C97A2E');D(-372,-238+Math.sin(t*3)*24,30,'#8A3A0E',5);});}
export function horse2(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const run=Math.sin(t*7)*22;groundShadow(0,10,300,28);
 for(const[lx,ph]of[[-175,0],[-105,2],[135,1],[205,3]]){L(lx,-225,lx+Math.sin(t*7+ph)*46,-105,34,'#8A5A34');L(lx+Math.sin(t*7+ph)*46,-105,lx+Math.cos(t*7+ph)*58,-6,26,'#7A4A28');}
 CV([[-255,-405],[-130,-500],[185,-495],[275,-405],[225,-245],[40,-205],[-190,-220],[-270,-310]],'#A86834');
 CV([[185,-470],[275,-650],[365,-665],[395,-590],[300,-500],[245,-350]],'#A86834');
 P([[360,-655],[455,-610],[430,-545],[350,-565]],'#B87A42');D(372,-622,12,'#1A1A1E');E(425,-575,17,12,'#5A3418',.4);
 for(let i=0;i<7;i++)L(255-i*8,-650+i*34,185-i*10,-585+i*36+run*.3,17,'#2A1206');
 P([[300,-665],[330,-735],[355,-660]],'#8A5A34');L(-255,-455,-355,-235+run,24,'#2A1206');
 P([[-105,-495],[95,-500],[75,-345],[-85,-340]],'#B51E2E');dots(-70,-420,65,-422,6,7,'#FFD968');});}
export function monkey2(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{groundShadow(0,8,170,22);
 ctx.save();ctx.strokeStyle='#7A4A28';ctx.lineWidth=20;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(-75,-210);
 ctx.quadraticCurveTo(-250,-260,-215,-470+Math.sin(t*3)*24);ctx.stroke();ctx.restore();
 L(-45,-190,-105,-8,42,'#8A5A34');L(55,-190,125,-20,42,'#8A5A34');
 CV([[-105,-430],[95,-430],[125,-190],[55,-105],[-70,-110],[-125,-250]],'#9A6A42');
 E(0,-285,72,105,'#E8C8A8',0,5);
 L(-88,-385,-205,-285+Math.sin(t*4)*18,38,'#8A5A34');L(88,-385,205,-470+Math.sin(t*4+2)*18,38,'#8A5A34');
 D(0,-520,92,'#9A6A42',6);E(0,-495,66,58,'#F2D8B8',0,5);D(-88,-525,30,'#E8C8A8',5);D(88,-525,30,'#E8C8A8',5);
 D(-28,-535,11,'#1A1A1E');D(28,-535,11,'#1A1A1E');E(0,-472,30,16,'#C98A6A',0,4);
 P([[-78,-205],[78,-205],[95,-105],[-95,-105]],'#E8930C');dots(-60,-155,60,-155,5,6,'#B51E2E');});}
export function cow2(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{groundShadow(0,10,310,30);
 for(const lx of[-185,-100,125,200])P([[lx-32,-235],[lx+32,-235],[lx+27,0],[lx-29,0]],'#EFE6D8');
 CV([[-265,-415],[-140,-520],[195,-515],[280,-420],[235,-250],[45,-205],[-195,-215],[-275,-310]],'#FFF6E8');
 E(-95,-390,92,66,'#C98A5A',.4,4,.9);E(105,-300,70,48,'#C98A5A',-.3,4,.9);
 CV([[205,-475],[300,-600],[390,-590],[405,-485],[320,-395],[245,-330]],'#FFF6E8');
 E(365,-478,52,42,'#F2B8C6',.2,5);D(345,-482,8,'#7E2A3E');D(385,-478,8,'#7E2A3E');D(318,-548,12,'#1A1A1E');
 for(const sd of[-1,1]){ctx.save();ctx.strokeStyle='#E8D8B8';ctx.lineWidth=20;ctx.lineCap='round';ctx.beginPath();
  ctx.moveTo(275+sd*28,-590);ctx.quadraticCurveTo(275+sd*105,-660,275+sd*125,-575);ctx.stroke();ctx.restore();}
 E(225,-565,42,24,'#F2D8C8',-.6,5);D(285,-650,24,'#E8930C',5);
 L(285,-625,285,-520,7,'#B51E2E');D(285,-500,19,'#F2B01E',4);
 L(-265,-450,-340,-210+Math.sin(t*3)*20,14,'#EFE6D8');E(-342,-195+Math.sin(t*3)*20,24,42,'#5A3418',0,4);});}
export function deer2(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{groundShadow(0,8,270,26);
 for(const lx of[-165,-95,120,185]){L(lx,-230,lx-8,-8,27,'#A86834');E(lx-8,-4,24,11,'#38190A');}
 CV([[-240,-400],[-120,-495],[180,-490],[260,-405],[215,-245],[35,-205],[-180,-215],[-250,-305]],'#C98A4A');
 for(let i=0;i<16;i++)D(-170+rnd(i*3)*330,-440+rnd(i*3+1)*190,10,'#FFF3D8',0,.9);
 CV([[175,-460],[255,-640],[340,-660],[370,-585],[285,-495],[230,-350]],'#C98A4A');
 P([[335,-650],[425,-610],[405,-545],[330,-562]],'#D9A05E');D(348,-618,11,'#1A1A1E');E(398,-572,15,11,'#38190A',.4);
 for(const sd of[0,1]){const bx=300+sd*36;L(bx,-655,bx-38,-810,11,'#7A5A38');
  L(bx-18,-735,bx-82,-790,8,'#7A5A38');L(bx-30,-775,bx-88,-855,8,'#7A5A38');L(bx-12,-705,bx+34,-780,8,'#7A5A38');}
 E(255,-625,40,20,'#E8C8A8',-.7,4);L(-240,-440,-320,-300+Math.sin(t*4)*14,18,'#A86834');});}

// ---------- FIGURES ----------
function hand(x,y,s=1,flip=1){at(x,y,s,flip,()=>{E(0,0,30,36,'#E59A4E',0,5);
 for(let i=0;i<4;i++)L(12+i*3,-24+i*13,52,-34+i*17,10,'#E59A4E');L(-8,24,30,48,10,'#E59A4E');});}
function faceProfile(x,y,s=1,skin='#E59A4E',mood='calm'){at(x,y,s,1,()=>{
 CV([[-72,-105],[28,-128],[78,-72],[92,-18],[74,8],[86,34],[58,58],[66,92],[18,132],[-58,118],[-92,30],[-88,-55]],skin);
 E(-28,-8,24,34,skin,0,5);E(-28,-8,11,18,'#C96F2E');
 // almond eye + brow
 CV([[8,-48],[52,-58],[72,-42],[48,-26],[14,-30]],'#FFFFFF',4);D(46,-42,10,'#1A1A1E');D(50,-46,3,'#FFFFFF');
 L(2,-72,66,-82,11,'#2A1206');
 if(mood==='angry'){L(0,-88,68,-66,12,'#2A1206');}
 // lips / chin line
 ctx.save();ctx.strokeStyle='#8A2A2A';ctx.lineWidth=7;ctx.lineCap='round';ctx.beginPath();
 if(mood==='speak'){ctx.arc(66,58,17,.2,2.4);}else{ctx.moveTo(48,66);ctx.quadraticCurveTo(68,74,82,60);}ctx.stroke();ctx.restore();
 // tilak
 L(42,-112,50,-72,9,'#FFF6E2');L(58,-110,62,-74,7,'#F28C13');});}
export function detailedPuppet(o={}){const{x=540,y=1450,s=1,flip=1,t=0,skin='#E59A4E',dress='dhoti',mood='calm',arm=0}=o;
 at(x,y,s,flip,()=>{const bob=Math.sin(t*2.2)*9;ctx.translate(0,bob);groundShadow(0,18-bob,235,30);
 rimGlow(0,-520,560);
 // legs + feet
 L(-42,-330,-88,-95,58,skin);L(-88,-95,-72,-8,46,skin);E(-38,2,58,19,skin,0,5);
 L(52,-330,118,-150,58,skin);L(118,-150,88,-18,46,skin);E(122,-8,58,19,skin,0,5);
 for(let i=0;i<4;i++){D(8+i*15,4,7,skin,3);D(168-i*4,-10+i*2,7,skin,3);}
 // dress
 if(dress==='sari')sari(0,-300,1.05);else if(dress==='armour'){dhoti(0,-300,1,'#7E2A1E','#F2B01E');}
 else if(dress==='tiger')tigerSkin(0,-300,1);else if(dress==='robe')royalRobe(0,-300,.95);
 else dhoti(0,-300,1);
 // torso
 CV([[-92,-690],[88,-690],[112,-430],[62,-330],[-66,-330],[-112,-460]],skin);
 if(dress==='armour')armour(0,-470,.92);
 else{ // sacred thread + chest detail
  L(-72,-660,78,-420,10,'#FFF6E2');L(-58,-672,92,-438,7,'#F2B01E');
  ctx.save();ctx.strokeStyle='#B86A34';ctx.lineWidth=6;ctx.beginPath();ctx.arc(28,-585,52,.3,2.4);ctx.stroke();ctx.restore();}
 necklaces(0,-650,.82);flowerGarland(0,-640,.78,t);
 // back arm
 L(-78,-640,-185,-470,48,skin);L(-185,-470,-150,-300,40,skin);hand(-138,-282,.9,-1);armlet(-132,-548,.85,.7);bangles(-162,-352,.72,.4);
 // front arm (raised by arm 0..1)
 const ex=lerp(185,225,arm),ey=lerp(-455,-650,arm),hx=lerp(150,300,arm),hy=lerp(-285,-760,arm);
 L(82,-640,ex,ey,50,skin);L(ex,ey,hx,hy,42,skin);hand(hx+18,hy-8,1,1);armlet(132,-560,.88,-.6);bangles(lerp(168,262,arm),lerp(-368,-705,arm),.75,-.5);
 // head + hair + crown
 L(0,-700,4,-790,54,skin);
 CV([[-96,-1010],[-30,-1085],[70,-1055],[92,-950],[55,-855],[-45,-845],[-98,-925]],'#241207'); // hair mass
 for(let i=0;i<7;i++)L(-78+i*24,-1045+((i*29)%50),-62+i*22,-900,5,'#5A3418',.8);
 D(-58,-1062,42,'#241207',5); // bun
 faceProfile(18,-945,1,skin,mood);
 earring(-8,-925,.85);
 if(o.crown!==false)mukut(2,-1038,.92,-.06);
 });}
export function rishi(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const bob=Math.sin(t*1.8)*6;ctx.translate(0,bob);groundShadow(0,16-bob,215,28);
 rimGlow(0,-500,500,'rgba(255,240,200,');
 L(-38,-320,-82,-90,54,'#C98A5A');L(-82,-90,-66,-8,44,'#C98A5A');E(-32,2,54,18,'#C98A5A',0,5);
 L(48,-320,112,-145,54,'#C98A5A');L(112,-145,84,-16,44,'#C98A5A');E(118,-6,54,18,'#C98A5A',0,5);
 dhoti(0,-295,.95,'#F28C13','#7E2A1E');
 CV([[-88,-680],[84,-680],[106,-425],[58,-325],[-62,-325],[-106,-450]],'#D9A05E');
 L(-68,-650,72,-415,10,'#FFF6E2');necklaces(0,-645,.7);
 // arms: one holding kamandalu, one blessing
 L(-74,-630,-180,-465,46,'#D9A05E');L(-180,-465,-155,-300,38,'#D9A05E');hand(-143,-282,.85,-1);
 kalasha(-150,-205,.52);
 L(78,-630,195,-560,48,'#D9A05E');L(195,-560,235,-725,40,'#D9A05E');hand(248,-742,1,1);bangles(218,-655,.7,-.4);
 L(0,-690,4,-780,52,'#D9A05E');
 // white hair + long beard
 CV([[-100,-1005],[-25,-1080],[78,-1045],[96,-930],[60,-840],[-50,-835],[-102,-920]],'#EFE8DA');
 faceProfile(18,-935,1,'#D9A05E','calm');
 CV([[-28,-875],[62,-860],[78,-700],[35,-560],[-8,-690],[-42,-800]],'#F6F0E2');
 for(let i=0;i<6;i++)L(-18+i*16,-845,2+i*9,-625-((i*37)%70),5,'#C9BCA2',.85);
 D(-52,-1058,44,'#EFE8DA',5);L(-52,-1100,-40,-1165,9,'#EFE8DA');
 // staff
 L(-235,-30,-205,-880,15,'#6B3A14');D(-203,-895,20,'#F2B01E',4);});}
export function demon(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const bob=Math.sin(t*2.6)*11;ctx.translate(0,bob);groundShadow(0,20-bob,280,34);
 rimGlow(0,-540,620,'rgba(255,90,40,');
 L(-55,-340,-120,-95,76,'#5E7A3A');L(-120,-95,-96,-8,60,'#5E7A3A');
 for(let i=0;i<4;i++)P([[-58+i*26,8],[-42+i*26,-22],[-28+i*26,8]],'#FFF6E2',4);
 L(62,-340,150,-160,76,'#5E7A3A');L(150,-160,112,-16,60,'#5E7A3A');
 for(let i=0;i<4;i++)P([[112+i*26,4],[128+i*26,-26],[142+i*26,4]],'#FFF6E2',4);
 tigerSkin(0,-305,1.12);
 CV([[-135,-720],[130,-720],[160,-430],[85,-330],[-90,-330],[-158,-470]],'#6E8A44');
 armour(0,-500,1.02);
 L(-118,-660,-255,-480,66,'#6E8A44');L(-255,-480,-205,-295,54,'#6E8A44');hand(-190,-272,1.15,-1);armlet(-185,-568,1,.7);
 L(118,-660,255,-610,66,'#6E8A44');L(255,-610,330,-790,54,'#6E8A44');hand(348,-808,1.15,1);gada(385,-760,.78,.5);
 L(0,-725,5,-815,72,'#6E8A44');
 CV([[-125,-1040],[-35,-1125],[95,-1090],[125,-955],[70,-850],[-65,-845],[-130,-940]],'#160B06');
 faceProfile(24,-970,1.12,'#7E9A52','angry');
 // horns, fangs, red eye glow
 for(const sd of[-1,1]){ctx.save();ctx.strokeStyle='#E8D8B8';ctx.lineWidth=30;ctx.lineCap='round';ctx.beginPath();
  ctx.moveTo(sd*58,-1075);ctx.quadraticCurveTo(sd*175,-1140,sd*150,-1265);ctx.stroke();ctx.restore();}
 P([[72,-905],[102,-898],[84,-838]],'#FFFFFF',4);P([[38,-892],[62,-890],[50,-842]],'#FFFFFF',4);
 D(78,-1018,15,'#FF2A1E');rimGlow(78,-1018,72,'rgba(255,40,30,');
 mukut(0,-1085,.8,-.05);necklaces(0,-675,.9);});}
export const KIT2_COUNT=62;
```

### kit3.js
```js
// Mythic Puppet V6 kit3 — detailed original modelled components part 2 (2026-12-17).
// Buildings, garlands, gold murti, Ram bow, sky shades, realistic fire, shadows,
// weapons, Himalaya, soldiers, Vishnu/Lakshmi/Brahma, serpents, flowers, mandir,
// diya, singhasan, aura, moon, moving eyes, trees, stones, seasons, water, Nandi, Surya.
// All shapes original code-drawn; technique/format only, no copied art/branding.
import { ctx, W, H, lerp, rnd, TAU } from './lib.js';
import { MP } from './kit.js';
import * as K2 from './kit2.js';
const INK='#2A1206';
function P(pts,fill,sw=6,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(pts[0][0],pts[0][1]);for(let i=1;i<pts.length;i++)ctx.lineTo(pts[i][0],pts[i][1]);ctx.closePath();ctx.fillStyle=fill;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.lineJoin='round';ctx.stroke();}ctx.restore();}
function CV(pts,fill,sw=6,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();const m=(x,y)=>[(x[0]+y[0])/2,(x[1]+y[1])/2];let s=m(pts[pts.length-1],pts[0]);ctx.moveTo(s[0],s[1]);for(let i=0;i<pts.length;i++){const n=m(pts[i],pts[(i+1)%pts.length]);ctx.quadraticCurveTo(pts[i][0],pts[i][1],n[0],n[1]);}ctx.closePath();ctx.fillStyle=fill;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.lineJoin='round';ctx.stroke();}ctx.restore();}
function D(x,y,r,f,sw=0,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.arc(x,y,r,0,TAU);ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.stroke();}ctx.restore();}
function E(x,y,rx,ry,f,rot=0,sw=0,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.ellipse(x,y,rx,ry,rot,0,TAU);ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.stroke();}ctx.restore();}
function L(x1,y1,x2,y2,w,c,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.strokeStyle=c;ctx.lineWidth=w;ctx.lineCap='round';ctx.stroke();ctx.restore();}
function dots(x1,y1,x2,y2,n,r=4,c='#FFE9BE',a=.9){for(let i=0;i<n;i++){const u=n==1?.5:i/(n-1);D(lerp(x1,x2,u),lerp(y1,y2,u),r,c,0,a);}}
function grad(y0,y1,stops){const g=ctx.createLinearGradient(0,y0,0,y1);stops.forEach(s=>g.addColorStop(s[0],s[1]));return g;}
function at(x,y,s,flip,fn){ctx.save();ctx.translate(x,y);ctx.scale(s*flip,s);fn();ctx.restore();}
function arch(x,y,w,h,fill='#38190A'){CV([[x-w/2,y],[x-w/2,y-h*.72],[x,y-h],[x+w/2,y-h*.72],[x+w/2,y]],fill,5);}
function dome(x,y,r,c='#F2B01E'){ctx.save();ctx.beginPath();ctx.arc(x,y,r,Math.PI,0);ctx.closePath();ctx.fillStyle=c;ctx.fill();ctx.strokeStyle=INK;ctx.lineWidth=6;ctx.stroke();ctx.restore();L(x,y-r,x,y-r-58,8,INK);D(x,y-r-70,14,'#FFD968',4);}
function windowRow(x,y,n,dx,c='#FFE9BE'){for(let i=0;i<n;i++){arch(x+i*dx,y,54,96,c);L(x+i*dx,y-88,x+i*dx,y-8,4,'#B85C08');}}

// ---------- SKY SHADES / SURYA / MOON ----------
export function skyShades(kind='dawn',t=0){
 const pal={dawn:['#FFF0D0','#FFB36B','#C95A6E'],day:['#FFF8DC','#9AD6EE','#3A8FB8'],dusk:['#FFD98A','#F07A3A','#4E2A5E'],
  night:['#24335E','#101A38','#050814'],storm:['#B8B2CC','#655E86','#241E38'],fire:['#FFE3A0','#E86A1E','#4E0E06']}[kind]||['#FFF0D0','#FFB36B','#C95A6E'];
 ctx.fillStyle=grad(0,H,[[0,pal[0]],[.48,pal[1]],[1,pal[2]]]);ctx.fillRect(-300,-300,W+600,H+600);
 if(kind==='night')for(let i=0;i<130;i++)D(rnd(i*3)*W,rnd(i*3+1)*1050,1.6+rnd(i)*3.2,'#FFF8E1',0,.45+.55*Math.abs(Math.sin(t*1.7+i)));
 if(kind==='fire')for(let i=0;i<70;i++){const x=rnd(i*3)*W,y=(rnd(i*3+1)*1700-t*(60+rnd(i)*90)%1700+1700)%1700;D(x,y,3+rnd(i)*5,'#FFB52E',0,.8);}
 const sx=kind==='dusk'?800:kind==='dawn'?280:540,sy=kind==='day'?320:560;
 if(kind!=='night'&&kind!=='storm')suryaDisc(sx,sy,1,t);
 if(kind==='storm')for(let i=0;i<6;i++)E(90+i*200,130+((i*71)%90),210,76,'#332C4C',0,0,.86);
 for(let i=0;i<5;i++){const cx=((rnd(i*7)*1400+t*14*(i%3+1))%1400)-160,cy=170+rnd(i*7+1)*400,s=.7+rnd(i)*.8;
  ctx.save();ctx.globalAlpha=kind==='night'?.22:.5;E(cx,cy,125*s,42*s,'#FFFFFF');E(cx-72*s,cy+16*s,82*s,34*s,'#FFFFFF');E(cx+82*s,cy+14*s,92*s,36*s,'#FFFFFF');ctx.restore();}
}
export function suryaDisc(x,y,s=1,t=0){at(x,y,s,1,()=>{
 const g=ctx.createRadialGradient(0,0,20,0,0,460);g.addColorStop(0,'rgba(255,244,190,.95)');g.addColorStop(.45,'rgba(255,190,70,.5)');g.addColorStop(1,'rgba(255,150,40,0)');
 ctx.fillStyle=g;ctx.fillRect(-480,-480,960,960);
 for(let i=0;i<16;i++){const a=i/16*TAU+t*.12,r1=118,r2=178+Math.sin(t*2+i)*16;
  L(Math.cos(a)*r1,Math.sin(a)*r1,Math.cos(a)*r2,Math.sin(a)*r2,9,'#F28C13',.85);}
 D(0,0,104,'#FFC93B',7);D(0,0,80,'#FFE9A8');D(-26,-26,20,'#FFF8DC',0,.8);});}
export function moonDisc(x,y,s=1,t=0){at(x,y,s,1,()=>{
 const g=ctx.createRadialGradient(0,0,20,0,0,380);g.addColorStop(0,'rgba(220,235,255,.8)');g.addColorStop(1,'rgba(160,190,255,0)');
 ctx.fillStyle=g;ctx.fillRect(-400,-400,800,800);
 D(0,0,96,'#F6EBC8',7);D(34,-24,82,'rgba(120,140,190,.55)');
 for(let i=0;i<7;i++)D(-46+rnd(i*3)*78,-48+rnd(i*3+1)*96,7+rnd(i)*12,'#D8C9A0',0,.75);
 K2.goldGlint(-58,42,.55,'#FFFFFF');});}
export function auraLight(x,y,s=1,t=0,c='255,214,110'){at(x,y,s,1,()=>{
 ctx.save();ctx.globalCompositeOperation='screen';
 for(let i=0;i<18;i++){const a=i/18*TAU+t*.22,len=340+Math.sin(t*2.4+i*1.7)*70;
  P([[Math.cos(a)*70,Math.sin(a)*70],[Math.cos(a+.07)*len,Math.sin(a+.07)*len],[Math.cos(a-.07)*len,Math.sin(a-.07)*len]],`rgba(${c},.20)`,0);}
 for(let r=0;r<3;r++){ctx.beginPath();ctx.arc(0,0,150+r*72+Math.sin(t*2+r)*12,0,TAU);
  ctx.strokeStyle=`rgba(${c},${.55-r*.14})`;ctx.lineWidth=10-r*2;ctx.stroke();}
 const g=ctx.createRadialGradient(0,0,10,0,0,430);g.addColorStop(0,`rgba(${c},.75)`);g.addColorStop(1,`rgba(${c},0)`);
 ctx.fillStyle=g;ctx.fillRect(-450,-450,900,900);ctx.restore();});}

// ---------- SHADOWS ----------
export function longShadow(x,y,len=520,ang=.5,a=.32){at(x,y,1,1,()=>{ctx.rotate(ang);
 E(len/2,0,len/2,44,'#140802',0,0,a);E(len*.32,0,len*.32,26,'#140802',0,0,a*.7);});}
export function contactShadow(x,y,rx=220,a=.42){E(x,y,rx,rx*.14,'#140802',0,0,a);E(x,y,rx*.62,rx*.09,'#140802',0,0,a*.75);}
export function silhouetteFigure(x,y,s=1,flip=1){at(x,y,s,flip,()=>{
 CV([[-70,-760],[60,-780],[92,-560],[55,-300],[95,-40],[30,-40],[5,-300],[-45,-40],[-105,-40],[-70,-330],[-115,-560]],'#160B06',0,.96);
 D(8,-855,92,'#160B06',0,.96);P([[-52,-930],[58,-930],[8,-1090]],'#160B06',0,.96);
 L(70,-640,230,-430,44,'#160B06',.96);L(-72,-640,-205,-470,44,'#160B06',.96);});}

// ---------- REALISTIC FIRE ----------
export function realFire(x,baseY,s=1,t=0,w=1){at(x,baseY,s,1,()=>{
 K2.fireGlow(0,-150,1.25*w,t);
 // logs + coals
 L(-190*w,-18,170*w,-52,34,'#3A1C08');L(-160*w,-58,195*w,-16,30,'#54300F');L(-90*w,-84,120*w,-78,24,'#2A1206');
 for(let i=0;i<26;i++)D((rnd(i*3)-.5)*330*w,-24-rnd(i*3+1)*46,8+rnd(i)*13,i%3?'#FF6A1E':'#FFC93B',0,.95);
 // layered flickering flame tongues (outer red -> orange -> yellow -> white core)
 const layers=[['#C22E12',330,.82],['#F26A16',262,.9],['#FFB52E',196,.95],['#FFE9A8',132,1],['#FFF8E8',74,1]];
 layers.forEach(([c,hgt,al],li)=>{
  for(let i=-3;i<=3;i++){const fx=i*58*w*(1-li*.1),fh=hgt*(1-Math.abs(i)*.13)*(1+Math.sin(t*9+i*2.1+li)*.14);
   const lean=Math.sin(t*5.2+i*1.4)*36+Math.sin(t*11+i)*10;
   CV([[fx-52*w,0],[fx-34*w,-fh*.42],[fx+lean*.4,-fh*.78],[fx+lean,-fh],[fx+30*w,-fh*.55],[fx+52*w,-fh*.18]],c,0,al);}});
 // embers + smoke
 for(let i=0;i<44;i++){const u=((rnd(i*3)+t*(.14+rnd(i)*.2))%1),ex=(rnd(i*5)-.5)*340*w+Math.sin(t*3+i)*44*u,ey=-60-u*620;
  D(ex,ey,2.5+rnd(i)*5,i%4?'#FFB52E':'#FFE9A8',0,1-u);}
 for(let i=0;i<9;i++){const u=((rnd(i*7)+t*.07)%1);E(Math.sin(t+i)*60+u*130,-430-u*520,70+u*150,42+u*70,'#4A4038',0,0,.20*(1-u));}
});}
export function fireWall(y=1500,t=0){for(let i=0;i<7;i++)realFire(60+i*165,y,.72+((i*37)%40)/100,t+i*1.7,1.15);}

// ---------- BUILDINGS ----------
export function palaceComplex(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,12,520);
 P([[-520,0],[520,0],[520,-430],[-520,-430]],'#D98A52');P([[-560,-430],[560,-430],[500,-500],[-500,-500]],'#7E1220');
 P([[-330,-500],[330,-500],[330,-820],[-330,-820]],'#E8A05E');P([[-380,-820],[380,-820],[300,-900],[-300,-900]],'#8E1A2A');
 dome(0,-900,190);dome(-430,-500,120,'#E8A05E');dome(430,-500,120,'#E8A05E');
 for(const sd of[-1,1]){P([[sd*520,0],[sd*640,0],[sd*640,-640],[sd*520,-640]],'#C97A4A');dome(sd*580,-640,86,'#F2B01E');}
 windowRow(-420,-60,4,150);windowRow(-240,-540,4,160);arch(0,0,210,360,'#2A1206');arch(0,0,158,300,'#FFE9BE');
 toranGarland(0,-330,1.15,t);dots(-500,-462,500,-462,24,6,'#FFD968');dots(-320,-855,320,-855,16,6,'#FFD968');
 for(let i=0;i<4;i++)P([[-300+i*70,0],[-300+i*70,-26-i*0],[300-i*70,-26],[300-i*70,0]],'#B86A42',4,.9);
 K2.garland2(-500,-400,500,-400,t);});}
export function mandirShikhara(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,12,430);
 P([[-400,0],[400,0],[400,-330],[-400,-330]],'#C97A4A');P([[-440,-330],[440,-330],[380,-400],[-380,-400]],'#7E3A1E');
 // stepped shikhara tiers
 for(let i=0;i<6;i++){const w=430-i*58,yy=-400-i*118;P([[-w/2,yy],[w/2,yy],[w/2-34,yy-118],[-w/2+34,yy-118]],i%2?'#D98A52':'#E8A05E');
  dots(-w/2+26,yy-58,w/2-26,yy-58,Math.max(3,9-i),6,'#FFE9BE');}
 D(0,-1145,52,'#F2B01E',6);L(0,-1190,0,-1330,9,INK);
 P([[0,-1330],[128,-1286],[0,-1238]],'#E86A1E',5); // saffron flag
 arch(0,0,230,300,'#1E0D04');arch(0,0,172,244,'#FFD98A');toranGarland(0,-272,1.2,t);
 windowRow(-330,-70,2,150);windowRow(180,-70,2,150);
 diyaRow(-330,26,7,110,t);});}
export function ashramHut(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,10,380);
 P([[-330,0],[330,0],[330,-330],[-330,-330]],'#C9A06A');
 for(let i=0;i<7;i++)L(-330,-46-i*44,330,-46-i*44,4,'#9A7442',.7);
 P([[-430,-320],[430,-320],[210,-610],[-210,-610]],'#8A6A2E');
 for(let i=0;i<16;i++)L(-400+i*52,-332,-190+i*26,-596,6,i%2?'#6E5222':'#A8843E',.85);
 arch(0,0,180,270,'#2A1A08');windowRow(-270,-120,1,0);windowRow(216,-120,1,0);
 toranGarland(0,-252,.9,t);diyaRow(-240,22,5,120,t);
 P([[250,-520],[300,-520],[292,-640],[258,-640]],'#7A5A34'); // chimney
 for(let i=0;i<5;i++){const u=((i/5+t*.12)%1);E(278+u*70,-660-u*180,26+u*46,18+u*30,'#E8E2D4',0,0,.4*(1-u));}});}
export function fortCity(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,12,560);
 K2.fortWall(0,0,1080,380);
 for(const sd of[-1,1]){P([[sd*430,0],[sd*590,0],[sd*590,-700],[sd*430,-700]],'#A87444');
  for(let i=0;i<3;i++)P([[sd*(440+i*52),-700],[sd*(484+i*52),-700],[sd*(484+i*52),-772],[sd*(440+i*52),-772]],'#8A5A34');
  arch(sd*510,-430,64,120,'#FFE9BE');P([[sd*510,-772],[sd*600,-730],[sd*510,-690]],'#B51E2E',5);}
 dome(0,-380,150,'#C97A4A');windowRow(-300,-470,5,150,'#FFD98A');});}
export function lankaGoldenCity(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,14,580);auraLight(0,-560,.9,t);
 const towers=[[-470,520],[-310,760],[-130,980],[70,820],[260,1060],[450,640]];
 towers.forEach(([tx,th],i)=>{P([[tx-92,0],[tx+92,0],[tx+70,-th],[tx-70,-th]],i%2?'#E8A81E':'#F2B01E');
  dome(tx,-th,84,'#FFD968');windowRow(tx-46,-120,2,92,'#FFF3C4');
  if(th>700)windowRow(tx-46,-430,2,92,'#FFF3C4');dots(tx-70,-th+40,tx+70,-th+40,5,6,'#FFF8DC');});
 P([[-580,0],[580,0],[580,-190],[-580,-190]],'#C98A1E');arch(0,0,220,190,'#5E3A08');toranGarland(0,-168,1.2,t);
 for(let i=0;i<10;i++)K2.goldGlint(-500+i*112,-260-((i*173)%620),.6+((i*29)%40)/80);});}
export function ayodhyaSkyline(x,y,s=1,t=0){at(x,y,s,1,()=>{
 const b=[[-520,380,'#D98A52'],[-360,560,'#E8A05E'],[-190,430,'#C97A4A'],[-20,700,'#E8A05E'],[160,480,'#D98A52'],[330,620,'#E8A05E'],[500,400,'#C97A4A']];
 b.forEach(([bx,bh,c],i)=>{P([[bx-86,0],[bx+86,0],[bx+86,-bh],[bx-86,-bh]],c);
  if(i%2)dome(bx,-bh,78);else P([[bx-104,-bh],[bx+104,-bh],[bx,-bh-130]],'#7E1220');
  windowRow(bx-44,-90,2,88);if(bh>500)windowRow(bx-44,-330,2,88);});
 P([[-620,0],[620,0],[620,-120],[-620,-120]],'#B86A42');arch(0,0,190,120,'#2A1206');
 K2.garland2(-600,-150,600,-150,t);diyaRow(-520,30,11,104,t);});}
export function mandirInterior(t=0){skyShades('night',t);
 P([[-200,H],[W+200,H],[W+200,300],[-200,300]],'#3A1E10',0,1);
 for(const sd of[-1,1])for(let i=0;i<3;i++){const px=sd<0?70+i*40:W-70-i*40;
  P([[px-44,H],[px+44,H],[px+34,420],[px-34,420]],'#6E4426');P([[px-58,470],[px+58,470],[px+44,400],[px-44,400]],'#F2B01E');}
 arch(540,1330,560,880,'#1E0D04');arch(540,1330,470,790,'#FFD98A');auraLight(540,920,1.05,t);
 goldMurti(540,1300,1.15,t);toranGarland(540,520,1.7,t);
 bell(210,560,1,t);bell(870,560,1,t+2);diyaRow(150,1420,9,98,t);diyaRow(210,1560,7,110,t+1);}

// ---------- GARLANDS / FLOWERS ----------
export function marigoldString(x,y,len=420,s=1,t=0){at(x,y,s,1,()=>{L(0,0,Math.sin(t*1.6)*14,len,4,'#2E6B26');
 for(let i=0;i<Math.floor(len/44);i++){const yy=26+i*44,xx=Math.sin(t*1.6+i*.4)*12;
  D(xx,yy,21,i%2?'#F28C13':'#FFD43B',3);D(xx,yy,9,'#B51E2E');if(i%2)E(xx+24,yy+8,17,9,'#3E8A34',.6,3);}});}
export function toranGarland(x,y,s=1,t=0){at(x,y,s,1,()=>{
 K2.garland2(-300,0,300,0,t);
 for(let i=-4;i<=4;i++)marigoldString(i*72,26,190-Math.abs(i)*16,.8,t+i);
 E(0,44,54,26,'#2E7A34',0,4);D(0,30,20,'#FFD43B',3);});}
export function lotusPond(x,y,s=1,t=0){at(x,y,s,1,()=>{
 E(0,0,470,120,'#1E7A8A',0,6);E(0,-12,420,94,'#2FA8B8');
 for(let i=0;i<14;i++){const lx=(rnd(i*3)-.5)*760,ly=(rnd(i*3+1)-.5)*120;
  E(lx,ly,58,20,'#2E8A4A',rnd(i),4);L(lx-44,ly,lx+44,ly,3,'#1E5A2E',.7);}
 for(let i=0;i<7;i++)K2.lotus2(-330+i*112,-34-((i*47)%56),.72,t+i);
 for(let i=0;i<10;i++)E((rnd(i*5)-.5)*820,(rnd(i*5+1)-.5)*150,52,11,'#BFEFFF',0,0,.5);});}
export function flowerCluster(x,y,s=1,kind='marigold'){at(x,y,s,1,()=>{
 const cols={marigold:['#F28C13','#FFD43B'],jasmine:['#FFFFFF','#FFF3C4'],hibiscus:['#E83A5A','#FF8FA3'],lotus:['#FF8FA3','#FFD3DC']}[kind]||['#F28C13','#FFD43B'];
 for(let i=0;i<9;i++){const fx=(rnd(i*3)-.5)*300,fy=-rnd(i*3+1)*170;L(fx,30,fx,fy,6,'#2E7A34');
  for(let p=0;p<6;p++){const a=p/6*TAU;E(fx+Math.cos(a)*24,fy+Math.sin(a)*24,24,15,cols[p%2],a,3);}
  D(fx,fy,13,'#FFD43B',3);}
 for(let i=0;i<8;i++)E((rnd(i*7)-.5)*340,-rnd(i*7+1)*90,42,17,'#3E8A34',rnd(i)*2,3);});}
export function blossomTree(x,y,s=1,t=0){at(x,y,s,1,()=>{
 P([[-26,0],[-12,-320],[14,-320],[28,0],[66,0],[18,-70],[-20,-70],[-68,0]],'#4A2A14');
 for(let i=-2;i<=2;i++)L(i*14,-300,i*118,-450,17,'#4A2A14');
 for(let i=0;i<30;i++){const cx=(rnd(i*3)-.5)*580,cy=-500+rnd(i*3+1)*210;
  E(cx,cy,88,54,i%3?'#FFB7C9':'#FF8FA3',rnd(i),4,.95);D(cx,cy,9,'#FFF3C4',0,.9);}
 K2.petals(t,26);});}

// ---------- GOLD MURTI / DIYA / SINGHASAN / BELL ----------
export function goldMurti(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,14,300);auraLight(0,-430,.85,t);
 P([[-250,0],[250,0],[205,-110],[-205,-110]],'#8A5A1E');P([[-205,-110],[205,-110],[165,-205],[-165,-205]],'#C98A1E');
 dots(-190,-58,190,-58,11,7,'#FFE9A8');dots(-150,-158,150,-158,9,7,'#FFE9A8');
 // seated gold figure
 CV([[-150,-205],[-95,-430],[95,-430],[150,-205],[60,-160],[-60,-160]],'#F2B01E');
 E(0,-225,190,58,'#E8A81E',0,6); // crossed legs base
 CV([[-78,-660],[78,-660],[98,-430],[48,-330],[-48,-330],[-98,-460]],'#FFC93B');
 L(-70,-620,-185,-450,44,'#F2B01E');L(-185,-450,-120,-300,36,'#F2B01E');D(-112,-288,34,'#FFC93B',5);
 L(70,-620,185,-520,44,'#F2B01E');L(185,-520,225,-690,36,'#F2B01E');D(232,-706,34,'#FFC93B',5);
 K2.lotus2(258,-760,.62,t);K2.necklaces(0,-620,.8);K2.flowerGarland(0,-610,.85,t);
 D(0,-770,96,'#FFC93B',6);E(-34,-782,17,24,'#FFD968',0,4);E(34,-782,17,24,'#FFD968',0,4);
 L(-58,-812,-14,-820,9,INK);L(14,-820,58,-812,9,INK);
 ctx.save();ctx.strokeStyle='#8A4A08';ctx.lineWidth=7;ctx.lineCap='round';ctx.beginPath();ctx.arc(0,-724,30,.25,Math.PI-.25);ctx.stroke();ctx.restore();
 K2.mukut(0,-852,.95);K2.earring(-92,-742,.8);K2.earring(92,-742,.8);
 for(let i=0;i<6;i++)K2.goldGlint(-180+i*74,-300-((i*211)%520),.55);});}
export function diyaLamp(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,16,130,.3);K2.fireGlow(0,-64,.62,t);
 CV([[-118,-18],[-70,42],[70,42],[118,-18],[52,-44],[-52,-44]],'#B85C2E');
 CV([[-92,-26],[92,-26],[52,14],[-52,14]],'#7E3A14',4);
 dots(-84,4,84,4,7,5,'#FFD968');
 const fl=1+Math.sin(t*10.5)*.13+Math.sin(t*23)*.05,lean=Math.sin(t*6.3)*13;
 CV([[-24,-34],[-15,-88*fl],[lean,-148*fl],[17,-84*fl],[24,-34]],'#F26A16',0,.95);
 CV([[-12,-36],[-6,-74*fl],[lean*.7,-112*fl],[9,-70*fl],[12,-36]],'#FFE9A8',0,1);
 D(0,-38,9,'#2A1206');});}
export function diyaRow(x,y,n=7,dx=110,t=0){for(let i=0;i<n;i++)diyaLamp(x+i*dx,y+((i%2)*16),.78,t+i*1.31);}
export function singhasan(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,16,360);auraLight(0,-520,.8,t);
 // high back with sun crest
 CV([[-260,-180],[-300,-820],[-140,-1010],[0,-900],[140,-1010],[300,-820],[260,-180]],'#8E1A2A');
 CV([[-205,-240],[-235,-760],[-110,-905],[0,-815],[110,-905],[235,-760],[205,-240]],'#B51E2E',5);
 suryaDisc(0,-872,.62,t);
 for(const sd of[-1,1]){P([[sd*205,-240],[sd*330,-240],[sd*330,-40],[sd*205,-40]],'#C98A1E');
  D(sd*268,-286,58,'#F2B01E',6);E(sd*268,-286,34,24,'#FFD968',0,4); // lion-head armrest suggestion
  P([[sd*330,-40],[sd*380,30],[sd*250,30],[sd*205,-40]],'#8A5A1E');}
 P([[-270,-240],[270,-240],[300,-120],[-300,-120]],'#E86A1E');dots(-240,-182,240,-182,13,7,'#FFE9A8');
 for(let i=0;i<3;i++)P([[-300+i*46,-120+i*0],[-300+i*46,-66+i*22],[300-i*46,-66+i*22],[300-i*46,-120]],'#A87444',5);
 K2.garland2(-280,-760,280,-760,t);marigoldString(-300,-740,360,.85,t);marigoldString(300,-740,360,.85,t+2);});}
export function bell(x,y,s=1,t=0){at(x,y,s,1,()=>{const sw=Math.sin(t*2.2)*.14;ctx.rotate(sw);L(0,-190,0,-70,9,'#6B4426');
 CV([[-72,60],[-58,-52],[0,-92],[58,-52],[72,60],[34,84],[-34,84]],'#D9A81E');
 E(0,66,74,20,'#B8860E',0,5);D(0,96,19,'#8A5A1E',4);dots(-48,-6,48,-6,6,5,'#FFE9A8');K2.goldGlint(-30,-34,.5);});}

// ---------- WEAPONS ----------
export function ramBow(x,y,s=1,rot=0,t=0){at(x,y,s,1,()=>{ctx.rotate(rot);auraLight(0,0,.55,t);
 ctx.save();ctx.strokeStyle='#6B3410';ctx.lineWidth=30;ctx.lineCap='round';ctx.beginPath();
 ctx.moveTo(-40,-430);ctx.quadraticCurveTo(230,0,-40,430);ctx.stroke();ctx.restore();
 ctx.save();ctx.strokeStyle='#F2B01E';ctx.lineWidth=9;ctx.beginPath();
 ctx.moveTo(-40,-430);ctx.quadraticCurveTo(230,0,-40,430);ctx.stroke();ctx.restore();
 L(-40,-430,-40,430,5,'#FFF6E2'); // string
 for(let i=-2;i<=2;i++)D(118-Math.abs(i)*34,i*150,17,'#FFD968',4);
 E(128,0,34,72,'#B51E2E',0,6);dots(128,-52,128,52,5,6,'#FFE9A8'); // grip
 D(-40,-448,24,'#F2B01E',5);D(-40,448,24,'#F2B01E',5);});}
export function arrow(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);
 L(-300,0,250,0,13,'#8A5A28');L(-300,0,250,0,5,'#C98A5A');
 P([[250,-34],[360,0],[250,34],[282,0]],'#D9E4EC',5);K2.goldGlint(322,0,.5,'#FFFFFF');
 P([[-300,0],[-390,-62],[-348,0],[-390,62]],'#E83A5A',5);P([[-300,0],[-378,-34],[-348,0],[-378,34]],'#FFD43B',4);
 dots(-210,0,190,0,7,5,'#B51E2E');});}
export function quiver(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);contactShadow(0,300,150,.3);
 for(let i=-1;i<=1;i++)arrow(i*52,-300,.72,-Math.PI/2+i*.14);
 CV([[-105,-190],[105,-190],[78,290],[0,340],[-78,290]],'#7E3A1E');
 CV([[-105,-190],[105,-190],[96,-60],[-96,-60]],'#B51E2E',5);
 dots(-78,-128,78,-128,6,7,'#FFD968');dots(-58,60,58,60,5,6,'#FFE9A8');dots(-44,190,44,190,4,6,'#FFE9A8');
 L(-105,-190,105,290,12,'#F2B01E',.8);});}
export function talwar(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);
 CV([[0,-420],[58,-300],[52,120],[8,190],[-22,110],[-14,-300]],'#D9E4EC');
 CV([[8,-400],[34,-290],[30,100],[8,150]],'#FFFFFF',0,.75);K2.goldGlint(24,-240,.55,'#FFFFFF');
 E(0,196,86,24,'#F2B01E',0,6);L(0,210,0,360,34,'#5E2A12');dots(0,238,0,338,4,7,'#FFD968');
 D(0,392,34,'#F2B01E',5);D(0,392,15,'#B51E2E',3);});}
export function vajra(x,y,s=1,rot=0,t=0){at(x,y,s,1,()=>{ctx.rotate(rot);auraLight(0,0,.5,t,'190,225,255');
 L(0,-190,0,190,30,'#C9A84C');D(0,0,44,'#F2B01E',6);
 for(const sd of[-1,1]){for(let i=-1;i<=1;i++){ctx.save();ctx.strokeStyle='#E8C86A';ctx.lineWidth=17;ctx.lineCap='round';
   ctx.beginPath();ctx.moveTo(0,sd*120);ctx.quadraticCurveTo(i*105,sd*210,i*62,sd*330);ctx.stroke();ctx.restore();}
  P([[-16,sd*300],[16,sd*300],[0,sd*400]],'#FFE9A8',5);}
 K2.goldGlint(0,-330,.6,'#FFFFFF');K2.goldGlint(0,330,.6,'#FFFFFF');});}
export function spear(x,y,s=1,rot=0){at(x,y,s,1,()=>{ctx.rotate(rot);
 L(0,430,0,-300,20,'#7A4A22');L(0,430,0,-300,7,'#B87A42');
 P([[-42,-290],[0,-520],[42,-290],[0,-350]],'#D9E4EC',5);K2.goldGlint(0,-440,.55,'#FFFFFF');
 E(0,-272,54,20,'#F2B01E',0,5);P([[0,-252],[96,-150],[14,-176]],'#E86A1E',5);dots(0,-190,0,360,8,6,'#B51E2E');});}
export function shield(x,y,s=1){at(x,y,s,1,()=>{contactShadow(0,330,190,.3);
 CV([[-190,-300],[190,-300],[205,60],[0,340],[-205,60]],'#8E1A2A');
 CV([[-148,-258],[148,-258],[160,48],[0,272],[-160,48]],'#B51E2E',5);
 D(0,-60,88,'#F2B01E',6);D(0,-60,56,'#FFD968',4);suryaDisc(0,-60,.34,0);
 dots(-150,-292,150,-292,9,7,'#FFE9A8');dots(-120,150,0,258,5,6,'#FFE9A8');dots(120,150,0,258,5,6,'#FFE9A8');});}
export function weaponSet(x,y,s=1,t=0){ramBow(x-330,y,s*.9,-.16,t);K2.chakra(x-70,y-260,s*.95,t);K2.trishul(x+150,y,s*.95);
 talwar(x+340,y-40,s*.95,.22);arrow(x,y+330,s,0);}

// ---------- HIMALAYA / STONES / TREES ----------
export function himalayaPeaks(y=1250,t=0){skyShades('dawn',t);
 const peaks=[[-80,760,520],[260,1050,640],[620,860,560],[940,1120,680],[1240,800,540]];
 peaks.forEach(([px,ph,pw],i)=>{P([[px-pw/2,y],[px,y-ph],[px+pw/2,y]],i%2?'#7E93B8':'#93A9CC',5,.96);
  P([[px-pw*.17,y-ph*.72],[px,y-ph],[px+pw*.17,y-ph*.72],[px+pw*.07,y-ph*.8],[px,y-ph*.7],[px-pw*.08,y-ph*.82]],'#FFFFFF',4);
  L(px,y-ph,px-pw*.24,y-ph*.34,6,'#EAF4FF',.8);L(px,y-ph,px+pw*.2,y-ph*.42,6,'#5E769E',.8);});
 P([[-300,y],[W+300,y],[W+300,H],[-300,H]],'#EAF4FF',0,1);
 for(let i=0;i<9;i++)pineSnow(40+i*128,y+150+((i*61)%130),.62+((i*29)%40)/90);
 K2.snowSparkle(t,40);}
export function pineSnow(x,y,s=1){at(x,y,s,1,()=>{contactShadow(0,8,110,.25);P([[-14,0],[14,0],[9,-110],[-9,-110]],'#4A2A10');
 for(let i=0;i<4;i++){const w=168-i*34,yy=-96-i*96;P([[-w,yy],[w,yy],[0,yy-172]],i%2?'#1E5A3A':'#2E7A4A');
  P([[-w*.55,yy-64],[0,yy-172],[w*.55,yy-64],[0,yy-96]],'#FFFFFF',3,.92);}});}
export function rocks(x,y,s=1,n=5){at(x,y,s,1,()=>{contactShadow(0,14,330,.3);
 for(let i=0;i<n;i++){const rx=-280+i*(560/Math.max(1,n-1))+(rnd(i*3)-.5)*60,rh=120+rnd(i*3+1)*190,rw=95+rnd(i)*70;
  P([[rx-rw,0],[rx-rw*.55,-rh],[rx+rw*.2,-rh*1.12],[rx+rw,-rh*.42],[rx+rw*.72,0]],i%2?'#8A7A68':'#9A8A76');
  P([[rx-rw*.55,-rh],[rx+rw*.2,-rh*1.12],[rx+rw*.1,-rh*.55],[rx-rw*.3,-rh*.5]],'#C9BCA6',4);
  L(rx-rw*.4,-rh*.3,rx+rw*.4,-rh*.62,5,'#5E5042',.8);}});}
export function peepalTree(x,y,s=1,t=0){at(x,y,s,1,()=>{
 P([[-34,0],[-18,-380],[20,-380],[36,0],[84,0],[24,-80],[-28,-80],[-88,0]],'#5A3418');
 for(let i=-2;i<=2;i++)L(i*16,-360,i*132,-540,19,'#5A3418');
 for(let i=0;i<28;i++){const cx=(rnd(i*3)-.5)*620,cy=-590+rnd(i*3+1)*220;
  E(cx,cy,96,58,i%2?'#2E7A34':'#43A047',rnd(i),5,.96);}
 for(let i=0;i<16;i++){const lx=(rnd(i*5)-.5)*560,ly=-470+rnd(i*5+1)*190+Math.sin(t*2+i)*7;
  P([[lx,ly],[lx+20,ly+34],[lx,ly+58],[lx-20,ly+34]],'#8FD06A',3,.95);} // heart leaves
 diyaRow(-190,26,4,124,t);});}
export function mangoTree(x,y,s=1,t=0){at(x,y,s,1,()=>{
 P([[-30,0],[-16,-330],[18,-330],[32,0],[72,0],[20,-70],[-24,-70],[-76,0]],'#4A2A14');
 for(let i=-2;i<=2;i++)L(i*15,-315,i*122,-490,18,'#4A2A14');
 for(let i=0;i<26;i++){const cx=(rnd(i*3)-.5)*590,cy=-540+rnd(i*3+1)*210;
  E(cx,cy,94,56,i%2?'#1E6B2E':'#2E8A3E',rnd(i),5,.96);}
 for(let i=0;i<18;i++){const mx=(rnd(i*7)-.5)*540,my=-500+rnd(i*7+1)*230;
  E(mx,my,24,32,'#FFB52E',.3,4);E(mx-7,my-10,9,13,'#FFE9A8',.3,0,.85);}});}

// ---------- EYES MOVEMENT ----------
export function almondEye(x,y,s=1,look=0,blink=0){at(x,y,s,1,()=>{const open=Math.max(.06,1-blink);
 ctx.save();ctx.scale(1,open);
 CV([[-110,0],[-44,-58],[58,-52],[118,-6],[52,42],[-52,44]],'#FFFFFF',7);
 D(look*46,-4,34,'#3A1E08',4);D(look*46,-4,19,'#120802');D(look*46+11,-16,8,'#FFFFFF');
 ctx.restore();
 ctx.save();ctx.strokeStyle=INK;ctx.lineWidth=13;ctx.lineCap='round';ctx.beginPath();
 ctx.moveTo(-112,2);ctx.quadraticCurveTo(0,-78-open*8,120,-8);ctx.stroke();ctx.restore();
 for(let i=0;i<5;i++)L(-78+i*44,-44-Math.sin(i)*8,-92+i*48,-76,7,INK); // lashes
 ctx.save();ctx.strokeStyle='#7E3A1E';ctx.lineWidth=10;ctx.lineCap='round';ctx.beginPath();
 ctx.moveTo(-104,-108);ctx.quadraticCurveTo(6,-142,112,-104);ctx.stroke();ctx.restore();});}
export function eyesPair(x,y,s=1,t=0){const cyc=(t*.55)%4,look=cyc<1?-1:cyc<2?0:cyc<3?1:0;
 const blink=Math.max(0,1-Math.abs(((t*1.4)%2.6)-.14)/.14);
 almondEye(x-150*s,y,s,look,blink);almondEye(x+150*s,y,s,look,blink);}

// ---------- SERPENTS ----------
export function nagaHood(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const sway=Math.sin(t*1.9)*16;contactShadow(0,16,300);
 for(let i=0;i<4;i++)E(0,-34-i*52,270-i*42,54,i%2?'#1E6B4A':'#2E8A5E',0,6); // coils
 ctx.save();ctx.strokeStyle='#2E8A5E';ctx.lineWidth=72;ctx.lineCap='round';ctx.beginPath();
 ctx.moveTo(0,-180);ctx.quadraticCurveTo(sway,-420,sway*1.4,-620);ctx.stroke();ctx.restore();
 ctx.save();ctx.strokeStyle='#8FD0A8';ctx.lineWidth=26;ctx.beginPath();
 ctx.moveTo(8,-200);ctx.quadraticCurveTo(sway+8,-420,sway*1.4+8,-600);ctx.stroke();ctx.restore();
 // flared hood
 CV([[sway*1.4-265,-520],[sway*1.4-225,-850],[sway*1.4,-975],[sway*1.4+225,-850],[sway*1.4+265,-520],[sway*1.4+85,-440],[sway*1.4-85,-440]],'#2E8A5E');
 CV([[sway*1.4-185,-545],[sway*1.4-145,-820],[sway*1.4,-900],[sway*1.4+145,-820],[sway*1.4+185,-545],[sway*1.4,-475]],'#8FD0A8',5);
 E(sway*1.4,-760,52,72,'#F2B01E',0,5);E(sway*1.4,-760,28,44,'#B51E2E',0,4); // hood mark
 E(sway*1.4+8,-640,74,52,'#3EA86E',0,6);D(sway*1.4+44,-662,13,'#FF2A1E',3);D(sway*1.4+48,-666,4,'#FFFFFF');
 L(sway*1.4+78,-622,sway*1.4+150,-606,7,'#E83A5A');L(sway*1.4+150,-606,sway*1.4+182,-630,6,'#E83A5A');L(sway*1.4+150,-606,sway*1.4+186,-588,6,'#E83A5A');
 K2.necklaces(sway*1.4,-520,.62);});}
export function sheshaCoil(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,20,520);
 for(let i=0;i<5;i++)E(0,-40-i*58,500-i*66,66,i%2?'#2E6B8A':'#3E8AB0',0,6);
 for(let i=0;i<24;i++)D(-430+i*38,-78-((i*53)%190),7,'#BFE3F2',0,.8); // scales
 for(let h=-2;h<=2;h++)nagaHood(h*205,-230,.52-Math.abs(h)*.045,t+h*1.3,h<0?-1:1);});}
export function snakeSlither(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{contactShadow(60,22,360,.28);
 ctx.save();ctx.strokeStyle='#2E8A5E';ctx.lineWidth=54;ctx.lineCap='round';ctx.beginPath();
 ctx.moveTo(-360,0);for(let i=1;i<=6;i++)ctx.quadraticCurveTo(-360+i*120-60,Math.sin(t*4+i*1.5)*58,-360+i*120,Math.sin(t*4+i*1.5+1)*30);
 ctx.stroke();ctx.restore();
 ctx.save();ctx.strokeStyle='#8FD0A8';ctx.lineWidth=17;ctx.beginPath();ctx.moveTo(-360,-12);
 for(let i=1;i<=6;i++)ctx.quadraticCurveTo(-360+i*120-60,Math.sin(t*4+i*1.5)*58-12,-360+i*120,Math.sin(t*4+i*1.5+1)*30-12);
 ctx.stroke();ctx.restore();
 E(392,Math.sin(t*4+10)*30-8,66,44,'#3EA86E',0,6);D(420,Math.sin(t*4+10)*30-26,11,'#FF2A1E',3);
 const hy=Math.sin(t*4+10)*30-2;L(452,hy,522,hy+8,6,'#E83A5A');L(522,hy+8,552,hy-14,5,'#E83A5A');L(522,hy+8,554,hy+26,5,'#E83A5A');
 P([[-372,-8],[-452,-34],[-438,22]],'#2E8A5E',5);});}

// ---------- DEITY FIGURES ----------
function godBase(x,y,s,skin,dress,fn){at(x,y,s,1,()=>{const bob=Math.sin(performance.now()/900)*0;contactShadow(0,16,250);auraLight(0,-560,.95,0);
 L(-44,-330,-92,-95,58,skin);L(-92,-95,-74,-8,46,skin);E(-38,2,58,19,skin,0,5);
 L(54,-330,120,-150,58,skin);L(120,-150,90,-18,46,skin);E(124,-8,58,19,skin,0,5);
 if(dress==='sari')K2.sari(0,-300,1.08);else K2.dhoti(0,-300,1,'#FFD43B','#B51E2E');
 CV([[-94,-690],[90,-690],[114,-430],[62,-330],[-66,-330],[-114,-460]],skin);
 K2.necklaces(0,-650,.85);K2.flowerGarland(0,-635,.85,0);
 fn&&fn(skin);
 L(0,-680,4,-760,62,skin);
 CV([[-104,-960],[-32,-1040],[78,-1010],[100,-900],[58,-805],[-50,-795],[-106,-875]],'#160B06');
 E(22,-888,82,104,skin,0,6);E(-34,-880,21,32,skin,0,5);
 almondEye(46,-912,.46,.25,0);L(62,-862,76,-836,6,'#8A4A2A');
 ctx.save();ctx.strokeStyle='#8A2A3A';ctx.lineWidth=7;ctx.lineCap='round';ctx.beginPath();ctx.arc(56,-818,25,.3,2.5);ctx.stroke();ctx.restore();
 L(36,-992,44,-938,9,'#FFF6E2');L(54,-990,58,-940,7,'#F28C13');
 K2.earring(-14,-862,.9);K2.mukut(2,-995,.95,-.05);});}
export function vishnuFigure(x,y,s=1,t=0){godBase(x,y,s,'#3E6BB8','dhoti',skin=>{
 L(-80,-640,-205,-520,50,skin);L(-205,-520,-250,-700,42,skin);D(-256,-716,36,skin,5);K2.conch2(-300,-790,.72,-.4);
 L(82,-640,205,-560,50,skin);L(205,-560,262,-730,42,skin);D(268,-746,36,skin,5);K2.chakra(322,-830,.78,t);
 K2.armlet(-140,-582,.9,.6);K2.armlet(142,-602,.9,-.5);K2.bangles(-232,-632,.75,.3);K2.bangles(240,-662,.75,-.4);
 E(0,-560,40,52,'#7ED6C9',0,5);K2.goldGlint(0,-560,.7,'#FFFFFF');});} // Kaustubha gem
export function lakshmiFigure(x,y,s=1,t=0){godBase(x,y,s,'#F0B27A','sari',skin=>{
 L(-80,-640,-200,-480,48,skin);L(-200,-480,-165,-300,40,skin);D(-158,-286,34,skin,5);K2.lotus2(-205,-360,.72,t);
 L(82,-640,205,-520,48,skin);L(205,-520,250,-690,40,skin);D(256,-706,34,skin,5);K2.lotus2(305,-775,.78,t+2);
 K2.armlet(-140,-562,.88,.6);K2.armlet(142,-582,.88,-.5);K2.bangles(-180,-382,.78,.35);K2.bangles(232,-622,.78,-.4);
 // falling gold coins
 for(let i=0;i<16;i++){const u=((rnd(i*3)+t*.22)%1);D(-150+(rnd(i*5)-.5)*90,-260+u*250,15,'#FFD968',3,1-u*.4);D(-150+(rnd(i*5)-.5)*90,-260+u*250,7,'#F2B01E',0,1-u*.4);}
 E(-120,14,150,30,'#F2B01E',0,5);for(let i=0;i<9;i++)D(-230+i*28,2-((i*37)%26),16,'#FFD968',3);});}
export function brahmaFigure(x,y,s=1,t=0){at(x,y,s,1,()=>{contactShadow(0,16,340);auraLight(0,-620,.95,t);
 K2.lotus2(0,-120,2.1,t);E(0,-150,300,74,'#FF8FA3',0,6);
 CV([[-100,-640],[96,-640],[118,-380],[64,-250],[-68,-250],[-118,-410]],'#E59A4E');
 K2.dhoti(0,-260,.95,'#FFF3C4','#E86A1E');K2.necklaces(0,-605,.82);K2.flowerGarland(0,-595,.82,t);
 L(-82,-595,-215,-450,48,'#E59A4E');L(-215,-450,-185,-285,40,'#E59A4E');D(-178,-270,34,'#E59A4E',5);K2.kalasha(-185,-185,.55);
 L(84,-595,215,-500,48,'#E59A4E');L(215,-500,258,-665,40,'#E59A4E');D(264,-680,34,'#E59A4E',5);K2.scripture(320,-745,.62,.25);
 L(0,-650,4,-730,54,'#E59A4E');
 // four-face suggestion: centre + side faces + top hint
 for(const[fx,fs]of[[-118,.72],[118,.72],[0,1]]){E(fx,-855-(fs===1?30:0),76*fs,98*fs,'#F0B27A',0,6);
  almondEye(fx+18*fs,-878-(fs===1?30:0),.4*fs,fx<0?-.5:fx>0?.5:0,0);
  CV([[fx-52*fs,-800-(fs===1?30:0)],[fx+52*fs,-800-(fs===1?30:0)],[fx+24*fs,-660],[fx-24*fs,-660]],'#F6F0E2',4);}
 K2.mukut(0,-990,.92);});}
export function ramFigure(x,y,s=1,t=0){godBase(x,y,s,'#7E9AC9','dhoti',skin=>{
 L(-80,-640,-190,-470,50,skin);L(-190,-470,-150,-300,42,skin);D(-142,-286,35,skin,5);
 L(82,-640,200,-545,50,skin);L(200,-545,255,-700,42,skin);D(261,-716,35,skin,5);
 ramBow(330,-560,.92,-.1,t);quiver(-215,-560,.62,.28);
 K2.armlet(-136,-556,.9,.6);K2.armlet(140,-594,.9,-.5);});}

// ---------- SOLDIERS ----------
export function soldier(x,y,s=1,t=0,variant=0,flip=1){at(x,y,s,flip,()=>{const bob=Math.sin(t*3+variant)*5;ctx.translate(0,bob);
 contactShadow(0,14-bob,190,.34);
 const cloth=['#8E1A2A','#1E4A7A','#5E3A1E','#2E5A34'][variant%4],skin=['#C96F2E','#E59A4E','#A85A28','#D98A52'][variant%4];
 L(-38,-300,-80,-90,52,skin);L(-80,-90,-64,-8,42,skin);E(-30,2,52,17,skin,0,5);
 L(46,-300,104,-140,52,skin);L(104,-140,78,-16,42,skin);E(110,-6,52,17,skin,0,5);
 K2.dhoti(0,-285,.88,cloth,'#F2B01E');
 CV([[-86,-650],[82,-650],[104,-405],[56,-300],[-60,-300],[-104,-435]],skin);
 K2.armour(0,-475,.86);
 L(-72,-605,-168,-445,44,skin);L(-168,-445,-138,-290,37,skin);D(-132,-276,31,skin,5);
 shield(-205,-430,.62);
 L(74,-605,178,-520,44,skin);L(178,-520,222,-680,37,skin);D(228,-696,31,skin,5);
 if(variant%3===0)spear(268,-430,.82,.06);else if(variant%3===1)talwar(285,-620,.72,.5);else ramBow(300,-520,.62,-.12,t);
 K2.armlet(-122,-526,.8,.6);K2.bangles(206,-612,.68,-.4);
 L(0,-640,4,-720,56,skin);E(18,-825,78,98,skin,0,6);E(-32,-818,19,29,skin,0,5);
 almondEye(42,-850,.43,.3,0);L(58,-800,70,-776,6,'#8A4A2A');
 ctx.save();ctx.strokeStyle='#6E2A1E';ctx.lineWidth=7;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(36,-754);ctx.lineTo(76,-758);ctx.stroke();ctx.restore();
 // helmet with crest + plume
 ctx.save();ctx.beginPath();ctx.arc(6,-858,92,Math.PI*.95,Math.PI*2.05);ctx.closePath();
 ctx.fillStyle='#C9A84C';ctx.fill();ctx.strokeStyle=INK;ctx.lineWidth=6;ctx.stroke();ctx.restore();
 P([[-84,-858],[96,-858],[80,-812],[-70,-812]],'#A8842E',5);dots(-62,-836,72,-836,7,6,'#FFE9A8');
 for(let i=0;i<7;i++)L(-58+i*19,-932,-78+i*25,-1025-Math.sin(i)*22,11,cloth);
 D(6,-948,20,'#FFD968',4);});}
export function soldierFormation(x,y,s=1,t=0,n=5){for(let i=0;i<n;i++)
 soldier(x+(i-(n-1)/2)*330*s,y+((i%2)*36)*s,s*(1-Math.abs(i-(n-1)/2)*.05),t+i*.7,i,i<(n-1)/2?1:1);}

// ---------- WATER / SEASONS / ENVIRONMENTS ----------
export function riverFlow(y=1420,t=0){ctx.fillStyle=grad(y,H,[[0,'#3EB6C9'],[1,'#0A4F6E']]);ctx.fillRect(-300,y,W+600,H-y+300);
 for(let r=0;r<7;r++)for(let i=0;i<8;i++){const x=((i*190+r*70+t*(60+r*22))%(W+260))-130,yy=y+44+r*66;
  ctx.save();ctx.strokeStyle='rgba(220,250,255,.75)';ctx.lineWidth=7;ctx.lineCap='round';ctx.beginPath();
  ctx.moveTo(x,yy);ctx.quadraticCurveTo(x+52,yy-20,x+108,yy);ctx.stroke();ctx.restore();}
 lotusPond(250,y+150,.62,t);lotusPond(830,y+330,.55,t+2);}
export function waterfall(x,y,s=1,t=0){at(x,y,s,1,()=>{rocks(-330,60,1.05,3);rocks(350,70,1.05,3);
 const g=ctx.createLinearGradient(0,-760,0,80);g.addColorStop(0,'rgba(210,245,255,.95)');g.addColorStop(1,'rgba(90,190,220,.9)');
 ctx.fillStyle=g;ctx.fillRect(-150,-760,300,840);
 for(let i=0;i<22;i++){const lx=-138+i*13,off=(t*(260+rnd(i)*160)+rnd(i*3)*700)%780;
  L(lx,-740+off,lx,-660+off,6,'rgba(255,255,255,.85)');}
 E(0,92,330,72,'#BFEFFF',0,0,.8);K2.waterFoam(0,80,1.15,t);
 for(let i=0;i<26;i++)D((rnd(i*3)-.5)*520,30-rnd(i*3+1)*130,4+rnd(i)*8,'#FFFFFF',0,.75);});}
export function oceanWaves(y=1300,t=0){ctx.fillStyle=grad(y,H,[[0,'#2E9AB8'],[1,'#073A5E']]);ctx.fillRect(-300,y,W+600,H-y+300);
 for(let r=0;r<6;r++){ctx.save();ctx.beginPath();ctx.moveTo(-300,y+r*96);
  for(let x=-300;x<=W+300;x+=90)ctx.quadraticCurveTo(x+45,y+r*96-34+Math.sin(t*2.2+x*.01+r)*16,x+90,y+r*96);
  ctx.lineTo(W+300,H+300);ctx.lineTo(-300,H+300);ctx.closePath();
  ctx.fillStyle=r%2?'rgba(20,110,150,.55)':'rgba(90,200,225,.4)';ctx.fill();ctx.restore();
  for(let i=0;i<9;i++){const x=((i*170+r*90+t*44)%(W+200))-100;E(x,y+r*96-8,54,13,'#FFFFFF',0,0,.65);}}}
export function seasonSnow(t=0){skyShades('night',t);himalayaPeaks(1280,t);K2.snowSparkle(t,70);}
export function seasonMonsoon(t=0){skyShades('storm',t);
 P([[-300,1330],[240,1120],[620,1280],[980,1100],[1380,1330],[1380,H],[-300,H]],'#2E6B3A',0,1);
 peepalTree(180,1450,.9,t);mangoTree(900,1480,.85,t);riverFlow(1580,t);K2.rain2(t,150);
 for(let i=0;i<4;i++)if(Math.sin(t*1.3+i*2.4)>.93){ctx.fillStyle='rgba(255,255,230,.35)';ctx.fillRect(-300,-300,W+600,H+600);}}
export function seasonSpring(t=0){skyShades('dawn',t);K2.grassField(1320,t,3);
 blossomTree(230,1420,1,t);blossomTree(860,1450,.88,t+2);flowerCluster(540,1660,1.5,'marigold');
 flowerCluster(180,1780,1.2,'hibiscus');flowerCluster(900,1790,1.2,'jasmine');K2.petals(t,42);}
export function seasonAutumn(t=0){skyShades('dusk',t);
 ctx.fillStyle=grad(1300,H,[[0,'#C97A2E'],[1,'#6E3A14']]);ctx.fillRect(-300,1300,W+600,H-1000);
 for(const[tx,ts]of[[210,1],[870,.9]]){at(tx,1430,ts,1,()=>{
  P([[-28,0],[-14,-340],[16,-340],[30,0],[70,0],[20,-76],[-24,-76],[-72,0]],'#4A2A14');
  for(let i=-2;i<=2;i++)L(i*15,-320,i*124,-500,18,'#4A2A14');
  for(let i=0;i<26;i++){const cx=(rnd(i*3)-.5)*590,cy=-550+rnd(i*3+1)*215;
   E(cx,cy,92,55,['#E86A1E','#F2A81E','#C94A1E'][i%3],rnd(i),5,.95);}});}
 for(let i=0;i<46;i++){const x=(rnd(i*3)*W+Math.sin(t*1.8+i)*90+t*30)%(W+100)-50,y=(rnd(i*3+1)*1500+t*(52+rnd(i)*44))%1700+120;
  E(x,y,17,10,['#E86A1E','#F2A81E','#C94A1E'][i%3],t+i,3,.92);}}
export function desertScene(t=0){skyShades('day',t);suryaDisc(800,330,1.15,t);
 P([[-300,1240],[300,1080],[760,1260],[1380,1120],[1380,H],[-300,H]],'#E8C078',0,1);
 P([[-300,1480],[420,1330],[900,1500],[1380,1380],[1380,H],[-300,H]],'#D9A85A',0,1);
 for(let i=0;i<12;i++){ctx.save();ctx.strokeStyle='rgba(160,110,50,.55)';ctx.lineWidth=6;ctx.beginPath();
  ctx.moveTo(-80+i*110,1560+((i*67)%220));ctx.quadraticCurveTo(30+i*110,1510+((i*67)%220),150+i*110,1560+((i*67)%220));ctx.stroke();ctx.restore();}
 K2.palmTree(190,1500,1,t);K2.palmTree(920,1540,.85,t+2,-1);lotusPond(550,1680,.8,t);rocks(540,1400,.8,4);}
export function riverbankScene(t=0){skyShades('dawn',t);
 P([[-300,1260],[1380,1260],[1380,1460],[-300,1460]],'#7AA84E',0,1);
 peepalTree(170,1400,.95,t);mangoTree(920,1420,.9,t);ashramHut(545,1390,.72,t);
 riverFlow(1460,t);diyaRow(300,1415,5,120,t);}

// ---------- NANDI / SURYA CHARIOT ----------
export function nandiBull(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const bob=Math.sin(t*1.7)*6;ctx.translate(0,bob);
 contactShadow(0,16-bob,360);auraLight(0,-420,.7,t);
 // seated body (folded legs)
 CV([[-330,-60],[-300,-330],[-60,-450],[240,-420],[340,-220],[300,-50],[80,10],[-180,10]],'#EFE6D4');
 E(-190,-72,150,62,'#E2D4BA',0,6);E(190,-66,145,58,'#E2D4BA',0,6);
 for(let i=0;i<4;i++){D(-292+i*36,-28,15,'#D8C9A8',4);D(268-i*34,-24,15,'#D8C9A8',4);}
 E(-40,-452,120,76,'#EFE6D4',0,6); // hump
 // head
 CV([[210,-560],[360,-600],[440,-470],[410,-300],[290,-260],[205,-380]],'#F6EFE0');
 E(392,-338,66,50,'#E8B8A8',0,6);D(372,-338,11,'#7E3A2E',3);D(414,-338,11,'#7E3A2E',3);
 almondEye(322,-492,.46,.35,0);E(238,-520,58,30,'#E2D4BA',-.5,5);E(238,-520,34,16,'#E8B8A8',-.5,3);
 for(const[hx,hy]of[[258,-585],[352,-600]]){ctx.save();ctx.strokeStyle='#C9BCA2';ctx.lineWidth=30;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(hx,hy);ctx.quadraticCurveTo(hx+30,hy-150,hx+105,hy-185);ctx.stroke();ctx.restore();
  P([[hx+88,hy-196],[hx+132,hy-188],[hx+102,hy-150]],'#8A7A68',4);}
 // ornaments: bell collar, garland, tilak, saddle cloth
 K2.necklaces(268,-330,.78);D(300,-218,30,'#F2B01E',5);D(300,-218,13,'#B51E2E',3);
 K2.flowerGarland(255,-360,.8,t);
 P([[-190,-430],[90,-455],[120,-210],[-160,-185]],'#B51E2E',6);dots(-160,-392,88,-414,8,7,'#FFD968');
 L(330,-575,344,-505,10,'#FFF6E2');L(352,-572,360,-508,8,'#F28C13');
 ctx.save();ctx.strokeStyle='#D8C9A8';ctx.lineWidth=17;ctx.lineCap='round';ctx.beginPath();
 ctx.moveTo(-322,-300);ctx.quadraticCurveTo(-420,-120,-385,8);ctx.stroke();ctx.restore();
 E(-382,22,30,48,'#4A3A28',0,5);});}
export function suryaChariot(x,y,s=1,t=0){at(x,y,s,1,()=>{auraLight(0,-420,1.25,t);suryaDisc(0,-560,1.5,t);
 // chariot body + one great wheel
 CV([[-300,-190],[300,-190],[235,40],[-235,40]],'#C94A1E');P([[-330,-250],[330,-250],[300,-180],[-300,-180]],'#F2B01E');
 dots(-280,-218,280,-218,13,8,'#FFF3C4');toranGarland(0,-160,1.15,t);
 D(0,120,168,'#8A5A1E',9);D(0,120,128,'#F2B01E',6);
 for(let i=0;i<12;i++){const a=i/12*TAU+t*.8;L(Math.cos(a)*34,120+Math.sin(a)*34,Math.cos(a)*126,120+Math.sin(a)*126,13,'#8A5A1E');}
 D(0,120,42,'#FFD968',6);
 // seven horses suggestion (3 detailed + hints)
 for(let i=0;i<3;i++)K2.horse2(430+i*36,60-i*128,.82,t+i*1.4,1);
 for(let i=0;i<4;i++){E(400+i*30,-330-i*8,74,40,'rgba(255,243,196,.75)',0,4,.8);D(472+i*30,-352-i*8,30,'rgba(255,243,196,.8)',4,.85);}
 // Surya figure
 godBase(-40,-235,.72,'#E86A3A','dhoti',skin=>{
  L(-80,-640,-195,-500,50,skin);L(-195,-500,-240,-680,42,skin);D(-246,-696,35,skin,5);K2.lotus2(-300,-770,.7,t);
  L(82,-640,200,-545,50,skin);L(200,-545,252,-700,42,skin);D(258,-716,35,skin,5);K2.lotus2(312,-785,.7,t+2);});
 // Aruna charioteer hint
 D(215,-430,52,'#C96F2E',6);CV([[160,-380],[270,-380],[292,-215],[140,-215]],'#E59A4E');K2.mukut(215,-478,.55);
 L(255,-340,420,-260,30,'#C96F2E');L(175,-340,60,-250,30,'#C96F2E');});}
export const KIT3_COUNT=61;
```

### kit4.js
```js
// Mythic Puppet V6 kit4 — cinematic expansion (2026-12-17).
// Birds, cinematic lighting/glow, environment clouds, timing skies, environments,
// fight moments, movement helpers, parchment map beat, detailed Hanuman.
// Original code-drawn shapes; technique/format only, no copied art/branding.
// All animated functions take t (seconds).
import { ctx, W, H, lerp, clamp, rnd, TAU } from './lib.js';
import { MP } from './kit.js';
import * as K2 from './kit2.js';
import * as K3 from './kit3.js';
const INK='#2A1206';
function P(pts,fill,sw=6,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(pts[0][0],pts[0][1]);for(let i=1;i<pts.length;i++)ctx.lineTo(pts[i][0],pts[i][1]);ctx.closePath();ctx.fillStyle=fill;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.lineJoin='round';ctx.stroke();}ctx.restore();}
function CV(pts,fill,sw=6,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();const m=(x,y)=>[(x[0]+y[0])/2,(x[1]+y[1])/2];let s=m(pts[pts.length-1],pts[0]);ctx.moveTo(s[0],s[1]);for(let i=0;i<pts.length;i++){const n=m(pts[i],pts[(i+1)%pts.length]);ctx.quadraticCurveTo(pts[i][0],pts[i][1],n[0],n[1]);}ctx.closePath();ctx.fillStyle=fill;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.lineJoin='round';ctx.stroke();}ctx.restore();}
function D(x,y,r,f,sw=0,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.arc(x,y,r,0,TAU);ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.stroke();}ctx.restore();}
function E(x,y,rx,ry,f,rot=0,sw=0,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.ellipse(x,y,rx,ry,rot,0,TAU);ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.stroke();}ctx.restore();}
function L(x1,y1,x2,y2,w,c,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.strokeStyle=c;ctx.lineWidth=w;ctx.lineCap='round';ctx.stroke();ctx.restore();}
function Q(pts,w,c,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(pts[0][0],pts[0][1]);for(let i=1;i<pts.length-1;i++){const mx=(pts[i][0]+pts[i+1][0])/2,my=(pts[i][1]+pts[i+1][1])/2;ctx.quadraticCurveTo(pts[i][0],pts[i][1],mx,my);}ctx.lineTo(pts[pts.length-1][0],pts[pts.length-1][1]);ctx.strokeStyle=c;ctx.lineWidth=w;ctx.lineCap='round';ctx.lineJoin='round';ctx.stroke();ctx.restore();}
function grad(y0,y1,stops){const g=ctx.createLinearGradient(0,y0,0,y1);stops.forEach(s=>g.addColorStop(s[0],s[1]));return g;}
function at(x,y,s,flip,fn){ctx.save();ctx.translate(x,y);ctx.scale(s*(flip||1),s);fn();ctx.restore();}
function glow(x,y,r,c,a=.8){ctx.save();ctx.globalCompositeOperation='screen';const g=ctx.createRadialGradient(x,y,4,x,y,r);g.addColorStop(0,`rgba(${c},${a})`);g.addColorStop(.45,`rgba(${c},${a*.38})`);g.addColorStop(1,`rgba(${c},0)`);ctx.fillStyle=g;ctx.fillRect(x-r,y-r,r*2,r*2);ctx.restore();}

// ---------- BIRDS (wing flap = sin(t)) ----------
function wing(x,y,len,ang,c){const tx=x+Math.cos(ang)*len,ty=y+Math.sin(ang)*len;
 CV([[x,y],[x+len*.45,y-len*.28],[tx,ty],[x+len*.55,y+len*.10],[x+len*.18,y+len*.16]],c,5);}
export function birdFlock(cx,cy,s=1,t=0,n=9,c='#1E2A3A'){at(cx,cy,s,1,()=>{
 for(let i=0;i<n;i++){const row=Math.ceil(i/2),side=i===0?0:(i%2?1:-1);
  const x=side*row*120,y=row*74+Math.sin(t*2+i)*10,fl=Math.sin(t*7+i*1.3)*.65;
  Q([[x-52,y-fl*40],[x-18,y-8],[x,y+6]],9,c);Q([[x,y+6],[x+18,y-8],[x+52,y-fl*40]],9,c);
  E(x,y+8,20,11,c);D(x+22,y,9,c);}});}
export function parrot(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const fl=Math.sin(t*9)*.5;
 CV([[-90,30],[-230,150+fl*40],[-250,190],[-70,80]],'#0E7C7B',5); // long tail
 wing(-10,-20,190,-2.5+fl,'#1FA84E');E(0,0,105,72,'#2EB85C',-.25,6);E(28,22,62,46,'#FFE9A8',-.2,0,.9);
 D(92,-58,52,'#2EB85C',6);P([[132,-72],[188,-44],[136,-22]],'#E83A3A',5);P([[136,-30],[168,-20],[138,-6]],'#F2B01E',4);
 D(104,-70,11,'#FFF');D(107,-70,6,INK);Q([[60,-104],[92,-128],[128,-104]],8,'#E83A3A');
 L(-30,66,-36,104,9,'#8A5A2A');L(24,66,20,104,9,'#8A5A2A');});}
export function peacockFlight(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const fl=Math.sin(t*5.5)*.45;
 for(let i=0;i<7;i++){const a=.55+i*.16;Q([[-60,20],[-60-Math.cos(a)*300,20+Math.sin(a)*300]],16,'#0E7C7B');
  E(-60-Math.cos(a)*310,20+Math.sin(a)*310,30,20,'#1450A0',a,4);D(-60-Math.cos(a)*310,20+Math.sin(a)*310,10,'#F2B01E');}
 wing(-6,-16,230,-2.65+fl,'#1450A0');E(10,0,115,66,'#1B6AC9',-.2,6);Q([[86,-34],[128,-108],[158,-132]],30,'#1B6AC9');
 D(166,-140,40,'#1B6AC9',6);P([[200,-148],[252,-132],[202,-118]],'#8A5A2A',4);D(176,-150,8,'#FFF');D(179,-150,4.5,INK);
 for(let i=-1;i<=1;i++){L(160,-176,160+i*26,-224,6,'#1450A0');D(160+i*26,-230,11,'#F2B01E',3);}});}
export function garudaSilhouette(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const fl=Math.sin(t*3.2)*.30,c='#241038';
 wing(-30,-30,430,Math.PI+.28-fl,c);wing(30,-30,430,-.28+fl,c);
 CV([[-58,-40],[58,-40],[40,170],[0,250],[-40,170]],c,0);D(0,-96,56,c);
 P([[-24,-132],[0,-196],[24,-132]],c,0);P([[38,-104],[104,-82],[40,-64]],'#F2B01E',4);
 D(20,-104,9,'#FFD968');glow(0,-40,330,'255,190,80',.28);
 L(-26,220,-60,300,20,c);L(26,220,60,300,20,c);});}
export function crow(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const fl=Math.sin(t*10)*.55,c='#14161E';
 CV([[-80,16],[-210,86+fl*30],[-220,118],[-64,58]],c,4);wing(-8,-14,200,-2.6+fl,'#232838');
 E(0,0,102,64,c,-.2,5);D(88,-50,46,c,5);P([[126,-60],[196,-42],[128,-28]],'#2E3448',4);
 D(100,-60,9,'#FFF');D(103,-60,5,INK);Q([[-40,-44],[30,-66],[84,-70]],7,'#3A4A6E',.8);});}
export function swan(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const bob=Math.sin(t*1.8)*7;
 E(0,86+bob,190,20,'#9FE3E8',0,0,.55);E(0,96+bob,130,13,'#FFFFFF',0,0,.5);
 CV([[-150,40+bob],[-60,-28+bob],[110,-18+bob],[168,42+bob],[60,76+bob],[-90,74+bob]],'#FFFFFF',6);
 wing(-30,-6+bob,190,-2.9+Math.sin(t*1.8)*.08,'#E8EEF4');
 Q([[118,6+bob],[168,-96+bob],[132,-168+bob],[178,-196+bob]],34,'#FFFFFF');
 D(188,-202+bob,38,'#FFFFFF',6);P([[220,-212+bob],[282,-192+bob],[222,-178+bob]],'#F28C13',4);
 D(196,-212+bob,8,INK);D(150,-186+bob,12,'#F28C13',0,.85);});}
export function owl(x,y,s=1,t=0){at(x,y,s,1,()=>{const blink=(t%3.4)>3.22?.12:1,look=Math.sin(t*.7)*10;
 E(0,0,118,152,'#7A4A22',0,7);E(0,52,80,96,'#E8D2A8',0,0,.95);
 wing(-92,-30,150,2.5,'#5E3714');wing(92,-30,150,.65,'#5E3714');
 D(-46,-66,44,'#FFF3DC',6);D(46,-66,44,'#FFF3DC',6);
 E(-46+look,-66,17,17*blink,INK);E(46+look,-66,17,17*blink,INK);
 D(-40+look,-73,6,'#FFF');D(52+look,-73,6,'#FFF');
 P([[-14,-28],[14,-28],[0,-2]],'#F28C13',4);
 P([[-104,-138],[-58,-196],[-34,-130]],'#5E3714',5);P([[104,-138],[58,-196],[34,-130]],'#5E3714',5);
 for(let i=0;i<12;i++)Q([[-52+(i%4)*34,6+Math.floor(i/4)*44],[-38+(i%4)*34,26+Math.floor(i/4)*44]],6,'#B8895A',.8);});}

// ---------- CINEMATIC LIGHTING ----------
export function vignette(strength=.62){const g=ctx.createRadialGradient(540,900,340,540,960,1180);
 g.addColorStop(0,'rgba(0,0,0,0)');g.addColorStop(.68,'rgba(0,0,0,0)');g.addColorStop(1,`rgba(4,2,10,${strength})`);
 ctx.fillStyle=g;ctx.fillRect(-300,-300,W+600,H+600);}
export function lightGlow(x,y,r=360,c='255,196,90',t=0){glow(x,y,r*(1+Math.sin(t*2.6)*.05),c,.85);
 glow(x,y,r*.42,c,.95);D(x,y,Math.max(6,r*.045),'#FFF6DC',0,.95);}
export function bloomHalo(x,y,r=300,c='255,214,110',t=0){ctx.save();ctx.globalCompositeOperation='screen';
 for(let i=0;i<4;i++){ctx.beginPath();ctx.arc(x,y,r*(.55+i*.18)+Math.sin(t*2+i)*8,0,TAU);
  ctx.strokeStyle=`rgba(${c},${.34-i*.07})`;ctx.lineWidth=26-i*5;ctx.stroke();}ctx.restore();glow(x,y,r*1.15,c,.5);}
export function godRayShafts(x,y,t=0,n=6,spread=1){ctx.save();ctx.globalCompositeOperation='screen';
 for(let i=0;i<n;i++){const a=Math.PI/2+(i-(n-1)/2)*.17*spread+Math.sin(t*.5+i)*.02,len=1500;
  P([[x+Math.cos(a-.035)*60,y+Math.sin(a-.035)*60],[x+Math.cos(a)*len,y+Math.sin(a)*len],
     [x+Math.cos(a+.035)*60,y+Math.sin(a+.035)*60]],'rgba(255,232,170,.13)',0);}
 ctx.restore();glow(x,y,420,'255,230,160',.55);}
export function lampGlowPool(x,y,s=1,t=0){at(x,y,s,1,()=>{glow(0,-60,300,'255,180,70',.8);
 E(0,66,250,44,'rgba(255,190,90,.30)');E(0,66,150,26,'rgba(255,220,150,.34)');});}
export function rimLightArc(x,y,r,a0,a1,c='255,220,150',w=12){ctx.save();ctx.globalCompositeOperation='screen';
 ctx.beginPath();ctx.arc(x,y,r,a0,a1);ctx.strokeStyle=`rgba(${c},.9)`;ctx.lineWidth=w;ctx.lineCap='round';ctx.stroke();
 ctx.beginPath();ctx.arc(x,y,r,a0,a1);ctx.strokeStyle=`rgba(${c},.32)`;ctx.lineWidth=w*2.6;ctx.stroke();ctx.restore();}
export function chiaroscuro(t=0){const g=ctx.createLinearGradient(0,0,W,H);
 g.addColorStop(0,'rgba(0,0,8,.72)');g.addColorStop(.46,'rgba(0,0,8,.18)');g.addColorStop(.72,'rgba(255,190,90,.10)');g.addColorStop(1,'rgba(0,0,8,.8)');
 ctx.fillStyle=g;ctx.fillRect(-300,-300,W+600,H+600);vignette(.72);}
export function colourGrade(kind='dusk'){const m={dawn:'255,170,110',dusk:'255,120,60',night:'70,100,200',
 noon:'255,240,190',storm:'110,120,170',fire:'255,90,30',heaven:'255,226,150'}[kind]||'255,170,110';
 ctx.save();ctx.globalCompositeOperation='overlay';ctx.fillStyle=`rgba(${m},.30)`;ctx.fillRect(-300,-300,W+600,H+600);ctx.restore();
 ctx.save();ctx.globalCompositeOperation='soft-light';ctx.fillStyle=`rgba(${m},.55)`;ctx.fillRect(-300,-300,W+600,H+600);ctx.restore();}

// ---------- CLOUDS PER ENVIRONMENT (drift with t) ----------
export function cloudPuff(x,y,s,c,a=.92){ctx.save();ctx.globalAlpha=a;
 E(x,y,150*s,58*s,c);E(x-105*s,y+24*s,105*s,44*s,c);E(x+112*s,y+22*s,118*s,48*s,c);
 E(x-38*s,y-38*s,92*s,52*s,c);E(x+52*s,y-30*s,84*s,46*s,c);ctx.restore();}
export function cloudsEnv(kind='dawn',t=0){const conf={
 storm:{c:'#332C4C',hi:'#554E78',n:7,y:150,sp:26,a:.96},monsoon:{c:'#46536E',hi:'#6E82A6',n:7,y:180,sp:34,a:.94},
 dawn:{c:'#FFD9C2',hi:'#FFF0DC',n:5,y:260,sp:15,a:.9},sunset:{c:'#F79A6E',hi:'#FFD2A0',n:5,y:300,sp:13,a:.9},
 night:{c:'#1C2748',hi:'#2E3E6E',n:5,y:230,sp:10,a:.85},heaven:{c:'#FFF0C8',hi:'#FFFFFF',n:6,y:340,sp:12,a:.95},
 cosmic:{c:'#3A2066',hi:'#7A4AC9',n:6,y:300,sp:8,a:.8}}[kind]||{c:'#FFF',hi:'#FFF',n:5,y:260,sp:14,a:.9};
 for(let i=0;i<conf.n;i++){const s=.75+rnd(i*7)*1.05;
  const x=((rnd(i*11)*1500+t*conf.sp*(0.7+rnd(i)*0.7))%1500)-210,y=conf.y+rnd(i*11+1)*430;
  cloudPuff(x,y+16*s,s,conf.c,conf.a);cloudPuff(x-14*s,y-8*s,s*.82,conf.hi,conf.a*.75);}
 if(kind==='storm'||kind==='monsoon')K2.rain2(t);
 if(kind==='heaven')for(let i=0;i<26;i++)D(rnd(i*3)*W,300+rnd(i*3+1)*1100,3+rnd(i)*4,'#FFD968',0,.5+.5*Math.abs(Math.sin(t*2+i)));
 if(kind==='cosmic')for(let i=0;i<110;i++)D(rnd(i*3)*W,rnd(i*3+1)*H,1.5+rnd(i)*3,'#E8DCFF',0,.4+.6*Math.abs(Math.sin(t*1.6+i)));}

// ---------- TIMING SKIES ----------
export function timingSky(kind='sunrise',t=0){const pal={
 sunrise:['#FFE9C4','#FFB36B','#B84A6E'],morning:['#FFF6DC','#BFE8F4','#5EA8C9'],
 noon:['#FFFBE8','#A8DCF2','#2E8FB8'],evening:['#FFDF9E','#F59A52','#7A3E5E'],
 sunset:['#FFD98A','#F06A3A','#3E2452'],dusk:['#C98AB8','#5E3E7A','#18102E'],
 night:['#24335E','#101A38','#050814'],midnight:['#101A3E','#070D24','#02040E']}[kind]||['#FFE9C4','#FFB36B','#B84A6E'];
 ctx.fillStyle=grad(0,H,[[0,pal[0]],[.5,pal[1]],[1,pal[2]]]);ctx.fillRect(-300,-300,W+600,H+600);
 const sun={sunrise:[300,980],morning:[760,520],noon:[540,300],evening:[300,760],sunset:[780,1020]}[kind];
 if(sun)K3.suryaDisc(sun[0],sun[1],kind==='noon'?.9:1.15,t);
 if(kind==='dusk'||kind==='night'||kind==='midnight'){
  for(let i=0;i<(kind==='dusk'?50:140);i++)D(rnd(i*3)*W,rnd(i*3+1)*1150,1.6+rnd(i)*3,'#FFF8E1',0,.4+.6*Math.abs(Math.sin(t*1.8+i)));
  K3.moonDisc(kind==='midnight'?540:800,kind==='midnight'?430:520,1,t);}
 cloudsEnv(kind==='night'||kind==='midnight'||kind==='dusk'?'night':kind==='sunset'||kind==='evening'?'sunset':'dawn',t);}

// ---------- ENVIRONMENTS ----------
function hills(y,c1,c2,t=0){CV([[-60,y+300],[-60,y+60],[240,y-90],[520,y+40],[800,y-120],[1140,y+30],[1140,y+300]],c1,0,.95);
 CV([[-60,y+340],[-60,y+180],[320,y+40],[640,y+170],[940,y+60],[1140,y+190],[1140,y+340]],c2,0,.97);}
export function envRockyHills(t=0){timingSky('evening',t);hills(1050,'#8A5A48','#5E3A2A',t);
 K3.rocks(180,1500,1.5);K3.rocks(880,1580,1.2);K3.rocks(540,1720,1.9);
 ctx.fillStyle='#4A2C1A';ctx.fillRect(-300,1640,W+600,560);K2.grassField(1680,t,3);
 birdFlock(540,420,.8,t,7,'#2A1A2E');vignette(.45);}
export function envForest(t=0){timingSky('morning',t);hills(980,'#2E6E3A','#1E4A2A',t);
 K2.banyan(150,1560,1.25,t);K3.peepalTree(920,1580,1.15);K3.mangoTree(540,1660,.95);
 ctx.fillStyle='#1E4020';ctx.fillRect(-300,1600,W+600,600);K2.grassField(1640,t);
 godRayShafts(540,120,t,6,.9);K2.fireflies2(t);parrot(760,760,.85,t,-1);vignette(.5);}
export function envGrassland(t=0){timingSky('sunrise',t);hills(1080,'#C9A84E','#8AA84E',t);
 ctx.fillStyle='#6E9A3E';ctx.fillRect(-300,1480,W+600,720);K2.grassField(1520,t);
 K3.flowerCluster(220,1620,1.1,'marigold');K3.flowerCluster(860,1660,1,'lotus');
 K2.deer2(760,1500,.95,t);birdFlock(420,380,.75,t,9);windLeaves(t);vignette(.38);}
export function envMahalInside(t=0){ // dark cinematic palace hall, teal throne, gold pillars/lamps
 ctx.fillStyle=grad(0,H,[[0,'#0A1420'],[.55,'#12242E'],[1,'#060A12']]);ctx.fillRect(-300,-300,W+600,H+600);
 CV([[140,300],[540,120],[940,300],[940,1500],[140,1500]],'#16303A',6);
 for(const px of[190,890]){ctx.fillStyle='#8A5A14';ctx.fillRect(px-52,300,104,1240);
  ctx.fillStyle='#F2B01E';ctx.fillRect(px-66,286,132,64);ctx.fillRect(px-66,1450,132,70);
  for(let i=0;i<9;i++)D(px,430+i*118,13,'#FFD968',3);lampGlowPool(px,1180,.8,t);}
 K3.singhasan(540,1330,1.35,t);K3.toranGarland(540,330,1.25);
 K3.diyaRow(210,1560,7,110,t);K2.dustMotes(t);godRayShafts(540,180,t,5,.7);
 chiaroscuro(t);}
export function envHeaven(t=0){timingSky('morning',t);cloudsEnv('heaven',t);
 K3.palaceComplex(540,1180,1.05,t);cloudPuff(240,1420,1.7,'#FFF6DC',.97);cloudPuff(840,1460,1.9,'#FFF0C8',.97);
 cloudPuff(540,1620,2.2,'#FFFFFF',.98);K3.auraLight(540,620,1.1,t);
 peacockFlight(300,700,.8,t,1);swan(800,860,.8,t,-1);bloomHalo(540,620,300,'255,226,150',t);}
export function envCosmic(t=0){ctx.fillStyle=grad(0,H,[[0,'#160A36'],[.55,'#2A1452'],[1,'#050210']]);ctx.fillRect(-300,-300,W+600,H+600);
 cloudsEnv('cosmic',t);
 for(const [x,y,r,c] of[[260,520,120,'#C95A8A'],[820,760,86,'#3AB8C9'],[640,1280,150,'#7A4AC9'],[240,1500,64,'#F2B01E']]){
  glow(x,y,r*2.6,c==='#F2B01E'?'255,190,80':'190,140,255',.55);D(x,y,r,c,6);
  ctx.save();ctx.beginPath();ctx.ellipse(x,y,r*1.7,r*.34,-.35,0,TAU);ctx.strokeStyle='rgba(255,233,190,.75)';ctx.lineWidth=12;ctx.stroke();ctx.restore();}
 bloomHalo(540,940,260,'190,150,255',t);vignette(.55);}
export function envPalaceExterior(t=0){timingSky('sunset',t);K3.palaceComplex(540,1240,1.35,t);
 K3.toranGarland(540,1010,1.1);K3.diyaRow(180,1620,7,120,t);
 ctx.fillStyle='#3A1C2E';ctx.fillRect(-300,1660,W+600,540);K2.grassField(1700,t,5);
 birdFlock(540,360,.8,t,9,'#2E1430');lampGlowPool(200,1500,.9,t);lampGlowPool(880,1500,.9,t);vignette(.48);}
export function envFlyingChariotSky(t=0){timingSky('sunrise',t);cloudsEnv('heaven',t);
 cloudPuff(200,1560,2,'#FFF0DC',.96);cloudPuff(880,1620,2.2,'#FFE3C2',.96);cloudPuff(540,1780,2.6,'#FFFFFF',.98);
 at(500,980+Math.sin(t*1.4)*22,.92,1,()=>K2.chariot(0,0,1,t));
 godRayShafts(300,140,t,5,.8);birdFlock(780,520,.7,t,7);vignette(.4);}
export function envRiverbank(t=0){timingSky('dawn'==='dawn'?'sunrise':'morning',t);hills(1020,'#4E8A6E','#2E5E4A',t);
 K3.riverFlow(1500,t);K3.lotusPond(540,1660,1.25,t);
 K2.banyan(140,1500,1.1,t);K3.mangoTree(930,1520,1);
 swan(700,1420,.85,t,-1);K2.dustMotes(t);vignette(.42);}
export function envBattlefieldDawn(t=0){timingSky('sunrise',t);hills(1060,'#9A5A3A','#5E3420',t);
 ctx.fillStyle='#6E4020';ctx.fillRect(-300,1520,W+600,680);
 K3.soldierFormation(540,1560,1.05,t);K2.chariot(220,1420,.8,t);K2.chariot(860,1420,.8,t);
 for(let i=0;i<5;i++)L(140+i*200,1500,140+i*200,1080,10,'#3A2410'),P([[140+i*200,1080],[252+i*200,1116],[140+i*200,1160]],i%2?'#B51E2E':'#F28C13',4);
 crow(820,560,.8,t,-1);K2.dustMotes(t);colourGrade('dawn');vignette(.52);}

// ---------- FIGHT MOMENTS ----------
export function arrowFlight(x,y,ang=0,u=.5,t=0){const px=x+Math.cos(ang)*u*760,py=y+Math.sin(ang)*u*760-Math.sin(u*Math.PI)*90;
 ctx.save();ctx.translate(px,py);ctx.rotate(ang-Math.cos(u*Math.PI)*.22);
 for(let i=1;i<6;i++)L(-i*44,i*3,-i*44+34,i*3,7-i,'rgba(255,214,110,.55)');
 K3.arrow(0,0,1.15,0);glow(56,0,90,'255,200,90',.7);ctx.restore();}
export function chakraThrow(x,y,u=.5,t=0){const px=x+u*720,py=y-Math.sin(u*Math.PI)*150;
 for(let i=1;i<5;i++)glow(px-i*70,py+i*8,80,'255,200,90',.3);
 K2.chakra(px,py,1.05,t*9);bloomHalo(px,py,120,'255,214,110',t);}
export function swordClashSpark(x,y,t=0,s=1){at(x,y,s,1,()=>{glow(0,0,260,'255,220,150',.95);
 for(let i=0;i<14;i++){const a=i/14*TAU+((t*7)%1)*.4,len=90+rnd(i+Math.floor(t*9))*170;
  L(Math.cos(a)*22,Math.sin(a)*22,Math.cos(a)*len,Math.sin(a)*len,7,'#FFE9A8',.95);
  D(Math.cos(a)*len,Math.sin(a)*len,7,'#FFB52E',0,.95);}
 D(0,0,30,'#FFF6DC');});}
export function shieldBlock(x,y,s=1,t=0){K3.shield(x,y,s);rimLightArc(x,y,235*s,-1.2,1.2,'255,220,150',13);
 swordClashSpark(x+210*s,y-40*s,t,.75);}
export function bowDrawPose(x,y,s=1,u=.6,t=0){at(x,y,s,1,()=>{K3.ramBow(0,0,1.15,-.12);
 L(38,-300,38-u*150,0,7,'#FFE9BE');L(38-u*150,0,38,300,7,'#FFE9BE');
 K3.arrow(60-u*120,0,1.1,0);glow(150-u*120,0,80,'255,200,90',.55);});}
export function bowReleasePose(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.ramBow(0,0,1.15,-.12);
 Q([[38,-300],[74,0],[38,300]],7,'#FFE9BE');swordClashSpark(70,0,t,.55);});
 arrowFlight(x+90*s,y,-.06,.45,t);}
export function explosionBurst(x,y,s=1,t=0){at(x,y,s,1,()=>{glow(0,0,520,'255,150,50',.95);
 for(let i=0;i<18;i++){const a=i/18*TAU,len=210+rnd(i)*230+Math.sin(t*11+i)*26;
  CV([[Math.cos(a)*40,Math.sin(a)*40],[Math.cos(a+.16)*len*.62,Math.sin(a+.16)*len*.62],
      [Math.cos(a)*len,Math.sin(a)*len],[Math.cos(a-.16)*len*.62,Math.sin(a-.16)*len*.62]],
     i%3?'#F06A1E':'#FFC93B',0,.92);}
 D(0,0,118,'#FFE9A8',0,.95);D(0,0,66,'#FFF6DC');
 for(let i=0;i<30;i++){const a=rnd(i*3)*TAU,r=140+rnd(i*3+1)*360;D(Math.cos(a)*r,Math.sin(a)*r,5+rnd(i)*8,'#FFB52E',0,.9);}});}
export function divineAstraGlow(x,y,s=1,t=0){bloomHalo(x,y,240*s,'255,214,110',t);
 K3.auraLight(x,y,s,t);lightGlow(x,y,300*s,'255,220,150',t);}

// ---------- MOVEMENTS ----------
export function handBlessing(x,y,s=1,t=0){at(x,y,s,1,()=>{const bob=Math.sin(t*2)*8;
 E(0,bob,64,84,'#E59A4E',0,7);for(let i=0;i<4;i++)L(-42+i*28,-58+bob,-48+i*30,-138+bob,17,'#E59A4E');
 L(58,6+bob,104,-44+bob,17,'#E59A4E');D(0,8+bob,20,'#B51E2E',4);glow(0,-40+bob,170,'255,214,110',.55);});}
export function handPointing(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{E(0,0,62,58,'#E59A4E',0,7);
 L(38,-22,168,-34,22,'#E59A4E');D(176,-35,15,'#E59A4E',5);
 for(let i=0;i<3;i++)Q([[34,8+i*22],[86,2+i*24],[52,30+i*20]],17,'#C96F2E');});}
export function handHolding(x,y,s=1,t=0){at(x,y,s,1,()=>{E(0,26,78,52,'#E59A4E',0,7);
 for(let i=0;i<4;i++)Q([[-58+i*36,6],[-44+i*36,-44],[-18+i*36,-6]],18,'#E59A4E');
 glow(0,-52,130,'255,214,110',.6);D(0,-52,26,'#FFD968',5);});}
export function weaponSwingArc(x,y,s=1,u=.5,t=0){at(x,y,s,1,()=>{const a=lerp(-2.2,.5,u);
 ctx.save();ctx.globalCompositeOperation='screen';
 ctx.beginPath();ctx.arc(0,0,330,-2.2,a);ctx.strokeStyle='rgba(255,233,190,.5)';ctx.lineWidth=64;ctx.stroke();ctx.restore();
 ctx.save();ctx.rotate(a);K3.talwar(330,0,1.15,Math.PI/2);ctx.restore();
 swordClashSpark(Math.cos(a)*330,Math.sin(a)*330,t,.6);});}
export function poseOffset(kind='walk',t=0){const s=Math.sin(t*6),c=Math.cos(t*6);
 return {walk:{x:0,y:Math.abs(s)*-14,rot:s*.03,leg:s,arm:-s},
 run:{x:0,y:Math.abs(Math.sin(t*9))*-30,rot:.09,leg:Math.sin(t*9),arm:-Math.sin(t*9)},
 fly:{x:Math.sin(t*1.6)*16,y:Math.sin(t*2.2)*26,rot:-.32+Math.sin(t*2.2)*.05,leg:.4,arm:-1},
 bow:{x:0,y:44+Math.sin(t*1.8)*6,rot:.38,leg:0,arm:1},
 kneel:{x:0,y:150,rot:.14,leg:-1,arm:1},
 idle:{x:0,y:Math.sin(t*1.9)*7,rot:Math.sin(t*1.9)*.012,leg:0,arm:Math.sin(t*1.9)*.12}}[kind]||{x:0,y:0,rot:0,leg:0,arm:0};}
export function windCloth(x,y,s=1,t=0,c='#B51E2E'){at(x,y,s,1,()=>{const w=Math.sin(t*4.2)*26;
 CV([[0,0],[170,-52+w],[330,-6+w*1.5],[300,64+w],[160,44],[0,84]],c,6);
 Q([[20,34],[180,6+w],[322,58+w*1.4]],7,'#FFD968',.9);});}
export function windHair(x,y,s=1,t=0){at(x,y,s,1,()=>{for(let i=0;i<7;i++){const w=Math.sin(t*4.6+i)*22;
 Q([[0,i*16-48],[-120,i*20-58+w],[-238,i*26-30+w*1.6]],13,'#241108');}});}
export function windLeaves(t=0,n=26){for(let i=0;i<n;i++){
 const x=((rnd(i*3)*1300+t*(90+rnd(i)*110))%1300)-110,y=260+rnd(i*3+1)*1250+Math.sin(t*2.4+i)*44;
 E(x,y,17,9,i%3?'#3E7A2E':'#F28C13',t*2+i,3,.92);}}
export function animalGallopLegs(x,y,s=1,t=0,c='#7A4A22'){at(x,y,s,1,()=>{const g=Math.sin(t*9);
 L(-90,0,-150+g*70,120,26,c);L(-50,0,-30-g*80,126,26,c);
 L(80,0,150-g*70,120,26,c);L(120,0,96+g*80,126,26,c);});}
export function trunkSway(x,y,s=1,t=0){at(x,y,s,1,()=>{const w=Math.sin(t*1.9)*34;
 Q([[0,0],[30,150],[w,300],[w+58,392]],54,'#8A93A6');Q([[0,0],[30,150],[w,300],[w+58,392]],30,'#A9B4C6');});}
export function tailWave(x,y,s=1,t=0,c='#C96F2E'){at(x,y,s,1,()=>{const w=Math.sin(t*3.4)*46;
 Q([[0,0],[-120,-90+w],[-150,-260+w*1.4],[-70,-380+w]],26,c);D(-66,-392+w,30,'#3A1C08',5);});}

// ---------- MAP BEAT ----------
export function parchmentMap(t=0){ctx.fillStyle=grad(0,H,[[0,'#F6DCAC'],[.6,'#EBC98C'],[1,'#C99A58']]);
 ctx.fillRect(-300,-300,W+600,H+600);
 for(let i=0;i<420;i++)D(rnd(i*3)*W,rnd(i*3+1)*H,2+rnd(i)*5,'#B8895A',0,.35);
 ctx.save();ctx.strokeStyle='#8A5A2A';ctx.lineWidth=10;ctx.strokeRect(64,120,W-128,H-300);ctx.restore();
 // land masses + mountains + forests
 CV([[140,420],[420,300],[620,470],[520,760],[220,820],[120,600]],'#D8B878',6,.9);
 CV([[640,900],[940,820],[980,1200],[760,1420],[600,1180]],'#D8B878',6,.9);
 for(const [x,y] of[[300,560],[430,640],[760,1080],[860,1180]]){
  P([[x-70,y+50],[x,y-90],[x+70,y+50]],'#8A6A48',5);P([[x-24,y-38],[x,y-90],[x+24,y-38]],'#FFF6DC',3);}
 for(let i=0;i<16;i++){const x=180+rnd(i*5)*720,y=900+rnd(i*5+1)*560;
  P([[x-26,y+34],[x,y-52],[x+26,y+34]],'#3E7A2E',4);L(x,y+34,x,y+62,8,'#6B3A14');}
 // glowing river path
 const river=[[180,1500],[360,1240],[330,980],[540,820],[700,620],[880,420]];
 Q(river,34,'rgba(47,168,184,.45)');Q(river,15,'#2FA8B8');Q(river,5,'#BFF2F8');
 glow(540,820,240,'120,220,240',.45);
 // route dots (animated reveal)
 const route=[[220,1460],[420,1280],[560,1040],[720,860],[860,620]];
 for(let i=0;i<route.length-1;i++)for(let j=0;j<8;j++){const u=j/8;
  if((i*8+j)/32<((t*.14)%1.25))D(lerp(route[i][0],route[i+1][0],u),lerp(route[i][1],route[i+1][1],u),9,'#B51E2E',3);}
 for(const [x,y] of[route[0],route[4]]){D(x,y,24,'#B51E2E',6);D(x,y,10,'#FFD968');}
 // compass rose
 at(850,330,.8,1,()=>{for(let i=0;i<8;i++){const a=i/8*TAU;
  P([[0,0],[Math.cos(a-.16)*34,Math.sin(a-.16)*34],[Math.cos(a)*96,Math.sin(a)*96],[Math.cos(a+.16)*34,Math.sin(a+.16)*34]],
    i%2?'#8A5A2A':'#B51E2E',3);}D(0,0,17,'#FFD968',4);});
 vignette(.5);}

// ---------- HANUMAN (detailed) ----------
function hanumanBody(pose,t){const bob=pose==='fly'?Math.sin(t*2.2)*16:Math.sin(t*1.9)*6;
 const skin='#C97A3E',skinL='#E8A05E',face='#E8B8A0';
 // tail curve behind
 tailWave(-120,240+bob,1.05,t,'#B86A34');
 // legs by pose
 if(pose==='kneel'){Q([[-40,250],[90,330],[190,338]],64,skin);Q([[30,250],[-70,380],[-170,392]],64,skin);
  E(212,342,58,24,face,0,6);E(-196,396,58,24,face,0,6);}
 else if(pose==='fly'){Q([[-30,250],[-190,360],[-330,420]],62,skin);Q([[40,250],[-90,430],[-220,540]],62,skin);
  E(-352,428,58,24,face,-.4,6);E(-242,550,58,24,face,-.6,6);}
 else{Q([[-36,250],[-70,470],[-56,660]],64,skin);Q([[44,250],[86,470],[72,660]],64,skin);
  E(-40,676,62,25,face,0,6);E(90,676,62,25,face,0,6);}
 // dhoti + sash
 CV([[-128,120+bob],[128,120+bob],[104,300+bob],[30,238+bob],[-18,318+bob],[-104,300+bob]],'#E86A1E',7);
 Q([[-118,168+bob],[0,206+bob],[118,168+bob]],13,'#FFD968');K2.bangles(-118,60+bob,.8);
 // torso (broad chest)
 CV([[-138,-210+bob],[-70,-292+bob],[82,-292+bob],[146,-196+bob],[112,132+bob],[-112,132+bob]],skin,8);
 E(-58,-128+bob,66,86,skinL,-.2,0,.85);E(64,-128+bob,66,86,skinL,.2,0,.85);
 Q([[-112,-40+bob],[0,26+bob],[112,-40+bob]],8,'#8A4A1E',.8);
 // sacred thread + necklaces + garland
 Q([[-104,-252+bob],[96,96+bob]],11,'#FFF3DC');Q([[-88,-262+bob],[112,72+bob]],7,'#FFE9BE');
 K2.necklaces(0,-268+bob,1.05);K2.flowerGarland(0,-250+bob,1.15,t);
 // arms by pose
 if(pose==='kneel'){Q([[-128,-210+bob],[-190,-40+bob],[-58,54+bob]],58,skin);
  Q([[138,-210+bob],[196,-40+bob],[62,54+bob]],58,skin);
  E(-26,66+bob,36,66,face,-.5,6);E(30,66+bob,36,66,face,.5,6);} // palms joined
 else if(pose==='fly'){Q([[138,-210+bob],[330,-330+bob],[520,-400+bob]],58,skin); // fist forward
  D(552,-408+bob,52,face,7);Q([[-128,-210+bob],[-300,-60+bob],[-430,60+bob]],58,skin);
  E(-452,76+bob,40,62,face,.7,6);}
 else if(pose==='mountain'){Q([[138,-210+bob],[300,-430+bob],[360,-640+bob]],58,skin);
  E(366,-662+bob,42,58,face,0,6);Q([[-128,-210+bob],[-270,-20+bob],[-330,150+bob]],58,skin);
  E(-340,172+bob,40,62,face,.4,6);}
 else if(pose==='chest'){Q([[-128,-210+bob],[-250,-90+bob],[-96,-60+bob]],58,skin);
  Q([[138,-210+bob],[258,-90+bob],[104,-60+bob]],58,skin);
  E(-84,-56+bob,38,60,face,-.8,6);E(92,-56+bob,38,60,face,.8,6);}
 else{Q([[138,-210+bob],[292,-330+bob],[372,-520+bob]],58,skin); // gada arm up
  E(380,-544+bob,42,58,face,0,6);Q([[-128,-210+bob],[-282,-30+bob],[-348,160+bob]],58,skin);
  E(-358,184+bob,40,62,face,.4,6);}
 K2.armlet(-150,-196+bob,.95);K2.armlet(158,-196+bob,.95);
 // head: monkey face, ears, crown
 D(-128,-392+bob,44,skin,7);D(128,-392+bob,44,skin,7);
 D(-128,-392+bob,22,'#E8A0A0');D(128,-392+bob,22,'#E8A0A0');
 E(0,-400+bob,122,132,skin,0,8);
 E(0,-330+bob,88,72,face,0,6); // muzzle
 E(-30,-356+bob,15,11,'#8A4A3A');E(30,-356+bob,15,11,'#8A4A3A');
 Q([[-44,-300+bob],[0,-282+bob],[44,-300+bob]],9,'#7E2A1E');
 const blink=(t%3.6)>3.42?.15:1;
 E(-46,-438+bob,25,17*blink,'#FFF');E(46,-438+bob,25,17*blink,'#FFF');
 D(-42,-438+bob,10,INK);D(50,-438+bob,10,INK);
 Q([[-76,-478+bob],[-46,-492+bob],[-16,-478+bob]],11,'#3A1C08');
 Q([[16,-478+bob],[46,-492+bob],[76,-478+bob]],11,'#3A1C08');
 L(0,-500+bob,0,-462+bob,13,'#E86A1E'); // tilak
 K2.mukut(0,-512+bob,1.02,0);
 if(pose==='chest'){ // chest-open Ram-Sita reveal suggestion
  glow(0,-120+bob,300,'255,214,110',.9);
  CV([[-92,-238+bob],[0,-170+bob],[92,-238+bob],[70,20+bob],[0,86+bob],[-70,20+bob]],'#FFF0C8',7);
  D(-34,-168+bob,27,'#3A6AC9',5);D(36,-168+bob,27,'#E8A05E',5); // Ram + Sita heads
  P([[-58,-196+bob],[-34,-238+bob],[-10,-196+bob]],'#F2B01E',4);
  P([[12,-196+bob],[36,-238+bob],[60,-196+bob]],'#F2B01E',4);
  CV([[-62,-140+bob],[-6,-140+bob],[-14,-6+bob],[-56,-6+bob]],'#2E5EA8',5);
  CV([[8,-140+bob],[64,-140+bob],[58,-6+bob],[16,-6+bob]],'#B51E2E',5);
  bloomHalo(0,-120+bob,190,'255,214,110',t);}
 return bob;}
export function hanuman(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const bob=hanumanBody('stand',t);
 K2.gada(392,-700+bob,1.25,.18);});}
export function hanumanFlying(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{ctx.rotate(-.30);
 windCloth(-210,-120,.9,t,'#E86A1E');hanumanBody('fly',t);});}
export function hanumanKneeling(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>hanumanBody('kneel',t));}
export function hanumanChestReveal(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>hanumanBody('chest',t));}
export function hanumanGiant(x,y,s=1,t=0,flip=1){at(x,y,s*1.9,flip,()=>{
 K3.auraLight(0,-240,1.5,t);const bob=hanumanBody('stand',t);K2.gada(392,-700+bob,1.25,.18);});
 vignette(.5);}
export function hanumanMountain(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const bob=hanumanBody('mountain',t);
 // Sanjeevani mountain on raised palm
 at(366,-700+bob,1,1,()=>{CV([[-230,60],[-150,-190],[-40,-330],[70,-250],[170,-90],[230,60]],'#4E7A4A',8);
  P([[-96,-252],[-40,-330],[16,-252],[-12,-282],[-40,-252],[-68,-282]],'#FFFFFF',5);
  for(let i=0;i<9;i++){const tx=-170+rnd(i*3)*330,ty=-40-rnd(i*3+1)*170;
   P([[tx-24,ty+30],[tx,ty-46],[tx+24,ty+30]],'#2E6E3A',4);}
  for(let i=0;i<12;i++){const hx=-180+rnd(i*7)*360,hy=-30-rnd(i*7+1)*220;
   glow(hx,hy,44,'150,255,170',.85);D(hx,hy,9,'#BFFFC8');}});});}
```

### kit5.js
```js
// Mythic Puppet V6 kit5 — demons, goddesses, avatars, kings, elements (2026-12-17).
// Original code-drawn shapes; technique only, no copied art/branding.
import { ctx, W, H, lerp, rnd, TAU } from './lib.js';
import * as K2 from './kit2.js'; import * as K3 from './kit3.js';
const INK='#2A1206';
function P(p,f,sw=6,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(p[0][0],p[0][1]);for(let i=1;i<p.length;i++)ctx.lineTo(p[i][0],p[i][1]);ctx.closePath();ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.lineJoin='round';ctx.stroke();}ctx.restore();}
function CV(p,f,sw=6,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();const m=(x,y)=>[(x[0]+y[0])/2,(x[1]+y[1])/2];let s=m(p[p.length-1],p[0]);ctx.moveTo(s[0],s[1]);for(let i=0;i<p.length;i++){const n=m(p[i],p[(i+1)%p.length]);ctx.quadraticCurveTo(p[i][0],p[i][1],n[0],n[1]);}ctx.closePath();ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.lineJoin='round';ctx.stroke();}ctx.restore();}
function D(x,y,r,f,sw=0,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.arc(x,y,r,0,TAU);ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.stroke();}ctx.restore();}
function E(x,y,rx,ry,f,rot=0,sw=0,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.ellipse(x,y,rx,ry,rot,0,TAU);ctx.fillStyle=f;ctx.fill();if(sw){ctx.strokeStyle=INK;ctx.lineWidth=sw;ctx.stroke();}ctx.restore();}
function L(x1,y1,x2,y2,w,c,a=1){ctx.save();ctx.globalAlpha=a;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.strokeStyle=c;ctx.lineWidth=w;ctx.lineCap='round';ctx.stroke();ctx.restore();}
function at(x,y,s,flip,fn){ctx.save();ctx.translate(x,y);ctx.scale(s*flip,s);fn();ctx.restore();}
function shadow(rx=240){E(0,14,rx,rx*.13,'#140802',0,0,.4);}
// generic detailed figure: origin at feet, ~900 tall
function fig(o={}){const{skin='#C96F2E',skinL='#E59A4E',cloth='#B51E2E',cloth2='#F2B01E',female=0,crown=1,beard=0,moustache=0,hair='#1E1208',armL=-.5,armR=.5,t=0,big=1}=o;
 const bob=Math.sin(t*1.8)*6;ctx.translate(0,bob);shadow(230*big);
 // legs / lower dress
 if(female){CV([[-95,-430],[95,-430],[150,0],[60,-18],[0,4],[-70,-14],[-150,0]],cloth,7);
  P([[-150,0],[150,0],[138,-46],[-138,-46]],cloth2,5);
  for(let i=-2;i<=2;i++)L(i*44,-410,i*58,-52,5,'rgba(255,233,190,.55)');}
 else{CV([[-88,-440],[88,-440],[112,-60],[42,-44],[8,-250],[-30,-44],[-112,-60]],cloth,7);
  P([[-112,-60],[112,-60],[104,-104],[-104,-104]],cloth2,5);L(-70,-430,70,-120,6,'rgba(255,233,190,.5)');}
 // feet
 E(-62,2,52,18,skin,0,5);E(66,2,52,18,skin,0,5);
 // torso
 CV([[-92,-700],[92,-700],[76,-430],[-76,-430]],skinL,7);
 if(female){CV([[-92,-700],[30,-716],[76,-560],[20,-438],[-76,-470]],cloth,6); // sari drape
  L(-84,-690,66,-452,12,cloth2);P([[-92,-700],[92,-700],[86,-622],[-86,-622]],cloth2,5);} // blouse band
 else{L(-78,-688,74,-448,15,'#FFE9BE');L(-78,-688,74,-448,5,cloth2);} // sacred thread
 // arms
 const arm=(sx,ang)=>{const ex=sx+Math.sin(ang)*250,ey=-660+Math.cos(ang)*250;
  L(sx,-660,(sx+ex)/2+Math.cos(ang)*34,( -660+ey)/2,52,skin);L((sx+ex)/2+Math.cos(ang)*34,(-660+ey)/2,ex,ey,44,skinL);
  D(ex,ey,34,skinL,5);for(let i=-1;i<=1;i++)L(ex,ey,ex+i*20,ey+42,11,skinL);
  E(sx+Math.sin(ang)*52,-660+Math.cos(ang)*52,40,22,'#F2B01E',ang,5); // armlet
  if(female)for(let i=0;i<3;i++)E(ex-Math.sin(ang)*(34+i*22),ey-Math.cos(ang)*(34+i*22),30,15,['#B51E2E','#F2B01E','#0E7C7B'][i],ang,4);};
 arm(-84,armL);arm(84,armR);
 // necklaces
 for(let i=0;i<3;i++){ctx.save();ctx.strokeStyle=i%2?'#FFE9BE':'#F2B01E';ctx.lineWidth=12-i*2;
  ctx.beginPath();ctx.arc(0,-706,58+i*30,.25,Math.PI-.25);ctx.stroke();ctx.restore();}
 D(0,-612,17,'#0E7C7B',5);
 // head
 D(0,-800,86,skinL,7);E(34,-782,44,58,skin,0,0,.55);
 // hair mass
 CV([[-88,-812],[-70,-900],[40,-916],[92,-842],[70,-768],[46,-852],[-30,-862],[-66,-770]],hair,6);
 if(female){D(-84,-736,42,hair,5);for(let i=0;i<7;i++)D(-112+((i*29)%58),-770+((i*37)%74),11,i%2?'#FF8FB2':'#FFD43B',3);}
 // face profile-ish front: almond eyes, brow, nose, lips, tilak
 for(const sx of[-34,38]){E(sx,-806,21,12,'#FFF8E8',0,4);D(sx+5,-806,7,INK);L(sx-24,-834,sx+24,-840,9,INK);}
 L(4,-800,-4,-762,8,skin);CV([[-20,-730],[24,-730],[8,-714],[-8,-714]],'#A8323E',4);
 L(0,-884,0,-842,10,'#FFF8E8');D(0,-858,6,'#B51E2E');
 if(moustache){CV([[-52,-742],[0,-728],[54,-742],[30,-716],[0,-724],[-30,-716]],hair,4);}
 if(beard){CV([[-62,-770],[62,-770],[44,-606],[0,-566],[-46,-610]],beard===2?'#E8E0D0':hair,6);
  for(let i=-2;i<=2;i++)L(i*20,-750,i*13,-606,5,'rgba(0,0,0,.25)');}
 // earrings
 D(-88,-776,15,'#F2B01E',4);D(88,-776,15,'#F2B01E',4);
 if(crown)K2.mukut(0,-884,1.05,Math.sin(t*1.8)*.02);
 return{bob};}
function horns(c='#E8DCC0',s=1){for(const d of[-1,1])CV([[d*62,-862],[d*150*s,-940],[d*176*s,-820],[d*92,-796]],c,6);}
function fangs(){P([[-34,-738],[-14,-738],[-24,-692]],'#FFF8E8',4);P([[16,-738],[36,-738],[26,-692]],'#FFF8E8',4);}
// ---------- DEMONS ----------
export function ravana(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-520,1.15,t,'255,120,60');
 for(let i=0;i<9;i++){const a=(i-4)*.34,hx=Math.sin(a)*330,hy=-800-Math.cos(a)*70+Math.abs(i-4)*26;
  D(hx,hy,58,'#8A4A3A',6);D(hx-18,hy-8,7,'#FFD43B');D(hx+20,hy-8,7,'#FFD43B');
  P([[hx-34,hy-52],[hx+34,hy-52],[hx,hy-118]],'#F2B01E',5);L(hx-20,hy+30,hx+20,hy+30,7,INK);}
 fig({skin:'#7A3A2E',skinL:'#A85A44',cloth:'#4A145E',cloth2:'#F2B01E',moustache:1,armL:-1.15,armR:1.15,t,big:1.25});
 K2.armour(0,-560,1.15);K2.talwar?.(330,-420,1);});}
export function kumbhakarna(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(520);
 CV([[-470,-60],[-380,-330],[120,-420],[430,-300],[480,-60],[300,-16],[-260,-14]],'#8A5A44',8); // giant belly body lying
 D(430,-330,150,'#A87050',8);CV([[330,-430],[520,-500],[590,-360],[470,-300]],'#1E1208',6);
 L(386,-348,452,-340,13,INK);E(500,-268,58,34,'#5E1A1A',0,6); // snoring mouth
 for(let i=0;i<3;i++){const u=((t*.25+i/3)%1);ctx.save();ctx.globalAlpha=1-u;ctx.font='900 90px Inter';ctx.fillStyle='#FFE9BE';ctx.fillText('Z',560+u*130,-470-u*220);ctx.restore();}
 P([[-420,-70],[260,-70],[220,-170],[-360,-170]],'#6B3A14',6);
 for(let i=0;i<8;i++)D(-330+i*92,-112,17,'#F2B01E',4);});}
export function rakshasa(x,y,s=1,t=0,style=0){at(x,y,s,1,()=>{const skins=['#5E7A3A','#7A3A5E','#3A5E7A','#8A3A2E'];
 fig({skin:skins[style%4],skinL:skins[(style+1)%4],cloth:'#2E1A3A',cloth2:'#B51E2E',crown:style%2,armL:-1.3,armR:1.3,t,big:1.15});
 horns(style%2?'#3A2410':'#E8DCC0',1+style*.12);fangs();
 for(const d of[-1,1])for(let i=0;i<3;i++)P([[d*330,-470+i*8],[d*392,-438+i*14],[d*322,-420+i*8]],'#FFF8E8',4); // claws
 if(style%2)K2.gada(360,-520,.9,.5);});}
export function rahu(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-700,1,t,'150,90,255');
 fig({skin:'#2E2A4A',skinL:'#4A4470',cloth:'#160B2E',cloth2:'#8A6AE8',armL:-1.4,armR:1.4,t});horns('#8A6AE8',.8);fangs();
 D(0,-1060,120,'#0B0B1E',6);D(-40,-1084,16,'#FFE9BE',0,.8);});} // eclipse disc
export function ketu(x,y,s=1,t=0){at(x,y,s,1,()=>{fig({skin:'#6E4A2E',skinL:'#96703E',cloth:'#3A2A12',cloth2:'#F2B01E',armL:-.9,armR:1.5,t});
 CV([[0,-430],[190,-120],[120,190],[0,330],[-120,190],[-190,-120]],'#7A5A34',7); // serpent tail lower
 for(let i=0;i<6;i++)L(-120+i*8,-260+i*78,120-i*8,-260+i*78,7,'#F2B01E');horns('#E8DCC0',.7);fangs();});}
// ---------- GODDESSES / FEMALE ----------
export function maaKali(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-540,1.2,t,'255,70,60');
 fig({skin:'#141428',skinL:'#26264A',cloth:'#8E1220',cloth2:'#F2B01E',female:1,crown:1,armL:-1.55,armR:1.55,t});
 // extra arms
 L(-84,-660,-330,-820,42,'#26264A');L(84,-660,330,-820,42,'#26264A');D(-346,-832,32,'#26264A',5);D(346,-832,32,'#26264A',5);
 K3.talwar(-380,-900,1.1);K2.trishul(380,-760,.85);
 for(let i=0;i<9;i++){const a=.3+i*(Math.PI-.6)/8,sx=Math.cos(a)*150,sy=-700+Math.sin(a)*190;
  D(sx,sy,27,'#F2E8D8',5);D(sx-9,sy-4,6,INK);D(sx+9,sy-4,6,INK);} // skull garland (tasteful)
 CV([[-16,-726],[22,-726],[14,-636],[-8,-636]],'#E83A4E',5); // tongue
 for(const d of[-1,1]){E(d*36,-806,23,13,'#FFF8E8',0,4);D(d*36,-806,8,'#E83A4E');}});}
export function lakshmiDetailed(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-540,1.15,t);
 fig({skin:'#C96F2E',skinL:'#F0B070',cloth:'#B51E2E',cloth2:'#F2B01E',female:1,armL:-1.15,armR:1.15,t});
 K2.lotus2(-300,-560,.8,t);K2.lotus2(300,-560,.8,t);
 for(let i=0;i<22;i++){const u=((rnd(i*3)+t*.22)%1);D(-260+rnd(i*5)*520,-760+u*700,15,'#FFD968',4,1-u*.4);}
 K2.flowerGarland(0,-700,1.15,t);});}
export function saraswati(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-540,1,t,'220,235,255');
 fig({skin:'#D89A62',skinL:'#F6C890',cloth:'#FFF6E8',cloth2:'#F2B01E',female:1,armL:-1.05,armR:.75,t});
 L(-300,-520,250,-300,26,'#8A5A28');E(-320,-540,86,104,'#C98A3A',.5,7);E(268,-286,58,72,'#C98A3A',.5,6);
 for(let i=0;i<4;i++)L(-290,-540+i*12,240,-312+i*12,4,'#FFE9BE'); // veena strings
 K2.lotus2(320,-620,.65,t);});}
export function durga(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-540,1.2,t,'255,170,70');
 fig({skin:'#C96F2E',skinL:'#F0A85E',cloth:'#C22E12',cloth2:'#F2B01E',female:1,armL:-1.5,armR:1.5,t});
 L(-84,-660,-320,-850,40,'#F0A85E');L(84,-660,320,-850,40,'#F0A85E');
 K2.trishul(370,-780,.9);K3.talwar(-370,-920,1.05);K2.chakra(0,-1120,.75,t);
 K2.lion2(0,60,.85,t);});}
export function parvati(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-540,1,t,'255,190,200');
 fig({skin:'#C97A4E',skinL:'#F2B98A',cloth:'#0E7C7B',cloth2:'#FF8FB2',female:1,armL:-.8,armR:.8,t});
 K2.lotus2(290,-540,.7,t);K2.flowerGarland(0,-700,1.05,t);});}
// ---------- DRESS / ORNAMENTS / HAIR ----------
export function sariStyles(x,y,s=1){at(x,y,s,1,()=>{['#B51E2E','#0E7C7B','#5E2A7A'].forEach((c,i)=>{ctx.save();ctx.translate((i-1)*330,0);
 CV([[-95,-430],[95,-430],[150,0],[-150,0]],c,7);P([[-150,0],[150,0],[138,-46],[-138,-46]],'#F2B01E',5);
 CV([[-92,-700],[92,-700],[76,-430],[-76,-430]],'#F0B070',7);P([[-92,-700],[92,-700],[86,-618],[-86,-618]],c,5);
 L(-84,-690,66,-452,13,'#F2B01E');D(0,-800,80,'#F0B070',7);K2.mukut(0,-876,.9);ctx.restore();});});}
export function dhotiStyles(x,y,s=1){at(x,y,s,1,()=>{['#FFE9BE','#FFF6E8','#F2B01E'].forEach((c,i)=>{ctx.save();ctx.translate((i-1)*320,0);
 CV([[-88,-440],[88,-440],[112,-60],[42,-44],[8,-250],[-30,-44],[-112,-60]],c,7);
 P([[-112,-60],[112,-60],[104,-104],[-104,-104]],['#B51E2E','#0E7C7B','#5E2A7A'][i],5);
 CV([[-92,-700],[92,-700],[76,-430],[-76,-430]],'#E59A4E',7);L(-78,-688,74,-448,14,'#FFE9BE');
 D(0,-800,80,'#E59A4E',7);K2.mukut(0,-876,.9);ctx.restore();});});}
export function goldJewellery(x,y,s=1,t=0){at(x,y,s,1,()=>{K2.mukut(0,-260,1.3);K2.necklaces(0,-40,1.5);
 K2.earring(-300,-160,1.4);K2.earring(300,-160,1.4);K2.armlet(-300,140,1.3,.4);K2.bangles(300,120,1.3,.3);
 K2.flowerGarland(0,60,1.25,t);for(let i=0;i<10;i++)K2.goldGlint(-360+rnd(i*3)*720,-320+rnd(i*5)*620,.55);});}
export function hairStyles(x,y,s=1){at(x,y,s,1,()=>{for(let i=0;i<4;i++){ctx.save();ctx.translate((i-1.5)*258,0);
 D(0,-160,105,'#F0B070',7);
 if(i==0){CV([[-105,-190],[-70,-300],[70,-300],[105,-190],[60,-250],[-60,-250]],'#1E1208',6);D(0,-318,44,'#1E1208',5);} // topknot
 if(i==1){CV([[-110,-180],[-90,-310],[90,-310],[110,-180],[80,60],[40,-120],[-50,-120],[-82,60]],'#1E1208',6);} // long hair
 if(i==2){CV([[-70,-96],[70,-96],[44,86],[0,126],[-46,86]],'#E8E0D0',6);CV([[-58,-112],[0,-94],[58,-112],[30,-82],[0,-90],[-30,-82]],'#E8E0D0',4);} // beard+moustache
 if(i==3){CV([[-62,-104],[0,-86],[62,-104],[34,-68],[0,-78],[-34,-68]],'#1E1208',5);
  for(let j=0;j<5;j++)L(-70+j*35,-262,-56+j*30,-190,10,'#1E1208');} // moustache+strands
 E(-36,-168,20,11,'#FFF8E8',0,4);E(38,-168,20,11,'#FFF8E8',0,4);D(-31,-168,6,INK);D(43,-168,6,INK);
 ctx.restore();}});}
// ---------- BABY GODS / EARTH ----------
export function babyKrishna(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(190);const bob=Math.abs(Math.sin(t*3))*16;ctx.translate(0,-bob);
 CV([[-92,-300],[92,-300],[120,-40],[-120,-40]],'#F2B01E',7);D(0,-420,105,'#3A6EA8',7);
 CV([[-105,-452],[-60,-545],[70,-545],[105,-452],[40,-505],[-50,-505]],'#141428',6);
 P([[20,-540],[86,-650],[112,-520]],'#0E7C7B',5);E(86,-612,30,44,'#1E9E8A',.5,5);D(86,-612,13,'#1E3A8A',3); // peacock feather
 E(-36,-428,22,13,'#FFF8E8',0,4);E(40,-428,22,13,'#FFF8E8',0,4);D(-31,-428,7,INK);D(45,-428,7,INK);
 CV([[-24,-372],[28,-372],[10,-350],[-10,-350]],'#E86A7A',4);E(-66,-392,24,15,'#FF9AB2',0,0,.8);E(70,-392,24,15,'#FF9AB2',0,0,.8);
 L(-84,-280,-210,-170,44,'#3A6EA8');L(84,-280,205,-380,44,'#3A6EA8');D(218,-396,42,'#FFF6E8',6); // butter ball
 K2.necklaces(0,-318,.8);});}
export function babyRam(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(190);
 CV([[-92,-300],[92,-300],[120,-40],[-120,-40]],'#FFE9BE',7);D(0,-420,105,'#7AB8D8',7);
 CV([[-105,-452],[-60,-545],[70,-545],[105,-452],[40,-505],[-50,-505]],'#141428',6);K2.mukut(0,-528,.85);
 E(-36,-428,22,13,'#FFF8E8',0,4);E(40,-428,22,13,'#FFF8E8',0,4);D(-31,-428,7,INK);D(45,-428,7,INK);
 CV([[-24,-372],[28,-372],[10,-350],[-10,-350]],'#E86A7A',4);
 K3.ramBow(230,-300,.62);L(-84,-280,-200,-180,44,'#7AB8D8');});}
export function earthGlobe(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,0,1.05,t,'120,220,255');
 D(0,0,330,'#1E6EA8',8);
 const land='#3E9E4E';CV([[-250,-160],[-90,-250],[30,-150],[-40,-20],[-190,30]],land,5);
 CV([[80,-220],[260,-150],[220,40],[90,90],[40,-90]],land,5);
 CV([[-120,90],[60,60],[130,210],[10,300],[-110,220]],'#C9A84E',5);
 for(let i=0;i<9;i++)E(-260+rnd(i*3)*520,-240+rnd(i*5)*480,86,28,'#FFFFFF',0,0,.75);
 ctx.save();ctx.beginPath();ctx.arc(0,0,330,0,TAU);ctx.clip();E(-120,-130,190,240,'rgba(255,255,255,.28)');ctx.restore();});}
// ---------- VISHNU AVATARS ----------
function avatarBase(skin,cloth){fig({skin,skinL:skin,cloth,cloth2:'#F2B01E',armL:-1,armR:1});}
export function avatarMatsya(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(300);
 CV([[-360,-190],[-140,-330],[220,-300],[390,-150],[220,-30],[-160,-40]],'#2FA8B8',8);
 P([[360,-170],[520,-300],[500,-60]],'#0E7C7B',7);E(-190,-205,42,26,'#FFF8E8',0,5);D(-178,-205,13,INK);
 for(let i=0;i<5;i++)L(-60+i*80,-300,-30+i*80,-70,7,'rgba(255,233,190,.7)');
 D(90,-420,92,'#3A6EA8',7);K2.mukut(90,-502,.95);CV([[20,-340],[170,-340],[205,-120],[-10,-120]],'#F2B01E',7);});}
export function avatarKurma(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(360);
 E(0,-150,390,190,'#3E7A2E',0,8);E(0,-175,320,145,'#6FA84E',0,6);
 for(let i=-2;i<=2;i++)for(let j=0;j<2;j++)P([[i*120-52,-270+j*105],[i*120+52,-270+j*105],[i*120,-180+j*105]],'#2E5A22',5);
 D(430,-170,72,'#6FA84E',7);D(452,-190,10,INK);
 D(-30,-520,88,'#3A6EA8',7);K2.mukut(-30,-600,.92);CV([[-105,-445],[55,-445],[85,-290],[-135,-290]],'#F2B01E',7);});}
export function avatarVaraha(x,y,s=1,t=0){at(x,y,s,1,()=>{avatarBase('#8A5A44','#B51E2E');
 D(0,-800,92,'#8A5A44',7);E(62,-756,58,44,'#C98A6A',0,6);D(46,-762,10,INK);D(80,-762,10,INK);
 P([[28,-716],[58,-716],[44,-640]],'#FFF8E8',5);E(-30,-826,20,12,'#FFF8E8',0,4);D(-24,-826,7,INK);
 earthGlobe(300,-560,.42,t);});}
export function avatarNarasimha(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-540,1.1,t,'255,150,60');
 avatarBase('#C97A2E','#B51E2E');
 for(let i=0;i<16;i++){const a=i/16*TAU;CV([[Math.cos(a)*92,-800+Math.sin(a)*92],[Math.cos(a+.2)*205,-800+Math.sin(a+.2)*205],[Math.cos(a+.4)*92,-800+Math.sin(a+.4)*92]],i%2?'#E86A16':'#F2A03A',5);}
 D(0,-800,94,'#F0B070',7);E(0,-748,52,36,'#FFE9BE',0,5);fangs();
 E(-36,-826,21,12,'#FFF8E8',0,4);E(38,-826,21,12,'#FFF8E8',0,4);D(-30,-826,7,'#B51E2E');D(44,-826,7,'#B51E2E');});}
export function avatarVamana(x,y,s=1,t=0){at(x,y,s*.72,1,()=>{fig({skin:'#C97A4E',skinL:'#F2B98A',cloth:'#FFE9BE',cloth2:'#F2B01E',crown:0,armL:-.7,armR:1.9,t});
 L(300,-980,300,-260,14,'#8A5A28');CV([[120,-980],[480,-980],[300,-1140]],'#F2B01E',7); // umbrella
 D(0,-872,40,'#1E1208',5);});}
export function avatarParashurama(x,y,s=1,t=0){at(x,y,s,1,()=>{fig({skin:'#C96F2E',skinL:'#E59A4E',cloth:'#FFE9BE',cloth2:'#B51E2E',crown:0,beard:1,armL:-.7,armR:1.6,t});
 L(320,-860,250,-360,22,'#8A5A28');CV([[320,-900],[500,-820],[470,-620],[330,-700]],'#C9D4DC',7);});} // axe
export function avatarRam(x,y,s=1,t=0){at(x,y,s,1,()=>{avatarBase('#5E9EC9','#F2B01E');K3.ramBow(320,-560,.95);K3.quiver(-250,-620,.9);});}
export function avatarKrishna(x,y,s=1,t=0){at(x,y,s,1,()=>{avatarBase('#2E5EA8','#F2B01E');
 P([[30,-930],[105,-1060],[130,-905]],'#0E7C7B',5);E(104,-1006,32,48,'#1E9E8A',.5,5);D(104,-1006,14,'#1E3A8A',3);
 L(-300,-430,270,-560,20,'#8A5A28');for(let i=0;i<5;i++)D(-210+i*105,-452-i*22,11,'#3A2410');});} // flute
export function avatarBuddha(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(320);K3.auraLight(0,-520,.95,t,'255,230,170');
 CV([[-300,-60],[-180,-300],[180,-300],[300,-60],[160,-16],[-160,-16]],'#E8873A',8); // crossed legs robe
 CV([[-120,-620],[120,-620],[170,-290],[-170,-290]],'#F09A4A',7);L(-110,-600,150,-330,20,'#C96A1E');
 D(0,-730,96,'#F2B98A',7);CV([[-96,-762],[-60,-850],[70,-850],[96,-762],[40,-812],[-50,-812]],'#2E2A3A',6);
 D(0,-866,34,'#2E2A3A',5);L(-58,-742,-14,-738,9,INK);L(18,-742,62,-738,9,INK); // closed eyes
 CV([[-22,-682],[26,-682],[8,-664],[-8,-664]],'#C96A5E',4);
 E(-90,-360,58,30,'#F2B98A',.4,5);E(90,-360,58,30,'#F2B98A',-.4,5);K2.lotus2(0,-120,.8,t);});}
export function avatarKalki(x,y,s=1,t=0){at(x,y,s,1,()=>{K2.horse2(0,40,1.05,t);
 ctx.save();ctx.translate(-30,-330);fig({skin:'#E8E8F2',skinL:'#FFFFFF',cloth:'#FFF6E8',cloth2:'#F2B01E',armL:-.8,armR:1.9,t});ctx.restore();
 K3.talwar(360,-1120,1.15);K3.auraLight(0,-760,1,t);});}
export function dashavatara(x,y,s=1,t=0){const fns=[avatarMatsya,avatarKurma,avatarVaraha,avatarNarasimha,avatarVamana,avatarParashurama,avatarRam,avatarKrishna,avatarBuddha,avatarKalki];
 fns.forEach((f,i)=>f(x+(i%5-2)*430*s,y+Math.floor(i/5)*980*s,.42*s,t+i));}
// ---------- SHANI / VAYU ----------
export function shaniDev(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-540,1,t,'120,110,200');
 fig({skin:'#23233A',skinL:'#3A3A5E',cloth:'#141428',cloth2:'#8A6AE8',beard:1,armL:-.8,armR:1.2,t});
 K2.crow?.(320,-760,.8,t);D(-320,-980,86,'#3A3A5E',6);ctx.save();ctx.strokeStyle='#C9B8FF';ctx.lineWidth=16;
 ctx.beginPath();ctx.ellipse(-320,-980,150,42,-.35,0,TAU);ctx.stroke();ctx.restore();});} // Saturn ring
export function vayuDev(x,y,s=1,t=0){at(x,y,s,1,()=>{fig({skin:'#7AB8C9',skinL:'#B8E3EE',cloth:'#E8F6FA',cloth2:'#2FA8B8',armL:-1.5,armR:1.5,t});
 for(let i=0;i<7;i++){ctx.save();ctx.strokeStyle='rgba(220,245,255,.85)';ctx.lineWidth=13-i;
  ctx.beginPath();ctx.arc(-40,-520,190+i*58,Math.PI*.75+t*.5,Math.PI*1.55+t*.5);ctx.stroke();ctx.restore();}
 for(let i=0;i<16;i++)E(-420+rnd(i*3)*840,-900+rnd(i*5)*760,52,20,'#FFFFFF',.4,0,.65);});}
// ---------- NATURE / SCENES ----------
export function starsMist(t=0){K3.skyShades('night',t);
 for(let i=0;i<180;i++)D(rnd(i*3)*W,rnd(i*5)*1300,1.5+rnd(i)*3.4,'#FFF8E1',0,.4+.6*Math.abs(Math.sin(t*1.8+i)));
 K2.mist(t,1250);K2.mist(t+9,1520);}
export function fallingLeaves(t=0,n=40){for(let i=0;i<n;i++){const x=(rnd(i*3)*W+Math.sin(t*1.6+i)*90+t*30)%(W+140)-70,
 y=(rnd(i*5)*1900+t*(55+rnd(i)*60))%2050-70;E(x,y,30,15,['#3E9E4E','#7AB84E','#E8A83A','#C96A1E'][i%4],t*1.4+i,3,.95);
 L(x-24*Math.cos(t+i),y-12*Math.sin(t+i),x+24*Math.cos(t+i),y+12*Math.sin(t+i),4,'#2E5A22',.8);}}
export function crowBird(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{const flap=Math.sin(t*9)*.75;shadow(150);
 CV([[-170,-120],[60,-190],[230,-130],[120,-40],[-90,-30]],'#2E2E4A',7);
 CV([[-40,-150],[-230,-300-flap*130],[-60,-310-flap*90],[70,-190]],'#23233A',6); // wing
 D(238,-150,58,'#141428',6);P([[288,-162],[390,-132],[286,-112]],'#3A3A4A',5);
 D(252,-166,11,'#FFF8E8');D(256,-166,5,INK);P([[-170,-120],[-330,-190],[-300,-60],[-160,-52]],'#23233A',6);
 L(30,-34,20,42,11,'#3A3A4A');L(90,-38,96,42,11,'#3A3A4A');});}
export function birdsVariants(x,y,s=1,t=0){crowBird(x-420*s,y,.72*s,t);K2.peacock2(x,y,.8*s,t);
 at(x+430*s,y,.75*s,1,()=>{CV([[-180,-90],[40,-170],[220,-100],[90,-20],[-110,-16]],'#FFF6E8',7); // swan
  CV([[180,-110],[300,-300],[360,-320],[300,-90],[230,-40]],'#FFF6E8',7);D(352,-326,46,'#FFF6E8',6);
  P([[392,-336],[470,-306],[390,-292]],'#F28C13',5);D(362,-338,8,INK);});}
export function foregroundGrass(t=0){for(let layer=0;layer<3;layer++){const base=H+30-layer*66;
  for(let i=0;i<130;i++){const x=rnd(i*3+layer*97)*(W+120)-60,h=150+rnd(i*5+layer)*260+layer*70,
   sway=Math.sin(t*1.9+i*.7+layer)*26;
   CV([[x-13,base],[x+sway,base-h],[x+13,base]],['#142E12','#1E4A1A','#2E6B26'][layer],0,.96);}
  for(let i=0;i<16;i++)D(rnd(i*7+layer)*(W),base-90-rnd(i*3)*170,11,['#FFD43B','#FF8FB2','#FFF6E8'][i%3],3,.95);}}
export function mistForest(t=0){K3.skyShades('night',t);
 for(let layer=0;layer<3;layer++){const c=['#2E4A3A','#1E3828','#0E2418'][layer],base=1450+layer*170;
  for(let i=0;i<9;i++){const x=i*140-40+layer*46,h=760-layer*90+rnd(i*3+layer)*260;
   P([[x-26,base],[x+26,base],[x+13,base-h],[x-13,base-h]],c,0);
   for(let j=0;j<4;j++)E(x,base-h+j*130,150-j*18,86,c,0,0,.96);}}
 K2.mist(t,1180);K2.mist(t+7,1480);K2.fireflies2(t,34);foregroundGrass(t);}
export function crocodile(x,y,s=1,t=0,flip=1){at(x,y,s,flip,()=>{shadow(430);
 CV([[-430,-90],[-180,-190],[260,-180],[470,-90],[300,-18],[-260,-14]],'#3E6B2E',8);
 CV([[300,-170],[560,-120],[600,-62],[330,-40]],'#4E7F3A',7); // jaw head
 for(let i=0;i<9;i++)P([[330+i*30,-66],[348+i*30,-66],[339+i*30,-28]],'#FFF8E8',3);
 D(380,-176,24,'#FFE9BE',5);D(386,-178,10,INK);
 for(let i=0;i<11;i++)P([[-390+i*76,-168],[-352+i*76,-238],[-314+i*76,-168]],'#2E5222',5); // back ridges
 P([[-420,-100],[-640,-190],[-610,-30],[-420,-34]],'#3E6B2E',7);
 for(const lx of[-240,190]){L(lx,-40,lx-40,44,42,'#3E6B2E');for(let i=0;i<3;i++)L(lx-40,44,lx-86+i*38,76,13,'#2E5222');}
 K2.waterFoam(0,66,1.15,t);});}
export function mountainsScene(t=0){K3.skyShades('dawn',t);K3.himalayaPeaks(1420,t);
 K2.mist(t,1240);foregroundGrass(t);}
export function cloudTreeWater(t=0){K3.skyShades('day',t);
 for(let i=0;i<6;i++){const cx=((rnd(i*7)*1400+t*20*(i%3+1))%1400)-160,cy=180+rnd(i*5)*380;
  E(cx,cy,170,58,'#FFFFFF',0,0,.92);E(cx-105,cy+24,110,42,'#FFFFFF',0,0,.92);E(cx+112,cy+20,120,46,'#FFFFFF',0,0,.92);}
 K2.banyan(190,1400,1.15,t);K2.palmTree(900,1420,1.1,t);
 K3.riverFlow(1620,t);K2.waterFoam(540,1660,1.2,t);foregroundGrass(t);}
export function elementsIcons(x,y,s=1,t=0){const kinds=['fire','water','earth','air','ether'];
 kinds.forEach((k,i)=>{const cx=x+(i-2)*208*s;at(cx,y,s,1,()=>{D(0,-170,150,'rgba(255,246,220,.92)',7);
  if(k==='fire')K3.realFire(0,-60,.62,t+i);
  if(k==='water'){CV([[-80,-90],[0,-300],[80,-90],[40,-40],[-40,-40]],'#2FA8B8',7);E(-26,-150,24,52,'#BFEFFF',.3,0,.8);}
  if(k==='earth'){P([[-105,-60],[0,-290],[105,-60]],'#6B8A3A',7);P([[-42,-198],[0,-290],[42,-198],[14,-176],[0,-196],[-16,-174]],'#FFF6E8',5);}
  if(k==='air'){for(let j=0;j<3;j++){ctx.save();ctx.strokeStyle='#7AB8C9';ctx.lineWidth=17;
    ctx.beginPath();ctx.arc(0,-180,52+j*42,Math.PI*.2+t,Math.PI*1.35+t);ctx.stroke();ctx.restore();}}
  if(k==='ether'){K3.auraLight(0,-180,.62,t,'190,160,255');D(0,-180,42,'#5E2A9E',6);
    for(let j=0;j<12;j++)D(Math.cos(j)*104,-180+Math.sin(j)*104,8,'#FFE9BE');}});});}
// ---------- KINGS / GODS / HANUMAN ----------
export function kingFigure(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.singhasan(0,20,1.05,t);
 ctx.save();ctx.translate(0,-330);fig({skin:'#C96F2E',skinL:'#F0A85E',cloth:'#5E2A7A',cloth2:'#F2B01E',moustache:1,armL:-.65,armR:1.25,t});ctx.restore();
 L(330,-1010,330,-560,16,'#F2B01E');D(330,-1052,42,'#FFD968',6);K2.goldGlint(330,-1052,.8);});} // sceptre
export function shivlinga(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(340);K3.auraLight(0,-360,.95,t,'255,220,160');
 E(0,-60,360,92,'#3A3A44',0,8);E(0,-96,300,70,'#55555F',0,6); // yoni base
 CV([[-118,-90],[-118,-430],[-60,-540],[60,-540],[118,-430],[118,-90]],'#1E1E28',8);
 E(-42,-400,34,120,'rgba(255,255,255,.30)');
 for(let i=0;i<3;i++)L(-72,-452+i*38,72,-452+i*38,13,'#FFF6E8');D(0,-414,13,'#B51E2E'); // tripundra
 K2.flowerGarland(0,-430,1.05,t);K3.diyaRow(-330,60,7,110,t);
 L(0,-620,0,-548,9,'#BFEFFF',.85);D(0,-540,13,'#BFEFFF',0,.9);});} // water drip
export function ganesha(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(330);K3.auraLight(0,-520,1,t);
 CV([[-250,-70],[-170,-430],[170,-430],[250,-70],[110,-24],[-110,-24]],'#F2B01E',8); // dhoti/belly base
 E(0,-430,215,205,'#F0A85E',0,8);E(0,-430,215,205,'rgba(0,0,0,0)',0,0,0);
 L(-150,-520,150,-350,18,'#FFF6E8'); // sacred thread
 L(-180,-560,-360,-400,58,'#F0A85E');L(180,-560,360,-400,58,'#F0A85E');
 D(-376,-392,44,'#F0A85E',6);D(376,-392,44,'#F0A85E',6);D(398,-452,40,'#FFF6E8',6); // modak
 D(0,-760,150,'#F2B98A',8);
 E(-168,-770,96,132,'#E89A62',.35,7);E(168,-770,96,132,'#E89A62',-.35,7); // ears
 CV([[-42,-760],[48,-760],[78,-560],[150,-470],[104,-414],[18,-520],[-16,-640]],'#F2B98A',7); // trunk curl
 E(-58,-800,24,14,'#FFF8E8',0,4);E(62,-800,24,14,'#FFF8E8',0,4);D(-52,-800,8,INK);D(68,-800,8,INK);
 P([[86,-700],[128,-700],[104,-606]],'#FFF8E8',5); // tusk
 K2.mukut(0,-892,1.12);K2.flowerGarland(0,-640,1.1,t);});}
export function kartikeya(x,y,s=1,t=0){at(x,y,s,1,()=>{K2.peacock2(210,30,1.05,t);
 fig({skin:'#C96F2E',skinL:'#F0A85E',cloth:'#B51E2E',cloth2:'#F2B01E',armL:-.8,armR:1.55,t});
 L(330,-1080,330,-180,17,'#8A5A28');P([[330,-1220],[386,-1040],[330,-980],[274,-1040]],'#FFD968',7); // vel spear
 K3.auraLight(0,-820,.85,t);});}
export function jagannath(x,y,s=1,t=0){at(x,y,s,1,()=>{shadow(360);K3.auraLight(0,-520,1.1,t);
 P([[-300,0],[300,0],[250,-620],[-250,-620]],'#8E1220',8);
 for(let i=0;i<6;i++)L(-250+i*100,-600,-270+i*108,-30,9,'#F2B01E');
 D(0,-760,235,'#1E1E28',9);
 D(-92,-790,74,'#FFF6E8',8);D(92,-790,74,'#FFF6E8',8);D(-92,-790,30,INK);D(92,-790,30,INK);
 CV([[-110,-640],[110,-640],[60,-566],[-60,-566]],'#E83A4E',6);
 P([[-235,-900],[235,-900],[150,-1040],[-150,-1040]],'#F2B01E',7);D(0,-1076,36,'#FFD968',6);
 L(-300,-520,-470,-360,54,'#1E1E28');L(300,-520,470,-360,54,'#1E1E28');
 K2.flowerGarland(0,-620,1.35,t);});}
export function hanumanDetailed(x,y,s=1,t=0){at(x,y,s,1,()=>{K3.auraLight(0,-540,1.1,t,'255,180,80');
 // tail curve behind
 ctx.save();ctx.strokeStyle='#8A5A44';ctx.lineWidth=40;ctx.lineCap='round';ctx.beginPath();
 ctx.moveTo(-70,-360);ctx.bezierCurveTo(-430,-300,-470,-760,-250,-980+Math.sin(t*2.4)*36);ctx.stroke();ctx.restore();
 D(-250,-990+Math.sin(t*2.4)*36,44,'#5E3A22',6);
 fig({skin:'#A85A44',skinL:'#D88A62',cloth:'#F28C13',cloth2:'#B51E2E',armL:-.75,armR:1.65,t,big:1.1});
 // monkey face muzzle + ears
 E(0,-756,58,44,'#F2C49A',0,6);D(-18,-766,9,INK);D(20,-766,9,INK);
 CV([[-30,-724],[34,-724],[12,-702],[-12,-702]],'#8E3A3A',4);
 D(-96,-806,38,'#D88A62',6);D(96,-806,38,'#D88A62',6);
 K2.gada(390,-760,1.05,.35);K2.flowerGarland(0,-700,1.15,t);});}
```

---

## Reference composition notes (Alfaaz's screenshots, 2026-12-17)

Composition/lighting lessons only — draw every frame originally; never upload
or copy another creator's reference frames, artwork, or shots.

- **Hero close-up (Krishna/Sudarshana type beat):** front-facing hero filling
  ~70% of frame height, tall conical gold mukut with gem band, large peacock
  feather, chakra with sun-flame glow behind/above, layered pearl + flower
  garlands, sacred thread on the diagonal, bold captions clear of the face.
- **River prayer at dusk:** purple-to-peach gradient sky, figure reflected in
  still water, reeds framing the foreground, folded-hands silhouette readable
  at thumbnail size, warm lamp/diya glow as the single bright accent.
- **Battlefield soldiers:** layered flags/banners for depth, a foreground
  chariot wheel with stuck arrows as cinematic framing, dust bokeh in the
  air, soldiers in detailed outfits (armour, helmet plumes, shields) in
  formation rows, never a flat empty background.
- General: cinematic glow/bloom on divine light sources, vignette, foreground
  framing elements (grass, reeds, wheel, branches) in every wide shot, and a
  new modelled background roughly every 1.5–2.5 seconds.

## Public Drive Assets

Follow this public Drive assets link for SFX, music, and transitions: https://drive.google.com/drive/folders/17k2G2CuApBkVSMKY0UUhKeVnrvhgLtgj

