---
name: clip-video
description: Turn a long video file (podcast, interview, webinar, stream recording) into ranked vertical short clips with captions using Yega Motion. Use when the user says "clip this video", gives a video file to clip, or asks for Shorts, TikToks or Reels from a long video.
---

# Clip a video with Yega Motion

Yega Motion does the video work on this computer (import, transcription, 9:16 reframing, captions, export). You, in
this Claude Code session, do the thinking: you pick the moments. Use the Yega Motion tools for every step.

## 1. Check the plan and the rights

- Call `account_status`. If `signed_up` is false, tell the user to open the Yega Motion app and create their account
  first. If `videos_left` is 0, say the Demo plan includes 3 videos a month and they can upgrade on the Yega Motion
  website. Never try to get around a plan limit.
- Ask for the video file's full path if they did not give one. Yega Motion clips files on this computer, not links.
- Ask how they have the rights to the video: their own (`own`), a creator's clipping program (`program`), or a license
  (`licensed`), and have them confirm it. Never answer this for them. If they have no rights, do not clip it.

## 2. Import and transcribe

1. `add_video(path, rights=..., confirm_rights=true, count=8, min_seconds=20, max_seconds=60, niche=...)`. Niches: `podcast` (default), `stream`,
   `gaming`, `sports`, `finance`, `education`, `general`. Reframe: `auto` (follows faces; picks the two-speaker split by
   itself), `split`, `center`, `blur` (screen recordings, gameplay). Caption style: `bold`, `karaoke`, `minimal`,
   `boxed`, `gaming`, `neon`.
2. `transcribe(project_id)`. This takes a few minutes for a long video; tell the user it is running.

## 3. Pick the moments

Follow the `pick-moments` skill: read every window with `get_transcript`, pick the best moments using the rubric from
window 0, then call `save_moments` once with all picks.

## 4. Render

Render the top clips (5 unless the user asked for another number) with `render_clip(clip_id)`, one at a time, best
first. Each one takes from a few seconds to a minute.

## 5. Report

For each rendered clip give: rank, score, length, title, hook, and the full paths of `clip.mp4` and `thumbnail.jpg`.
Then offer:
- a Monetization Check (the `monetization-check` skill),
- the pre-upload checklist (the `upload-checklist` skill),
- fine-tuning in the Yega Motion app: open it from its shortcut, find the project in the Library, and use Review to
  trim, fix caption words or change the framing.

## When something fails

- A plan message ("Create your account first", "includes 3 videos a month", "up to 45 minutes"): show it to the user
  as it is, with the upgrade hint. Do not retry.
- "Not a video file": ask for the right path; supported files are mp4, mov, mkv, webm, avi, m4v, flv and ts.
- The tools are missing: the plugin's "Yega Motion folder" setting must point at the installed app. The user can change
  it in the plugin's options (`/plugin`, then Yega Motion, then Configure).
