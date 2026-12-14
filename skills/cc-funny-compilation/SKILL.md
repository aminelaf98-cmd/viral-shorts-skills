---
name: cc-funny-compilation
description: Build a 1-minute vertical compilation Short of funny clips that are licensed Creative Commons (CC BY) on YouTube, with a hook, captions, sound effects and required credits, then publish it to YouTube on the creator's approval. Use for "make a funny compilation", "compilation Short", "fails compilation", "CC clips video".
---

# Creative Commons funny compilation → YouTube Short

A compilation is only safe when every clip is one you are allowed to reuse. On YouTube that
means videos the uploader marked **Creative Commons Attribution (CC BY)**: anyone may reuse them,
including commercially, as long as the original creator is credited. Everything else (Instagram
Reels, Facebook videos, TikToks, ordinary YouTube videos) is off limits unless the creator gives
written permission — use the `licensed-clip-compilation` skill for those.

YouTube also demonetizes "reused content": clips stitched together with nothing added. So every
compilation made with this skill adds real original work: a hook, a theme, ranking or commentary
captions, sound design, and ideally a voiceover.

## 0. Pin down the brief (one round of questions at most)

- Theme: e.g. "animals failing at jumps", "unexpected endings", "kitchen fails".
- Channel it goes to, and language of the captions.
- Length: default 55–60 s, 9:16, 1080×1920.
- Voice: none, the creator's own, or a TTS voice the creator chooses.

## 1. Find sources (Creative Commons only)

1. On YouTube, search the theme (e.g. `funny dog fails`), open **Filters**, choose **Creative Commons**.
2. Open each candidate and confirm the description panel says
   **"Creative Commons Attribution licence (reuse allowed)"**. No label = not CC = do not use.
3. Reject a clip, even when it is CC, if:
   - it contains commercial music, TV, film or sports footage (the uploader may not own those, and Content ID will claim them);
   - it is obviously a re-upload of someone else's TikTok/Reel (watermarks, "credit to…") — the uploader had no right to license it;
   - the joke is a child, a person in real pain or danger, or a private moment someone would not want shared;
   - it shows a serious injury.
4. Log every accepted clip in `sources.csv`:

```
clip_id,url,title,channel,channel_url,license_checked_on,start,end,why_funny
c01,https://youtube.com/watch?v=...,"Dog misses the sofa",Some Channel,https://youtube.com/@...,2026-12-14,00:12,00:18,"hesitation then belly flop"
```

Aim for 10–14 candidates to end with the best 7–9.

## 2. Get the files

Download only URLs that passed step 1, for example with `yt-dlp` on a machine that has network
access:

```bash
yt-dlp -f "bv*[height<=1080]+ba/b" --merge-output-format mp4 -o "raw/%(id)s.%(ext)s" "<url>"
```

If downloads are not possible in this environment, ask the creator to run the command (or save the
files) and attach them.

## 3. Pick the moments

- 6–9 clips of 4–8 s each; cut 0.5 s before the action and end 0.3 s after the punchline.
- Find the punchline fast: `ffmpeg -i raw/x.mp4 -af "astats=metadata=1:reset=1,ametadata=print:key=lavfi.astats.Overall.RMS_level" -f null -` (laughs/crashes are loud peaks) and `-vf "select='gt(scene,0.4)',showinfo"` for cuts.
- Order: the funniest clip FIRST (it is the hook), the second-funniest LAST (it rewards the viewer who stayed), build in between.

## 4. Add the original value (this is what makes it yours and monetizable)

- **Hook card 0–1.5 s** over the first clip: a promise, e.g. "Try not to laugh: #7 is impossible".
- **Numbered countdown** or a running joke caption on each clip ("He had ONE job").
- **Sound design**: whoosh on cuts, record scratch before a punchline, a laugh-track sting at most twice.
- **Voiceover** (optional, strongly recommended): one short funny line per clip, recorded by the creator or generated with a TTS voice they approved.
- **Loop**: the last frame should cut naturally back into the first clip.

## 5. Assemble with ffmpeg

Per clip: trim, fill a 9:16 frame with a blurred copy behind the original, add the credit line:

```bash
FONT=$(fc-list | grep -iE "Bold" | head -1 | cut -d: -f1)
ffmpeg -y -ss 00:12 -to 00:18 -i raw/c01.mp4 -filter_complex "\
[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=24:2,eq=brightness=-0.15[bg];\
[0:v]scale=1080:-2[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2,fps=30,\
drawtext=fontfile=$FONT:text='#7  HE HAD ONE JOB':fontsize=78:fontcolor=white:borderw=8:bordercolor=black:x=(w-tw)/2:y=330,\
drawtext=fontfile=$FONT:text='Clip\: Some Channel (CC BY)':fontsize=30:fontcolor=white@0.85:borderw=3:bordercolor=black:x=60:y=h-470[v];\
[0:a]aresample=48000,loudnorm=I=-16:TP=-1.5[a]" -map "[v]" -map "[a]" -c:v libx264 -crf 18 -preset veryfast -c:a aac -ar 48000 seg01.mp4
```

Keep text inside the Shorts safe area: below y≈220, above y≈1500, and away from the right 140 px.
Then join, add the music/SFX bed and master to −14 LUFS:

```bash
for f in seg*.mp4; do echo "file '$f'"; done > list.txt
ffmpeg -y -f concat -safe 0 -i list.txt -c copy joined.mp4
ffmpeg -y -i joined.mp4 -i sfx_bed.wav -filter_complex "[0:a][1:a]amix=inputs=2:normalize=0,loudnorm=I=-14:TP=-1.5[a]" -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k -movflags +faststart final.mp4
```

## 6. Credits (required by CC BY)

- On screen: the small "Clip: <channel> (CC BY)" line on every segment (step 5).
- In the description, one line per clip:
  `#7 "Dog misses the sofa" by Some Channel – https://youtube.com/watch?v=... – licensed CC BY`

## 7. Check before publishing

- Contact sheet: `ffmpeg -i final.mp4 -vf "fps=1,scale=216:-1,tile=10x6" -frames:v 1 sheet.png` — look for text overlapping faces, black bars, a weak first frame.
- Loudness: `ffmpeg -i final.mp4 -af ebur128 -f null -` → about −14 LUFS.
- Length ≤ 60 s unless the creator asked otherwise; first frame is already funny (no fade-in).

## 8. Publish (only on the creator's explicit approval)

Show the creator the title, description with credits, tags, visibility and the video. After a yes,
upload through YouTube Studio (or the creator's connected publishing tool): "Made for kids" =
as the creator decides; altered/synthetic content = No unless AI was used realistically; paid
promotion = No. Never publish a version the creator has not seen.

## 9. After 24–48 h

Open YouTube Studio → Content → the video's **Restrictions** column. A copyright claim means a clip
contained something the uploader did not own: trim that segment in Studio's editor or replace the
clip, and remove that source from future use.

## Never

- Use a clip without the CC BY label or written permission.
- Remove or hide watermarks, or crop out the creator's name.
- Upload a compilation with no hook, captions, commentary or other original work.
- Publish without the creator's approval of the final version.
