---
name: upload-checklist
description: Pre-upload checklist for Yega Motion clips going to YouTube Shorts, TikTok or Instagram Reels - title, hashtags, first-frame hook, music rights, credit. Use before the user posts clips or asks "is this ready to post".
---

# Pre-upload checklist

Get the clips with `list_clips(project_id)`. Each rendered clip has a folder with `clip.mp4`, `thumbnail.jpg`,
`meta.json` and `meta.txt`. Read `meta.json` and `meta.txt`, then report each item as pass or fix:

1. **Rights.** The user's own content, a creator who allows clipping (check their program's rules), or clearly fair
   use. If unsure, say so plainly.
2. **Credit.** If the source is someone else's, the description credits them, and the handle is right.
3. **Title** under 60 characters, curious but honest: the clip must pay off what the title promises.
4. **3 to 5 hashtags**, specific before broad. No misleading tags.
5. **First frame.** The hook text and a face or the action are on screen from the first frame. Look at
   `thumbnail.jpg`, and at the first frame if the user can share it.
6. **Music.** No copyrighted songs from the original video; they can get the clip muted or claimed.
7. **Format.** 1080x1920 vertical. Under 60 seconds is safest for every platform; YouTube Shorts allows up to 3
   minutes.
8. **Captions.** In sync, nothing cut off, names spelled right (fix words in the Yega Motion app's Review page).
9. **Ending.** Ends right after the payoff, not mid-sentence.
10. **Description.** Paste from `meta.txt`; its first line must work on its own.

Post the clip natively to each platform, never with another platform's watermark.
