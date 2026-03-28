# Video Agency Claude Code Setup

Turn Claude Code into a video production machine. One paste, 5 minutes, fully automated setup.

**For video editing agencies** that want to automate post-production, generate content programmatically, or both.

## What You Get

**Post-Production Automation (FFmpeg + Whisper)**
- Silence removal from talking-head footage
- Auto-captioning (Whisper transcription + burn-in)
- Color correction and color grading
- Audio mastering (normalize, denoise, compress)
- Platform reformatting (16:9 to 9:16, square, etc.)
- Batch processing entire folders
- Multi-platform export (one master, all versions)

**Content Generation (Remotion)**
- Describe a video in plain English, Claude writes the code
- Social media ads (Reels, TikTok, Shorts)
- Product demo videos with animated screenshots
- Data visualization videos (animated charts, metrics)
- Podcast audiograms with waveforms + captions
- Testimonial templates that render from a spreadsheet
- Batch render hundreds of variations from one template

**AI Voiceover (ElevenLabs)**
- Text-to-speech with natural voices
- Voice cloning from audio samples
- Integrated into Remotion render pipeline

## Quick Start

Open Claude Code in your project and paste this:

```
Fetch the SKILL.md from https://raw.githubusercontent.com/JrokCodes/video-agency-claude/main/SKILL.md and save it to ~/.claude/skills/video-agency-setup/SKILL.md (create the directory if needed). Then read that skill file and execute the full setup — ask me the questions, install everything, configure skills, and walk me through it.
```

That's it. Claude handles the rest.

## What Gets Installed

The setup asks what kind of agency you are and installs only what's relevant:

| Component | Editing Agency | Content Agency | Both |
|-----------|:-:|:-:|:-:|
| FFmpeg post-production skills | Y | - | Y |
| Whisper auto-captioning | Y | - | Y |
| Remotion video framework | - | Y | Y |
| Remotion Agent Skills | - | Y | Y |
| ElevenLabs voiceover | Optional | Optional | Optional |
| Platform export specs | Y | Y | Y |
| Delivery checklists | Y | Y | Y |

## After Setup

Just talk to Claude in plain English:

```
"Remove the silence from interview.mp4"
"Add captions to all videos in /raw/"
"Reformat this for Instagram Reels"
"Create a product demo video for ClientX"
"Batch render 50 testimonial videos from clients.csv"
"Master the audio and color correct final-cut.mp4"
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 2.0+
- [Node.js](https://nodejs.org/) 18+ (for Remotion)
- [FFmpeg](https://ffmpeg.org/) (for post-production)
- [Python 3](https://python.org/) (for Whisper)
- Git

## Pairs Well With

- [Self-Evolving Claude Code](https://github.com/JrokCodes/self-evolving-claude) — add persistent memory so Claude remembers your editing preferences, client specs, and workflow patterns across sessions

## License

MIT

---

*Built by [@jayydoesai](https://instagram.com/jayydoesai)*
