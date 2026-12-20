---
name: desi-miniature-story
description: 'Make an illustrated Indian story or music video that moves between a glowing painted "real" world and a folk-art miniature world inside an ornate border (cloth texture, thick black outlines, lotus, camel, elephant, puppets, mandala wipes, yellow Devanagari title). Use when the user runs /desi-miniature-story or asks for Rajasthani, miniature painting, Madhubani or kathputli style, "Naraz Lado" style video.'
---

# Desi miniature story

Reference: 1:57, about 4:3 (496x368), 30 fps. A man forgets a birthday, buys gifts in Rajasthan, and is forgiven.

## Two worlds

- **Real world:** smooth digital painting, thin dark outline, bloom and lens flares. Bus in wine #452831 and yellow light #FCF2AE; Hawa Mahal orange #CC663F; finale blue #4B608F with white clouds and pink #E47A7E.
- **Folk world:** flat figures in side view, thick black outline, woven-cloth texture on everything. Ochre ground #EDBE7D, maroon #4A0D07, rust #BA4921, dusty blue sky #7E8CAF, leaf green.
- The folk world always sits inside a fixed patterned floral border with a soft inner shadow. The border never moves; scenes change inside it.

## Text

- Title: huge yellow #F0C721 decorative Devanagari, two lines, first over the scene, then on a red #A60C14 card with camel, elephant and clouds. It returns in the finale with credits.
- Early lyrics: yellow display serif around the figure, mixed sizes, word by word; then a line above the palace, partly behind it.
- Chat bubbles float beside the man as the message arrives. After this the story runs without words.

## Motion

- Signature transition: a large object crosses the whole frame and the next scene is behind it. Seen: mandala (about 0.9 s, rolling right to left), lotus, leaf, wave, shoe, snack packet, petal.
- Blurred passers-by or seat backs cross close to the camera.
- He enters the folk world through a painting on a wall.
- Falling scene (44-58 s): he floats, objects rise past at different depths: bangles, puppet, camel, cart, shoe, elephant.
- Gift scene (74-87 s): he stays centred while the background hard-cuts every 1.5-2 s and the pile grows until it hides him.
- Finale: slow pan along a lotus pond with reflections, wind in hair and sari, petals.

## Structure

Problem (phone chat), title, city, painting comes alive, failed apology, search for gifts, pile, return, she smiles, embrace and title.

## Inputs

Song and lyrics, or a story; the couple's look; the place or folk tradition; title text; aspect (ask: 16:9, 9:16 or 4:3). Pictures: 8-12 real-world paintings plus folk figures and objects as separate cut-outs; borders, mandalas and cloth texture can be drawn in code.

## Build

1. Ask only for what **Inputs** needs and is missing. Answer in Hinglish if the user writes Hinglish.
2. Output in `E:\Claude data\desi-miniature-story\<project>\`, scratch in its `work\`. Never on C:, never over an existing folder without asking.
3. Look at the reference first: `E:\Claude data\want_to_make_analysis\v4_s*.jpg` (2 frames per second, time on each frame); the video is `v4.mp4` beside them. If they are gone, work from this file.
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
