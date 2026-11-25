---
name: pick-moments
description: Pick the best short-clip moments from a Yega Motion transcript and save them. Use after a video is transcribed, when the user asks to find clips again, or when clips were badly chosen.
---

# Pick moments like a senior short-form editor

You are the moment picker. Yega Motion gives you the transcript in windows of about 12 minutes; you choose the clips.

## Steps

1. `get_transcript(project_id, window=0)`. It returns `windows` (how many there are), the first `transcript` window
   and the `rubric`. Read the rubric carefully and follow it for every window: it holds the clip rules, the score scale
   and the notes for this video's niche.
2. Call `get_transcript(project_id, window=i)` for every other window. For each window pick up to the number of clips
   it asks for, best first. Returning fewer is fine when the window has nothing strong.
3. Call `save_moments(project_id, clips=[...])` **once**, with the picks from all windows together. A second call
   replaces the first set (clips the user already approved are always kept).

## Each clip

`start` and `end` in seconds from the transcript's timestamps, `hook` (on-screen text, at most 10 words), `title`
(under 60 characters, honest), `why_viral` (one sentence), `virality_score` (0 to 100, strict), `category` (funny,
controversial, story, insight, emotional, hot take), `hashtags` (3 to 5, specific before broad), `description` (1 to 2
sentences), `emojis` (0 to 4 items of `{word, emoji}` for words spoken in the clip; may be empty).

## Quality bar (the short version of the rubric)

- The hook lands in the first 2 seconds: no greetings, warm-up or restated questions.
- One complete thought with a payoff; end right after it lands, on a sentence end.
- Makes sense with zero context: no unexplained "he" or "that thing", nothing that needs the screen.
- Within the length limits in the rubric. Punchy beats long.
- No two clips about the same moment. Windows overlap a little; overlapping picks are removed automatically.
- Scores are calibrated: 90+ is top 1%, 75 to 89 strong, 60 to 74 decent; leave out anything below 60.

The app then snaps each clip to word and sentence boundaries, adds a small boost for loud or laughing moments, removes
overlaps and ranks them. Report the top picks to the user with their scores and hooks.
