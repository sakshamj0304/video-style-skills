# video-style-skills

Eight Claude Code skills, one per video style. Each one describes the look, colours, text, motion, scene order and what you need to supply.

| Skill | Style | Good for |
|---|---|---|
| [vintage-documentary-video](skills/vintage-documentary-video/SKILL.md) | Old paintings and photos, black vignette, gold-line captions | History, biography |
| [painted-storybook-lyrics](skills/painted-storybook-lyrics/SKILL.md) | Layered digital paintings, match-move transitions | Romantic lyric videos |
| [topdown-paper-story](skills/topdown-paper-story/SKILL.md) | Everything seen from above, one red object | Poems, emotional stories |
| [desi-miniature-story](skills/desi-miniature-story/SKILL.md) | Painted world and Indian folk-art world, mandala wipes | Music videos, love stories |
| [divine-guardian-short](skills/divine-guardian-short/SKILL.md) | Gold-lit deity against a shadow, anime look | Devotional shorts |
| [dadi-science-story](skills/dadi-science-story/SKILL.md) | Flat-cartoon grandmother and child | Science explainers |
| [cozy-mood-loop](skills/cozy-mood-loop/SKILL.md) | One illustration, tiny movements | Status and story loops |
| [pencil-bhakti-reel](skills/pencil-bhakti-reel/SKILL.md) | One coloured-pencil drawing, slow push-in | Devotional status |

## Good to know

- These are **written recipes, not templates or code**. No video has been built with them yet.
- They come from studying one reference video per style at 2 frames per second, in December 2026. Colours are measured from frames; how each video was made is inferred; the sound was not analysed.
- The reference videos belong to their creators and are not included. Copy the style, not the artwork.

## Install

Copy the folders you want from `skills/` to `~/.claude/skills/`, then run for example `/cozy-mood-loop` in Claude Code.

The skills were written for one Windows PC. On another machine:

- Change the `E:\Claude data\` folders. The reference frames they mention are not here; the skills work from their own text without them.
- They reuse scripts from a separate `spotify-particle-lyrics` skill, which is not in this repository. Without it, Claude has to write its own rendering and word-timing scripts.
