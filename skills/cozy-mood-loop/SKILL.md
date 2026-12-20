---
name: cozy-mood-loop
description: 'Make an 8-15 second 9:16 cozy illustration loop (one storybook picture in a single colour family, a blink, a small breathing movement, hand-drawn hearts and zzz, and one mood word that fades in). Use when the user runs /cozy-mood-loop or asks for an aesthetic mood reel, cute girl in blanket, story or status loop.'
---

# Cozy mood loop

Reference: 8.1 s, 9:16, 24 fps, one shot, no cuts. A girl under a green blanket looks at her phone.

## Look

- One soft storybook illustration, brush texture, only part of the face visible.
- One colour family: olive #383D24 / #4E5034 / #6B6949. Accents: skin #E5BA95, dark hair #2A180C, a blue phone, dark red nails, striped pillow #AB9274.
- The top 40% is empty for text and doodles. The subject fills the middle; the blanket fills the bottom.

## Text and doodles

- Cream hand-drawn line doodles: heart, zzz, three small attention strokes.
- One mood word in a thin flowing italic, top centre; it fades in from 1.5 to 2.5 s and stays.
- Small signature at the bottom between two thin lines. Use the user's own name or none.

## Motion

- Very little: blinks at about 1.0, 3.5, 5.0 and 7.0 s, uneven on purpose. The heart tilts a few degrees; zzz and strokes wobble slightly.
- Add, if wanted: blanket breathing under 1%, phone glow on the face, steam or rain.
- Locked camera. For a clean loop, make every motion fit the length and start with the text already visible, or fade it out at the end.

## Inputs

Mood word, scene (reading, chai, rain, missing someone), colour family, signature, one illustration (the user's, or generated after approval). The blink needs a painted closed-eye version of the same picture; swap only the eye area. Music is the user's choice.

## Build

1. Ask only for what **Inputs** needs and is missing. Answer in Hinglish if the user writes Hinglish.
2. Output in `E:\Claude data\cozy-mood-loop\<project>\`, scratch in its `work\`. Never on C:, never over an existing folder without asking.
3. Look at the reference first: `E:\Claude data\want_to_make_analysis\v7_s*.jpg` (2 frames per second, time on each frame); the video is `v7.mp4` beside them. If they are gone, work from this file.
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
