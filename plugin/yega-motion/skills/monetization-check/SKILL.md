---
name: monetization-check
description: Estimate whether a Yega Motion clip is likely to earn on TikTok, YouTube Shorts, YouTube or Instagram Reels, explain why, and say what to fix. Use when the user asks "will this get monetized", "is this eligible for Creator Rewards" or "check my clips".
---

# Monetization Check

This is an **estimate**. Always say: "Estimate only. TikTok and YouTube decide eligibility with their own review."
Never tell the user a clip "will be monetized" or "will earn".

## Run it

1. Find the clip: `list_clips()` for projects, then `list_clips(project_id)` for clip ids.
2. `check_monetization(clip_id, platform="")`. Platforms: `tiktok`, `shorts`, `youtube`, `reels`; empty means the
   project's own platforms.

The tool runs the automatic checks against Yega Motion's rule file (length, permission, music, captions, hook,
commentary, repeated templates, profanity, credit). Each platform comes back as `likely_ok`, `risky` or `not_eligible`,
with reasons tied to rule ids, fixes, the date the rules were last verified and the source links.

## Report

Per platform: the verdict, the reasons in plain words, and the fixes. Then add your own judgement as the editor: does
the clip add enough original value (commentary, context, edits) beyond reposting? Keep it honest and short.

Fixes the app can apply (open the clip in the Yega Motion app, Check page): lengthen past the TikTok minimum, shorten
under the Shorts maximum, add an own-voice commentary line, change the caption style, remove music, mask profanity,
turn captions or the hook on. Anything else is a manual step: tell the user exactly what to do (for example, get the
creator's permission or credit the source).

End with the rules' last-verified date, the source links and the estimate line.
