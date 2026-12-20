---
name: dadi-science-story
description: 'Make a 9:16 explainer short in the "dadi story" look (textured flat-cartoon grandmother and child on a rooftop, a child''s question, then a zoom into space or inside the thing and a simple labelled-by-drawing diagram, optional talking-head ending). Use when the user runs /dadi-science-story or asks for a cute flat animated science, why-does-this-happen, kids or family explainer reel.'
---

# Dadi science story

Reference: 43.8 s, 9:16, 24 fps. The first 23 s is the animation (why stars twinkle); the rest is the creator selling a course. This skill covers the animation. Add a presenter ending only with the user's own footage.

## Look

- Flat shapes with fine brushed lines inside, soft light edge, rounded forms, big eyes with star reflections.
- Night blue #223468 / #13183C, terracotta wall #8D4E39, moon cream #EFDFC0, mustard kurta #DFAB4F, red sari edge, star gold.
- Stable set: wall with diamond holes, potted plant, big moon behind dadi, small city skyline. The star sits top right in every scene and is the anchor.
- Space: near-black to violet #171133; Earth blue #5580B1 with a glow.

## Structure seen

1. 0-1.5 s: extreme close-up of the child's eyes with the star in them.
2. 1.5-5 s: pull back; dadi points at the star.
3. 5-8.5 s: the emotional belief: sparkles form grandfather's face in the sky, the child waves, it dissolves.
4. 8.5-12.5 s: fly up through clouds and the edge of the Earth to the star, a steady sun; then back down.
5. 13-14.5 s: wavy air layers pass over the star; the rooftop shrinks.
6. 15-18.5 s: star and Earth, a dotted path, then a light beam that bends at the atmosphere.
7. 19-22.5 s: cold and warm air bands (snowflake and heat marks); the beam breaks at each edge and reaches the child's eye.

Feeling first, then the true reason, without mocking the belief.

## Motion

- Mostly one continuous camera: zooms through eyes, clouds and atmosphere instead of cuts. Clouds close in, then the Earth's curve rises; stars streak while moving fast.
- Characters: blink, head tilt, arm raise, wave, small mouth shapes.
- Diagrams build in order: dotted path, beam, joints as small circles, then a faint straight line for comparison.
- No on-screen text; icons do the work. Add captions if the user wants them.

## Inputs

One question, the correct answer in 3-4 steps (check it with a reliable source), the family characters, narration in the user's language or a script. Everything can be drawn in code as vector rigs.

## Build

1. Ask only for what **Inputs** needs and is missing. Answer in Hinglish if the user writes Hinglish.
2. Output in `E:\Claude data\dadi-science-story\<project>\`, scratch in its `work\`. Never on C:, never over an existing folder without asking.
3. Look at the reference first: `E:\Claude data\want_to_make_analysis\v6_s*.jpg` (2 frames per second, time on each frame); the video is `v6.mp4` beside them. If they are gone, work from this file.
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
