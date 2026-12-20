---
name: topdown-paper-story
description: 'Make a 9:16 illustrated short seen entirely from straight above (hand-drawn paper textures, brick floors, tiny people from overhead, one red object, and a zoom through it into a navy line-drawing world with a beating heart). Use when the user runs /topdown-paper-story or asks for a top-view, bird''s-eye, poetic animated story or shayari video.'
---

# Top-down paper story

Reference: 30 s, 9:16, 24 fps. A funeral bier seen from above; the story goes into the heart and comes back.

## Look

- Every scene from directly overhead. Ink outlines, hatching, paper grain, flat soft shadows.
- World colours: brick #A25B3D / #814028, cloth #E7E1D9, sand #BB9865, stone #C6B9A1, wood #AE7F51.
- One accent carries the story: rose red #B5223A / #8E1628, on petals, rose, blood drop, the one person in a crowd.
- Inner world: navy #0D0D21 with thin pale lines #9C9DB9, a drawn anatomical heart, dotted circles, an ECG line.

## Structure seen

1. 0-6 s: four men in white carry the bier; petals move; closer.
2. 6-8 s: the rose opens and becomes a dark hole.
3. 8-9 s: the navy heart draws itself.
4. 9.5-15 s: thorny path with footprints; a hand gives a rose and a thorn draws blood; a red point appears in the heart.
5. 15-22 s: a market of grey people, one in red. Four become coloured, each with an object (kite, flower, laptop, drawing).
6. 22-26 s: four coloured lines light up in the heart, each with an icon.
7. 26-30 s: back out through the rose; the four bearers now wear those four colours.

The ending repeats the opening with one changed detail that explains everything. Keep that idea, with a new story.

## Motion

- Walk cycles from above: arms and feet swing, the floor scrolls, the camera drifts.
- Signature transition: petals rotate open from the centre, a navy circle grows to fill the frame in about 0.7 s. The return is the reverse: the circle shrinks into the rose, then a fast pull-back in about 1 s.
- Lines draw themselves in; the ECG runs the whole time; icons connect with thin leader lines.
- Other scenes change by hard cut. No on-screen words, only small numerals by the icons.

## Inputs

The story or poem in 5-8 lines, what the accent object is, 3-4 people or memories with a colour and an object each, narration or music. Draw everything in code. Treat death and grief gently: no gore.

## Build

1. Ask only for what **Inputs** needs and is missing. Answer in Hinglish if the user writes Hinglish.
2. Output in `E:\Claude data\topdown-paper-story\<project>\`, scratch in its `work\`. Never on C:, never over an existing folder without asking.
3. Look at the reference first: `E:\Claude data\want_to_make_analysis\v3_s*.jpg` (2 frames per second, time on each frame); the video is `v3.mp4` beside them. If they are gone, work from this file.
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
