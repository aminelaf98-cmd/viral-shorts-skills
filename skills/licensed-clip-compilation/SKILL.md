---
name: licensed-clip-compilation
description: Build a compilation Short from viral clips found on Instagram, Facebook or TikTok by first getting each creator's written permission (or a licence from a clip-licensing service), tracking proof, then editing and publishing with credits. Use for "compilation of Instagram/TikTok/Facebook clips", "ask creators for permission", "licensed viral clips".
---

# Licensed viral-clip compilation

The best viral clips live on Instagram, Facebook and TikTok, and their creators own them. This
skill gets them legally: **no clip is downloaded or edited until its creator (or a licensing
service) has said yes in writing.** A permission is cheap to ask for — many small creators agree
in exchange for credit and a link.

## 1. Scout candidates (links only, no downloads)

Browse Reels / TikTok / Facebook for the theme. For each promising clip record, in
`permissions.csv`:

```
clip_id,platform,url,creator_handle,creator_profile,views_seen,why_funny,status,asked_on,answer_on,proof_file,credit_text,conditions
c01,instagram,https://www.instagram.com/reel/...,@handle,https://instagram.com/handle,2.1M,"cat steals the burger",to_ask,,,,,
```

Skip clips that are themselves re-uploads (another account's watermark, "credit to…"): the
poster cannot give permission. Skip clips where the joke is a child, a person hurt or humiliated,
or a private moment.

## 2. Ask for permission

Send a direct message from the creator's real account (adapt language and tone; keep it short):

```
Hi @handle! Your video "<short description>" made us laugh so much 😂
We run the YouTube channel <channel name> (<link>). May we include this clip in a
funny compilation Short? We will:
• credit you on screen and link your profile in the description
• use only your clip as you posted it (no watermark removal)
• take it down any time you ask
The video may be monetized on YouTube. Could you reply "Yes, you can use it" if that's OK?
Thank you!
```

- Status → `asked`. Follow up once after 3–4 days; then drop it.
- A yes must cover: YouTube, compilation, monetization. A vague "sure 👍" to a message that said
  all three is fine; a yes to something else is not.
- Save a screenshot of the reply as proof (`proof/c01.png`), status → `approved`, note any
  conditions (e.g. "tag @handle in the first line").
- Ask the creator to send the original file; otherwise download only the approved URL.

### Alternative: licensing services

Clip-licensing companies (for example ViralHog and similar agencies) represent viral videos and
license them for a fee or revenue share. Use them when the creator does not answer, and keep
their licence document as proof. Check each service's current terms yourself; they change.

## 3. Edit — only `approved` rows

Use the same structure and ffmpeg recipe as the `cc-funny-compilation` skill (steps 3–7):
funniest clip first, hook card in the first 1.5 s, numbered captions, sound design, optional
voiceover, 9:16 with blurred background, −14 LUFS, ≤ 60 s. Credits on screen use each row's
`credit_text` (default: `Video: @handle`).

## 4. Description

```
<one funny line about the compilation>

Clips used with permission:
#1 @handle – <profile link>
#2 @handle – <profile link>
...
Want your clip featured or removed? Contact: <email>
```

## 5. Publish

Only after the channel owner has approved the final video, title, description and visibility.
Upload via YouTube Studio or a connected publishing tool.

## 6. Keep the promise

If a creator asks for removal, remove the clip (trim in Studio or take the video down) within
24 hours and set the row to `revoked`. Keep `permissions.csv` and `proof/` forever: they are your
defence against a copyright claim.

## Never

- Download or edit a clip whose status is not `approved`.
- Treat "it's public" or "everyone reposts it" as permission.
- Remove watermarks or the creator's name.
