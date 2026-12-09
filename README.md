# Ellis Mo — Social Clips

This repo stores the finished short videos (Reels, Shorts and TikToks) for **Ellis Mo** and their captions.
Instagram, Facebook and YouTube download each video from its link here when a post goes out, so every file in this repo is **public**.
Only put finished, approved, kid-safe clips here. Never put private files, drafts or passwords here.

## How it's organized

```
<campaign>/                 one folder per campaign or season (christmas-2026, solar-system-2027 …)
  README.md                 what the campaign is, the posting plan and the status of each clip
  schedule.csv              one row per post: date, time, clip, platforms, status, post links
  <song>/                   one folder per song or video
    reels/NN-short-name.mp4       vertical 9:16 clips, 1080x1920, numbered in posting order
    captions/NN-short-name.md     the caption, hashtags and title for that clip, per platform
```

- File names: lowercase, words joined with hyphens, a two-digit number first (`03-yule.mp4`).
- A clip and its caption share the same name.
- Files must stay under 100 MB (GitHub's limit). Clips are usually 10–25 MB.

## Direct links for posting

Each video's direct link looks like this:

`https://raw.githubusercontent.com/julesprose/ellismo-social/main/<path to the file>`

Example: `https://raw.githubusercontent.com/julesprose/ellismo-social/main/christmas-2026/a-christmassy-history/reels/01-chorus.mp4`

## Who posts what

- **Instagram Reels, Facebook Reels and YouTube Shorts:** posted automatically through Windsor.ai on the schedule in `schedule.csv`.
- **TikTok:** posted by hand (by Alexa) from the same files, because TikTok only accepts automated posts from verified domains.

## Brand rules for every clip

- Say the URL out loud in text (ellismo.com/christmas). Never "link in bio".
- Words must be readable: no wobbly or animated letters, no blurred bands.
- Every clip must make sense to someone who has never seen Ellis Mo.
- No Oxford comma in captions.
