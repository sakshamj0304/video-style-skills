---
name: divine-guardian-short
description: 'Make a 16:9 wordless devotional anime short in the "divine guardian" look (dark blue bedroom, a shadow spirit, a deity who steps out of a framed picture glowing gold, protects a sleeping person, and returns before a golden morning with one clue left behind). Use when the user runs /divine-guardian-short or asks for a Hanuman ji protection, bhakti, deity versus shadow animated video.'
---

# Divine guardian short

Reference: 43.7 s, 16:9, 30 fps, about 34 hard cuts, so roughly 1.3 s a shot. No text at all.

## Look

- Detailed anime with clean dark outlines and painted backgrounds.
- Night: navy #162235 / #1E416B, window light #4F93C9. Evil is a flat black smoke shape with white eyes only.
- The guardian brings the only warm light: gold rim #D69E70 / #A1663F, red dhoti, gold crown and mace.
- Morning: the same room in amber #E9AA57 / #F8D591.

## Story beats seen

| Time | Beat |
|---|---|
| 0-2.5 | A black claw crawls up the bed to the sleeper's arm; a spark burns it |
| 2.5-5.5 | The picture's eyes move, the tilak glows, a hand comes out of the frame and takes the mace |
| 5.5-9 | He steps down; gold light fills the room |
| 9-15 | The shadow circles the ceiling and attacks; he catches it, and his tail pulls the blanket back up |
| 15-24.5 | Chase; a water glass falls in slow motion and his tail catches it; the mace sweeps the shadow into sparks |
| 25-32 | It rises again, larger; his eyes fill the frame; a raised palm makes a gold circle and it shatters |
| 32.5-37 | He kneels, blesses the sleeper and goes back into the picture |
| 37.5-43 | Night light turns to sunrise on the blanket; a glowing footprint on the floor; he folds his hands |

Why it works: danger in the first second, tenderness between the fights, and a clue that proves it was real.

## Motion

Limbs, smoke, tail and cloth move fully, so this needs AI video or frame animation. Camera: short pushes and whips. Impact frames with radiating strokes, gold particles, and one slow-motion object. Change night to day in one locked shot.

## Production

- The reference is probably AI image-to-video; not proven.
- Make fixed reference pictures first: guardian, sleeper, room from three angles, framed picture. Use them for every shot.
- Generate 2-4 s clips from approved first frames and cut to 0.8-2 s. Check hands, mace, tail, jewellery, and that the room layout stays the same.
- Sound suggestion: low drone, whooshes, mace hit, bell, silence before the palm, soft morning flute.
- In step 4 of Build, code does the light, particles, smoke and edit; the character shots come from the clips.

## Inputs

Which deity and tradition, who is protected, the threat (fear, bad dream, illness as a shadow), length, aspect, image and video tool with budget, music. Show the deity with respect and correct attributes; never a real community or person as the evil.

## Build

1. Ask only for what **Inputs** needs and is missing. Answer in Hinglish if the user writes Hinglish.
2. Output in `E:\Claude data\divine-guardian-short\<project>\`, scratch in its `work\`. Never on C:, never over an existing folder without asking.
3. Look at the reference first: `E:\Claude data\want_to_make_analysis\v5_s*.jpg` (2 frames per second, time on each frame); the video is `v5.mp4` beside them. If they are gone, work from this file.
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
