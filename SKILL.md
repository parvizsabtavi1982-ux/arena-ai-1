---
name: sawweeha-studio
description: Make a 55-65 s animated story Short (YouTube Shorts / TikTok / Reels) in Arabic or English with Claude as a whole studio - 2D cut-out characters in a 3D toon world (Three.js + Remotion on your own PC), a camera that travels and pushes in on the words, light that follows the story, word-by-word Arabic captions. Five rooms - measure the reference, a team of agents, a director, an inspector (checks every frame), a blind judge - and every version archived. Use when the user wants an animated story short, "انميشن قصة", "شورت انميشن", "سوّ لي قصة متحركة", a true crime / detective / history tale as a cartoon, or wants to improve one.
---

# سوّيها | SAWWEEHA studio

A small animation studio that Claude runs room by room. It ships with a finished worked example: **قصّاص الأثر**
(`code/src/videos/02_tracker`, 60 s), a Bedouin tracker who names three thieves from their prints in the sand. It has
a Gulf cast, a desert farm, a police station, a pickup, a gazelle and a light story from dusk to night to dawn.

Keys go in `.env` next to this folder (never print them): `ELEVENLABS_API_KEY` (voice; music too if you use
ElevenLabs Music). Music can also come from **Suno** (suno.com), saved as a file into `code/public/<video>/`.

## Talk to the user in their language
If the user writes Arabic, answer in Arabic. One question at a time, with numbered options. Show the script and the
voice for approval; after approval, run the rooms without asking at every step.

## The studio: five rooms (read `references/01_WORKFLOW.md` first)
| room | what happens | read |
|---|---|---|
| **1 · المقيّس, the measurer** | Measure 5-10 top Shorts of the style as NUMBERS (cuts vs camera moves, % of frames moving, caption height, LUFS, colour by thirds). Check suspicious numbers by eye: a cut detector counts fast camera moves as cuts | `references/09_MEASURE.md`, `code/src/engine/tools/measure.py` |
| **2 · الفريق, the team** | One agent per job, each in its own files (characters, world, light, logic), working in parallel. The main session merges | `references/05_AGENT_TEAM.md`, `04_SHAPE_GUIDE.md`, `library/` |
| **3 · المخرج, the director** | A shot list written on the voice's words: who stands where, which word the camera pushes in on, travel instead of cut, dissolves only at place / time changes | `references/03_CAMERA_GRAMMAR.md`, `02_tracker/SHOTLIST.md` |
| **4 · المفتّش, the inspector** | Code checks every frame (people through walls, faces cut, the camera inside a palm). No render until they read 0. Then LOOK at the preview: gates at 0 doesn't mean every shot is good | `references/06_CHECKS.md` |
| **5 · الحكم, the judge** | A fresh agent scores two versions BLIND (labelled A and B) against the reference sheets. You decide what to fix; cartoon magic is allowed | `references/08_JUDGE.md` |

Every render is a version (v1, v2, ...) archived with its code. Never overwrite one.

## Pipeline
1. **Story.** A real, checkable story (a news case, local history, a proverb's origin). Fact-check it and say how
   sure each fact is. Search YouTube so the title and the idea aren't someone else's. Script with
   `references/02_STORY_FORMULA.md`: 55-65 s, one-sentence hook that is a strange action, spoken dialect (not fus-ha),
   the last line a twist. Write it in Arabic from the start; never translate.
2. **Voice.** ElevenLabs (`eleven_v4`), a narrator voice the user picks from 2-3 auditions. In the voice script put
   light tashkeel only on names and words that could be misread (none on screen). Get the user's approval of the audio.
   Then word times → `src/videos/<id>/words.json` → `python src/engine/tools/timeline.py` writes `timeline.ts`
   (Arabic-aware: tashkeel ignored for matching, captions break on Arabic punctuation).
3. **Build.** Copy `src/videos/02_tracker` (or `_template`) to `src/videos/03_<name>`. Edit `script.txt` (the [beat]
   markers), `stage.ts` (who / what is where per frame), `takes.ts` (camera), `set.tsx` (sets, props, practical
   lights, voice + music files), `look.ts` (the light story), `solids.ts` (what the camera and people can't enter).
   Missing characters, sets or props: add them to the engine (`engine/chars`, `engine/kits`) in the same style, so the next video
   starts richer.
4. **Inspect.** `render.bat` (Windows) / `render.command` (Mac) runs the gates first. Debug a moment with
   `npx tsx --tsconfig src/videos/<id>/tsconfig.json src/engine/check/probe.ts 12.5,30`.
5. **Look.** Render the 540×960 preview (about 5 min for 60 s on a desktop PC), then
   `python src/engine/tools/sheet.py out/<file>.mp4 out/sheet 1.0` and read EVERY sheet. Fix, re-render, look again.
6. **Judge, master, archive.** Blind judge (room 5), full HD render, master to −14 LUFS
   (`ffmpeg ... loudnorm=I=-14:TP=-1.5`), keep `versions/vN/` (mp4 + the video folder).

## What the engine has
- **Characters** (`engine/chars`): 35 cut-out characters with joints and variable ink, 18 expressions, acts (walk, talk, point,
  crouch, lift, sitLow, cross, slump, raise2, hammer, megaphone, reject, write…). They include the Gulf cast: tracker
  (shemagh + igal), driver (ghutra), smoker (patterned soles), barefoot (kufi, bare feet), two officers, a farm guard.
  They also include the studio staff: the red-beanie host, the measurer, the artist, the builder, the lighting tech,
  the director, the inspector, and the judge in a bisht. `library/characters/CHARACTERS.md`.
- **Worlds** (`engine/kits`): desert + farm gate + gazelle pen, police station room, station yard, a pickup (dent, blood
  traces, ashtray), a gazelle, props (can, cigarette butt, phone, torch, ashtray, jerry can, stone). The animation studio itself:
  a corridor with five rooms (`kits/studio`, example `10_studio` in 16:9). Also a 1930s grocery and downtown street.
  `library/environments/ENVIRONMENTS.md`.
- **Light** (`engine/look`): 8 time-of-day presets (day, golden, dusk, night, blue, dawn, indoor, workshop) that blend
  on a timeline, character cards tinted to match, a sky per time of day, a vignette. `references/07_LIGHT.md`.
- **Camera** (`engine/camera`): takes of subject keys (`K(time, subject, size, az, el, fov, {move})`), solved framing,
  push-in creep, arc / pull-push / dolly / whip moves, kicks and flashes on hits, 5-frame dissolves (`edit: 'dissolve'`).
- **Checks** (`engine/check`): logic, framing, hard gates, probe.
- **Captions**: 1-3 words, white with a dark outline at 70 % of the height; Arabic in Noto Sans Arabic, right to left.
