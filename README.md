# Keoni Valko: videos ready to post

Finished videos for my channels (Keoni Valko | AI for Business): Instagram and Facebook Reels,
YouTube Shorts and TikTok.

This repo is public on purpose. Only finished videos that are about to be posted go here. Never raw
files, client material or anything private.

## Layout
One folder per post, named by the day it goes up:

    posts/2026-11-08-ai-ad-cost/
      video.mp4     9:16, 1080x1920
      cover.jpg
      caption.txt

Each post folder also has a `post.md` that says when and where it goes:

    when: 2026-11-08 18:00 MT
    where: Instagram (Collab with @bloomfield.ai), Facebook, TikTok, YouTube Shorts
    ready: no

`brand/` holds account pictures, not posts: `brand/bloomfield-profile-pic/` is Bloomfield's profile
picture (its README says where it goes).

## Rules for whoever posts (Muse)
- Only post folders that say `ready: yes`. Keoni flips that, or Claude does with his OK.
- Post at the `when` time, to the places in `where`, with `caption.txt` and `cover.jpg`.
- YouTube goes only to Keoni's personal channel (Keoni Valko | AI for Business), never the Bloomfield
  one. Use the `youtube title` from `post.md`.
- On Instagram, invite @bloomfield.ai as a collaborator when `where` says Collab.
- Upload the clean `video.mp4` to every app. Never reuse a TikTok download (it has a watermark).
- Never post anything that isn't in this repo.
- After posting, add `posted:` with the date and the links to that folder's `post.md`.

The videos are made in the Bloomfield AI Solutions video workshop.
