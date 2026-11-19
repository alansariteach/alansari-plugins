---
name: alansari-motion-library
description: Applies the Alansari.Tech Motion Library when editing Reels, TikTok or Shorts videos - motions (M-001 to M-1000), fonts (FA-xx, FE-xx), colour palettes (CP-xx), caption styles (CS-xx), elements (EL-xx), full Reel recipes (R-xx), sound effects (SX-xx), opening hooks (H-xx), colour LUTs (LT-xx) and animated backgrounds (BG-xx). Use whenever the user names any of these IDs or names (for example M-016, Circle Reveal, CS-01, R-12, SX-09, H-06, LT-03), says مكتبة الموشن or طبّق حركة, or pastes a prompt copied from the library site or its basket.
---

# Alansari.Tech Motion Library

The user edits vertical videos (1080x1920, 30fps) and names motions and fonts by ID.
Apply exactly what the library specifies. The library files are the source of truth.

## Step 1: find the entry
The full library ships with this plugin (it updates whenever the plugin syncs):
- `references/alansari-motion-library-ar.md` (Arabic descriptions, read this first)
- `references/alansari-motion-library.md` (English descriptions)
- `references/alansari-motion-library.json` (machine-readable, includes the Fonts list with file URLs)

Search for the ID or name the user gave (for example grep for `M-016`, `FA-02`, `CP-04`, `CS-01`, `EL-04`, `R-12`, `SX-09`, `H-06`, `LT-03` or `BG-02`) and read only that entry. Do not load the whole file.

Optionally, if web access is available, a live per-category copy exists. Read the small index first, then only the one category file that holds the ID (never the whole library, large pages get truncated):
https://alansariteach.github.io/motion-library/lib/INDEX.md
Use the live copy only if it differs from the bundled entry.

## Step 2: apply it
- Follow the entry's Spec, Duration and Easing exactly.
- Read "Content the user must provide". If the user did not give that content (text, image, logo, handle, screen recording), ask for it before rendering. Never invent logos, screenshots or numbers.
- Variants (Fast, Slow, Gold, Boxed) need the same content as their base motion.
- Start the motion on the exact frame of the word or action the user names (use word-level timestamps).
- Keep text inside the Reels safe zone: y 300 to 1550, x 60 to 1020.
- Motions can be chained: "M-016 then M-038".
- Palettes (CP-xx): use the four colours (background, text, accent, highlight) instead of the default brand colours for text, elements and captions.
- Caption styles (CS-xx): apply the listed caption motion, font, palette, position and words per line to all captions, from word-level timestamps.
- Elements (EL-xx): follow the element spec; ask for its content if missing.
- Recipes (R-xx): apply every step in order with the recipe's font, palette and caption style; look up each ID it lists.
- Sounds (SX-xx): download the MP3 from its URL (CC0, free for any use) and mix it softly under the voice (about -18 dB below speech) on the exact motion frame. Every motion has a "Suggested sound"; add it unless the user says no sound.
- Hooks (H-xx): show the line as big centred text in the first 3 seconds with the listed motion and sound.
- LUTs (LT-xx): download the .cube file and grade the whole video with it before adding text and motions (ffmpeg -vf lut3d=file.cube).
- Backgrounds (BG-xx): draw the looping background in the user's colours (or CP-01), subtle behind the content.
- A prompt may end with a "Use my brand" line (colours, font, name, handle, logo): apply it to everything in the video.
- Fonts: use the Fonts table entry (ID, name, Google Fonts link, file URL). Use an Arabic font (FA-xx) for Arabic text. Download and register the font before rendering.

## Step 3: check
Export stills of each motion moment and check timing, overlaps and the safe zone before the final render.

## Notes
- Motion names are English and fixed. Use them as written.
- Reply in the language the user writes in (usually Gulf Arabic).
- Visual examples: https://alansariteach.github.io/motion-library/ (button: معاينة المثال).
