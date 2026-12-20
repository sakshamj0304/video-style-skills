---
name: vintage-documentary-video
description: 'Make a 16:9 history documentary video in the "vintage archive" look (old paintings, portraits and archive photos with a slow push-in, heavy black vignette, dust specks, a small gold-line caption that rises into place, and a big serif title card). Use when the user runs /vintage-documentary-video or asks for a Taj Mahal, Mughal, history, biography or "how it was built" documentary style video.'
---

# Vintage documentary

Reference: 30 s, 16:9, 30 fps, 8 shots of 2-5.5 s. Subject: how the Taj Mahal was built.

## Look

- One full-frame picture per shot: painting, ivory portrait, sepia photo, real footage, or a 3D-looking reconstruction.
- Heavy black vignette with soft rounded corners; the bottom third darkens to black just before the caption arrives.
- Aged colour: sage #91946F, saffron #BF8744, sepia #D3BEA2 / #AB9982, warm black #0D0C08. Light dust and scratches on some shots.

## Text

- Caption, bottom left, about 7% in from the edge: short gold line, then a small bold wide-spaced sans in capitals (name or year), then a cream high-contrast serif italic (what it is). Try Inter and Playfair Display Italic.
- Title card: large white high-contrast serif capitals on two lines, gold line, tiny spaced subtitle. Left side, beside the subject.
- A small boxed tag, top left, marks any picture that is not real (the reference says RECONSTRUCTION).

## Motion

- Hard cuts between shots. Slow push-in, 5-8% over a shot, or a slow drift.
- 0.3-0.5 s after the cut: the scrim darkens, the gold line shows, then each text line rises out of a hidden edge, about 0.2 s apart, ease-out. Text holds to the cut.
- Title: footage dims first, the letters rise from behind a line in about 0.4 s, and the title stays through the next cut. It fades just before the following shot.

## Structure

Person and year, second person, place today, reconstruction, title at the halfway point, old painting, the maker.

## Inputs

Topic and 6-10 facts with sources; pictures (public-domain paintings and photos, or the user's own); narration or a script; length. Check every date, name and credit before it goes on screen, and caption later portraits and reconstructions honestly.

## Build

1. Ask only for what **Inputs** needs and is missing. Answer in Hinglish if the user writes Hinglish.
2. Output in `E:\Claude data\vintage-documentary-video\<project>\`, scratch in its `work\`. Never on C:, never over an existing folder without asking.
3. Look at the reference first: `E:\Claude data\want_to_make_analysis\v1_s*.jpg` (2 frames per second, time on each frame); the video is `v1.mp4` beside them. If they are gone, work from this file.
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
