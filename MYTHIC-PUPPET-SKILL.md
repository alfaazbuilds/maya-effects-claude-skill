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
