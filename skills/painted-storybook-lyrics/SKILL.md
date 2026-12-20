---
name: painted-storybook-lyrics
description: 'Make a lyric video in the "painted storybook" look (digital-painting illustrations cut into layers, a leaf that travels through scenes, zooms through an eye into the next scene, hands that bring in a rose, letter or photo, people who age, faces left blank, small white lyrics at the bottom). Use when the user runs /painted-storybook-lyrics or asks for illustrated 2.5D, After Effects style, romantic painted lyric video.'
---

# Painted storybook lyrics

Reference: 35 s, 9:16. It is a split-screen recording: an After Effects workspace above and below, the finished 16:9 video in the middle. The style is the middle video. Offer the split-screen "how I made it" version only if the user has a real recording.

## Look

- Semi-realistic digital painting, soft brushwork, blurred backgrounds, floating dust.
- Warm skin and wood #A97C62 / #60321D, saffron sari, sky #B4D5E2, field green #627E51, deep blue shirt. Each scene has its own light: noon field, lamp-lit room, blue forest, moonlit lake town.
- The man's face is often left blank, so the viewer can be him.

## Scenes seen

Waist and bangles with a falling leaf; a green eye; a woman in a field with a sunflower; a hand with a rose; a letter and a globe; a man on a sofa facing her portrait, who turns old; an old town; a photo held up while places rush past; a forest with lightning; a sunflower field; a moonlit lake with a maple leaf.

## Motion

- Each picture is cut into 5-10 layers with depth; the camera moves slowly, near layers faster and more blurred.
- Match moves join scenes: the first scene shrinks into an eye (5.5-6.5 s), the eye blinks and opens on the next one, a leaf or hand crosses the cut.
- One picture per sung idea. A single held object can stay still while 8 or more backgrounds whip past behind it (20-26 s).
- A colour burst (orange-red grade, glowing tears) on one strong line.
- Small actions: blink, hair sway, petals, hands rising, clock or age change.

## Lyrics

Small white rounded sans (try Quicksand), bottom centre, one short phrase at a time, soft fade in and out, slight shadow. Never over a face.

## Inputs

Song, lyrics, language of the on-screen text, 8-15 painted pictures (the user's, or generated after approval) with figures and backgrounds that can be separated. For separate layers use cut-outs with a repaired background, or ask the generator for the background alone.

## Build

1. Ask only for what **Inputs** needs and is missing. Answer in Hinglish if the user writes Hinglish.
2. Output in `E:\Claude data\painted-storybook-lyrics\<project>\`, scratch in its `work\`. Never on C:, never over an existing folder without asking.
3. Look at the reference first: `E:\Claude data\want_to_make_analysis\v2_s*.jpg` (2 frames per second, time on each frame); the video is `v2.mp4` beside them. If they are gone, work from this file.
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
