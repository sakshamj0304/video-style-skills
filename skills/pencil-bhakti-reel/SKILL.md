---
name: pencil-bhakti-reel
description: 'Make a 10-20 second 9:16 devotional reel from one coloured-pencil drawing (pale paper, orange hair or cloth as the only strong colour, a very large devotee bowing to a small deity, wet-floor reflection, fade from black, slow push-in). Use when the user runs /pencil-bhakti-reel or asks for a Hanuman ji and Shri Ram, pencil sketch, bhakti status or charan sparsh reel.'
---

# Pencil bhakti reel

Reference: 15.1 s, 9:16, 30 fps, one picture, no cuts, no text. A huge Hanuman bows at the feet of a small Shri Ram.

## Look

- Coloured pencil on grainy paper, visible diagonal strokes, pale grey-cream ground #C4BDBA.
- Saffron and orange #C66C2C in the hair, cloth and dhoti; everything else quiet: skin #CDA27A, brown #785C49, dark #462D1F.
- The idea is scale: the strong one is enormous and bowed, the Lord small, calm and upright. The fingertips almost touch his feet.
- The top third is empty paper. The bottom quarter is a wet floor with stretched orange reflections and a few red petals.

## Motion

- 0-2 s: fade up from black, the left side lighting first.
- Then one slow, steady push-in to the end, about 15-20% in total, towards the hands and feet. At the end the small figure is close to the right edge: keep it fully inside the frame.
- Optional and subtle: hair ends drifting, reflection ripple, a petal, light dust. Faces stay still.

## Inputs

Deity and devotee, the gesture (bowing, offering, carrying), one picture (the user's, or generated after approval), bhajan or chant, optional single line of text for the empty top. Ask for the picture at 2160 px wide or more, so the push-in stays sharp. Show both figures respectfully with correct attributes; check hands, bow and quiver before rendering.

## Build

1. Ask only for what **Inputs** needs and is missing. Answer in Hinglish if the user writes Hinglish.
2. Output in `E:\Claude data\pencil-bhakti-reel\<project>\`, scratch in its `work\`. Never on C:, never over an existing folder without asking.
3. Look at the reference first: `E:\Claude data\want_to_make_analysis\v8_s*.jpg` (2 frames per second, time on each frame); the video is `v8.mp4` beside them. If they are gone, work from this file.
4. Draw on an HTML canvas with a deterministic `renderFrame(t)` (seeded noise only), capture frames in headless Chrome, encode with ffmpeg. Pattern: `../spotify-particle-lyrics/scripts/render.py`; its SKILL.md names the Python environment. Copy scripts into `work\`, do not edit that skill.
5. Word timings for lyrics or narration come from forced alignment (`../spotify-particle-lyrics/scripts/analyze_audio.py`), never guessed. Keep the user's words as given.
6. Show 4-6 stills and get an OK before the full render. Paid image, video or voice generation needs a yes first.
7. Check the result: full decode, audio in sync at start, middle and end, no text cut off, every scene present.

## Rules

- Copy the style, not the video: new characters, scenes and text; no creator's artwork, name, logo or watermark.
- Leave an image generator's visible watermark in place.
- Bundle fonts with an open licence. Hindi text needs a Devanagari font; check the matras.

## What is verified

Seen in the reference at 2 frames per second on 21 Dec 2026: looks, timings, cuts, text. Hex values are measured from its frames. How it was made is inferred. Nobody listened to the sound, so anything about audio here is a suggestion. No video has been built with this skill yet; after the first approved one, record its final settings here.
