---
title: Workflow changelog
description: Dated record of workflow decisions and why they were made.
sidebar:
  order: 1
---

Newest first. Record **what changed and why**, not just what you did.

## 2026-12-08
- Added a **Quick review** section: a whole-concert MP3 with a track list, so the group can choose which songs to edit. It's a separate job from the main edit, on a different day and in its own Logic project (`_Review`), so it has its own section rather than being part of Editing. The main project is now named `_Main`, its setup page moved from Ingest to the start of Editing, and its markers come from the review's track list. Added a *Review copy* section to the concert log template. See [Quick review overview](/logic-choir-workflow/review/overview/).

## 2026-12-06
- Added a first ingest step: trim the start and end of the raw concert recording with **LosslessCut** before editing. It's a lossless copy (`ffmpeg -c copy` under the hood), so the 32-bit float audio is untouched, and it's quicker and safer than exporting from Logic. Added a `01_trimmed/` folder. See [Trim the start and end](/logic-choir-workflow/ingest/trim-start-and-end/).

## 2026-10-09
- Bought **LiquidSonics Seventh Heaven** (Bricasti M7 recreation) as the main reverb. Next: run the [evaluation protocol](/logic-choir-workflow/reverb/evaluation-protocol/) against ChromaVerb and Space Designer to pick a hall preset. See [Current choice](/logic-choir-workflow/reverb/third-party-options/#-current-choice).
- Levels and applause: our applause is always louder than the singing, so *Normalize Region Gain* was setting levels from claps. The new workflow:
  - **One hand-set gain for the whole concert**, based on the loudest singing.
  - **Split each song's applause into its own region and turn it down** with region gain (start at −10 dB), before any processing.
  - **Measure loudness on the song without the applause.**
  See [Applause and gaps](/logic-choir-workflow/editing/applause-and-gaps/).
- Mic technique: moving from **XY at about 90°**, which bunched the row into the centre, to **ORTF (17 cm, 110°)** on the planned boom. Its recording angle (about 95°) is a bit wider than the angle the row spans from the boom (about 68–78°), so the row fills most of the stereo width. NOS (30 cm, 90°) is the fallback. See [Mic placement](/logic-choir-workflow/recording/mic-placement/).
- All three iPhones shoot **4K at 30 fps**, as at past concerts. Switching to 25 fps (to avoid light flicker where mains power is 50 Hz) is noted as an option to discuss.
- Planned: a **K&M 21021** boom stand, with the centre iPhone on the upright and the sE8 pair on the boom, so the mics sit higher and closer while staying out of shot. See [Shared boom stand](/logic-choir-workflow/recording/mic-placement/#planned-shared-boom-stand-km-21021).
- Added [Camera placement](/logic-choir-workflow/recording/camera-placement/) for the centre iPhone: distance, height and settings to fit the row of 8 singers on the 1x lens, plus the two side iPhones used for extra angles. Cameras now go in place before the mics. At the last concert the mics shared the camera stand to keep them out of the shot, which put them too low.

## 2026-10-03
- Switched from volume automation to **dynamic EQ (TDR Nova)** for taming loud high-voice peaks. It turns down only the offending frequencies when they get loud, rather than the whole track. See [Taming loud high notes](/logic-choir-workflow/tone/dynamic-eq/).

## 2026-10-02
- Three piano-accompanied songs were sung from beside the piano (far right) without moving the mics. Added [Off-centre performers](/logic-choir-workflow/tone/off-centre-performers/) with a fix plan, and a checklist item to re-aim the mics when the group moves.

## 2026-10-01
- Started this site (Astro + Starlight, GitHub Pages).
- Two concerts recorded (H5essential, 32-bit float, sE8 pair at about 90°). Editing 3–5 songs from each.
- Reverb: evaluating third-party options. See the [shortlist](/logic-choir-workflow/reverb/third-party-options/).
