# Viral Shorts Skills for Claude

Three ready-to-use **Claude skills** for growing a YouTube Shorts channel — legally.

| Skill | What it does |
|---|---|
| [`cc-funny-compilation`](skills/cc-funny-compilation/SKILL.md) | Finds funny clips licensed **Creative Commons (CC BY)** on YouTube, cuts them into a 1-minute vertical compilation with a hook, captions, sound effects and the required credits, then publishes on your approval. |
| [`licensed-clip-compilation`](skills/licensed-clip-compilation/SKILL.md) | Uses viral clips from Instagram, Facebook and TikTok **with each creator's written permission** (DM template, permission tracker, proof folder) or a licensing service. |
| [`viral-format-to-original`](skills/viral-format-to-original/SKILL.md) | Researches what is going viral, breaks winners down into formats (hook, beats, pacing, sound) and turns them into **original** Short concepts, scripts and AI-video prompts. |

## Why "legally" matters

Re-uploading other people's clips gets channels copyright strikes (three strikes = channel
deleted), and YouTube does not monetize "reused content" that adds nothing original. Every skill
here uses only clips you have the right to use and adds original work (hook, commentary,
sound design, voiceover), so your channel stays safe and monetizable.

## Install

**Claude (web / desktop app):** download a skill folder (or the whole repo as a ZIP), zip the
skill's folder so `SKILL.md` is inside it, and upload it in Claude's skills settings.

**Claude Code:**

```bash
git clone https://github.com/aminelaf98-cmd/viral-shorts-skills.git
cp -r viral-shorts-skills/skills/* ~/.claude/skills/
```

Then just ask Claude: *"Make a funny dog-fails compilation Short"*, *"Find viral formats in the
food niche and give me 10 original ideas"*, or *"Help me get permission for these 8 Reels"*.

## Requirements

- `ffmpeg` (video assembly)
- `yt-dlp` (only to download CC-licensed or approved clips)
- A YouTube channel; optional: a browser connected to Claude for publishing

## Custom work

Need a custom skill, a Shorts workflow or a multilingual version of your videos? Open an issue.

## License

MIT — see [LICENSE](LICENSE).
