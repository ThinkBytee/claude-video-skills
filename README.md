# Claude Video Skills

A collection of [Claude Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for **video editing** and **motion graphics**.

| Skill | What it does |
|---|---|
| [`ffmpeg-video-editing`](skills/ffmpeg-video-editing/SKILL.md) | Trim, join, crop, resize, speed, compress, audio, GIFs — FFmpeg recipes and safe workflow |
| [`motion-graphics-remotion`](skills/motion-graphics-remotion/SKILL.md) | Animated titles, lower thirds, kinetic type and templated videos in React with Remotion |
| [`after-effects-expressions`](skills/after-effects-expressions/SKILL.md) | AE expressions (wiggle, loops, bounce, rigs) and ExtendScript automation |
| [`captions-subtitles`](skills/captions-subtitles/SKILL.md) | Whisper transcription, SRT/VTT/ASS, burned-in and social-style word-by-word captions |
| [`color-grading`](skills/color-grading/SKILL.md) | Log → Rec.709, white balance, LUTs (apply and create), HDR → SDR, looks, shot matching, scopes |
| [`video-edit-planning`](skills/video-edit-planning/SKILL.md) | Briefs, edit decision lists, pacing, repurposing long videos, platform export specs |

## Install

### Claude Code (as a plugin)

```bash
/plugin marketplace add ThinkBytee/claude-video-skills
/plugin install video-skills@claude-video-skills
```

### Claude Code (copy skills directly)

```bash
git clone https://github.com/ThinkBytee/claude-video-skills.git
cp -r claude-video-skills/skills/* ~/.claude/skills/
```

### Claude.ai / Claude Desktop

Zip a skill folder (e.g. `skills/ffmpeg-video-editing`) and upload it under **Settings → Capabilities → Skills**.

## Requirements

Depending on the skill: [FFmpeg](https://ffmpeg.org), [Node.js 18+](https://nodejs.org) (Remotion), [Whisper](https://github.com/openai/whisper) or whisper.cpp, Adobe After Effects.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Make the `description` say *when* Claude should use it.
3. Put long references or scripts next to `SKILL.md` and link to them from it.

## License

MIT
