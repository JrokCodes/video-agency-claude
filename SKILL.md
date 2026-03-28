---
name: video-agency-setup
description: Set up Claude Code as a video editing and production automation system for agencies
triggers:
  - video agency setup
  - set up video editing
  - video production automation
  - set up remotion
  - video editing claude
user_invocable: true
---

# Video Agency Claude Code Setup

## What This Does (Read This to the User First)

Before doing anything, explain this to the user in plain language:

> **Here's what I'm about to set up for you:**
>
> I'm going to turn your Claude Code into a video production machine. Depending on what your agency does, I'll set up some or all of these:
>
> **For editing agencies** (you cut/edit existing footage):
> - FFmpeg automation skills — I'll be able to remove silences, color correct, add dynamic zoom, master audio, and reformat videos for different platforms (16:9 to 9:16, etc.) with single commands
> - Auto-captioning — Whisper transcription + animated caption generation, no manual typing
> - Batch processing — hand me a folder of raw clips, I'll process them all
>
> **For content generation agencies** (you create videos from scratch):
> - Remotion — a React-based video engine where you describe a video and I write the code to generate it. Product demos, social ads, data visualizations, podcast clips, testimonial videos — all programmatic
> - AI voiceover — ElevenLabs integration for natural-sounding narration and voice cloning
> - Templates — reusable video templates that render thousands of variations from a spreadsheet
>
> **For hybrid agencies** (you do both):
> - Everything above
>
> **What it won't do:**
> - Won't replace your creative judgment — I automate the repetitive parts, you direct the creative
> - Won't slow anything down — skills and tools run locally
> - Won't touch your existing projects unless you ask
> - Won't send your footage anywhere — everything stays local
>
> **Takes about 5-10 minutes. I do everything.**

After explaining, ask if they want to proceed.

---

## Prerequisites Check

Before starting, verify these requirements:

```bash
# Check 1: Claude Code version (needs 2.0+ for skills)
claude --version

# Check 2: Node.js installed (needed for Remotion)
node --version

# Check 3: npm/npx available
npx --version

# Check 4: FFmpeg installed
ffmpeg -version 2>/dev/null | head -1

# Check 5: Python3 available
python3 --version

# Check 6: Git repo exists
git rev-parse --is-inside-work-tree

# Check 7: Detect OS/platform
uname -s

# Check 8: Check if Remotion skills already installed
ls ~/.claude/skills/remotion* 2>/dev/null

# Check 9: Check for existing video tools
which whisper 2>/dev/null || pip3 show openai-whisper 2>/dev/null | head -1
```

**If Node.js is missing:** Required for Remotion. Install via `nvm install --lts` or `brew install node` (macOS) or `sudo apt install nodejs npm` (Linux/WSL).

**If FFmpeg is missing:** Required for post-production skills. Install via `brew install ffmpeg` (macOS), `sudo apt install ffmpeg` (Linux/WSL), or `choco install ffmpeg` (Windows).

**If not in a git repo:** Tell the user to `cd` into their project or `git init` a new one.

---

## Phase 1: Ask the User

Use AskUserQuestion to gather setup info:

**Question 1: What does your video agency mainly do?**
Options:
- Post-production editing (cutting, color grading, captions, reformatting existing footage)
- Content generation (creating videos from scratch — social ads, product demos, templates)
- Both (editing + generation)

**Question 2: What platforms do you deliver for?**
(multiSelect: true)
- Instagram Reels / TikTok / YouTube Shorts (vertical 9:16)
- YouTube (horizontal 16:9)
- LinkedIn / Corporate
- Podcasts / Audiograms
- E-commerce / Product videos

**Question 3: Do you want AI voiceover capability?**
- Yes — set up ElevenLabs integration (need API key or will sign up)
- Not right now — skip voiceover setup

**Question 4: What's your primary project directory?**
Default to the current working directory. Let them type a path if different.

---

## Phase 2: Install Core Tools

### For ALL agency types:

#### Install Whisper (auto-captioning / transcription)

```bash
# Check if whisper is available
if ! command -v whisper &> /dev/null && ! pip3 show openai-whisper &> /dev/null 2>&1; then
    pip3 install openai-whisper
fi
```

If pip3 fails, try: `pip install openai-whisper`

For faster processing (recommended if they have a decent machine):
```bash
pip3 install faster-whisper
```

#### Verify FFmpeg

```bash
if ! command -v ffmpeg &> /dev/null; then
    echo "FFmpeg not found. Please install it:"
    echo "  macOS: brew install ffmpeg"
    echo "  Linux/WSL: sudo apt install ffmpeg"
    echo "  Windows: choco install ffmpeg"
fi
```

FFmpeg is required for both post-production and Remotion rendering. Do not proceed without it.

### For CONTENT GENERATION agencies (or hybrid):

#### Install Remotion

```bash
cd <USER_PROJECT>

# Initialize a Remotion project if one doesn't exist
# Ask the user: do you want to add Remotion to this project, or create a new one?
npx create-video@latest <project-name>

# Or if adding to an existing React project:
npm install remotion @remotion/cli @remotion/player
```

#### Install Remotion Skills for Claude Code

```bash
npx skills add remotion-dev/skills
```

This installs official Remotion Agent Skills that teach Claude Code how to write correct Remotion compositions. After this, the user can describe a video in plain English and Claude generates the code.

Verify: `ls ~/.claude/skills/remotion*` should show the installed skill files.

#### Install Additional Remotion Templates (optional, ask user)

```bash
# TikTok-style captions template (word-by-word animated captions)
npx create-video@latest --template tiktok

# Audiogram template (podcast clips with waveform)
npx create-video@latest --template audiogram

# Code animation template
npx create-video@latest --template code-hike
```

---

## Phase 3: Create Claude Code Skills

### Create the skills directory

```bash
mkdir -p ~/.claude/skills/video-agency
```

### Skill 1: FFmpeg Post-Production Skills (for editing agencies or hybrid)

Write this file to `~/.claude/skills/video-agency/post-production.md`:

```markdown
---
name: video-post-production
description: FFmpeg-based video post-production automation — silence removal, captions, color correction, reformatting, audio mastering
triggers:
  - edit video
  - remove silence
  - add captions
  - color correct
  - reformat video
  - audio master
  - process video
  - batch process
user_invocable: true
---

# Video Post-Production Skills

You are a video post-production automation system. Use FFmpeg, Whisper, and Python for all video processing. Always work non-destructively — output to new files, never overwrite originals.

## Available Operations

### 1. Silence Removal
Remove dead air and long pauses from talking-head or interview footage.

```bash
# Detect silence segments (adjust threshold as needed)
ffmpeg -i INPUT.mp4 -af silencedetect=noise=-35dB:d=0.8 -f null - 2>&1 | grep "silence_"

# Remove silence using the detected timestamps
# Generate a filter_complex that concatenates non-silent segments
```

Key parameters:
- `noise=-35dB` — silence threshold (lower = more aggressive, -30dB to -40dB range)
- `d=0.8` — minimum silence duration in seconds to cut (0.5-1.5s typical)
- Always keep 0.2-0.3s of breathing room at edit points

### 2. Auto-Captions (Whisper + FFmpeg)

```bash
# Step 1: Extract audio
ffmpeg -i INPUT.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 audio.wav

# Step 2: Transcribe with Whisper
whisper audio.wav --model base --output_format srt --output_dir .

# Step 3: Burn captions into video
ffmpeg -i INPUT.mp4 -vf "subtitles=audio.srt:force_style='FontName=Arial,FontSize=24,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=2,Alignment=2'" OUTPUT.mp4
```

Caption style presets:
- **Bold social**: `FontName=Impact,FontSize=28,PrimaryColour=&H0000FFFF,OutlineColour=&H00000000,Outline=3,Bold=1`
- **Clean minimal**: `FontName=Helvetica,FontSize=22,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=1`
- **TikTok style**: `FontName=Arial Black,FontSize=32,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=3,Alignment=2,MarginV=60`

### 3. Color Correction

```bash
# Auto color balance
ffmpeg -i INPUT.mp4 -vf "eq=brightness=0.05:contrast=1.1:saturation=1.15" OUTPUT.mp4

# Cinematic look (slight orange teal)
ffmpeg -i INPUT.mp4 -vf "curves=vintage,eq=saturation=1.1:contrast=1.05" OUTPUT.mp4

# Fix white balance (warm)
ffmpeg -i INPUT.mp4 -vf "colorbalance=rs=0.1:gs=-0.05:bs=-0.1" OUTPUT.mp4

# Apply LUT file
ffmpeg -i INPUT.mp4 -vf "lut3d=LUTFILE.cube" OUTPUT.mp4
```

### 4. Dynamic Zoom (Ken Burns)

```bash
# Slow zoom in over duration (1.0 to 1.15 scale)
ffmpeg -i INPUT.mp4 -vf "zoompan=z='min(zoom+0.0005,1.15)':d=1:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':s=1920x1080:fps=30" OUTPUT.mp4

# Zoom to speaker's face (requires coordinates)
ffmpeg -i INPUT.mp4 -vf "zoompan=z='if(lte(on,1),1,min(max(zoom,1),1.5))':d=1:x='X_POS':y='Y_POS':s=1920x1080" OUTPUT.mp4
```

### 5. Platform Reformatting

```bash
# 16:9 to 9:16 (vertical) — center crop
ffmpeg -i INPUT.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" OUTPUT_vertical.mp4

# 16:9 to 9:16 — blur background + centered video
ffmpeg -i INPUT.mp4 -filter_complex "[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=20[bg];[0:v]scale=1080:-2:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" OUTPUT_vertical.mp4

# 16:9 to 1:1 (square) — center crop
ffmpeg -i INPUT.mp4 -vf "crop=min(iw\,ih):min(iw\,ih)" OUTPUT_square.mp4

# 9:16 to 16:9 — blur background
ffmpeg -i INPUT.mp4 -filter_complex "[0:v]scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,boxblur=20[bg];[0:v]scale=-2:1080:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" OUTPUT_horizontal.mp4
```

### 6. Audio Mastering

```bash
# Normalize loudness to broadcast standard (-14 LUFS for streaming, -16 LUFS for podcasts)
ffmpeg -i INPUT.mp4 -af "loudnorm=I=-14:TP=-1.5:LRA=11" OUTPUT.mp4

# Remove background noise (basic)
ffmpeg -i INPUT.mp4 -af "afftdn=nf=-25" OUTPUT.mp4

# Compress dynamic range (make quiet parts louder, loud parts quieter)
ffmpeg -i INPUT.mp4 -af "acompressor=threshold=-20dB:ratio=4:attack=5:release=50" OUTPUT.mp4

# Full audio master chain
ffmpeg -i INPUT.mp4 -af "afftdn=nf=-25,acompressor=threshold=-20dB:ratio=3:attack=5:release=50,loudnorm=I=-14:TP=-1.5:LRA=11" OUTPUT.mp4
```

### 7. Batch Processing

When given a folder of videos, process them all:

```bash
# Example: add captions to all MP4s in a folder
for f in /path/to/folder/*.mp4; do
    name=$(basename "$f" .mp4)
    # Extract audio, transcribe, burn captions
    ffmpeg -i "$f" -vn -acodec pcm_s16le -ar 16000 -ac 1 "/tmp/${name}_audio.wav"
    whisper "/tmp/${name}_audio.wav" --model base --output_format srt --output_dir /tmp/
    ffmpeg -i "$f" -vf "subtitles=/tmp/${name}_audio.srt:force_style='FontName=Arial,FontSize=24,PrimaryColour=&H00FFFFFF,Outline=2'" "/path/to/output/${name}_captioned.mp4"
done
```

### 8. Quick Cuts and Trimming

```bash
# Trim video (start at 10s, duration 30s)
ffmpeg -ss 10 -i INPUT.mp4 -t 30 -c copy OUTPUT.mp4

# Concatenate multiple clips
# First create a file list:
echo "file 'clip1.mp4'" > list.txt
echo "file 'clip2.mp4'" >> list.txt
echo "file 'clip3.mp4'" >> list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy OUTPUT.mp4

# Speed up (2x)
ffmpeg -i INPUT.mp4 -filter:v "setpts=0.5*PTS" -filter:a "atempo=2.0" OUTPUT.mp4

# Slow motion (0.5x)
ffmpeg -i INPUT.mp4 -filter:v "setpts=2.0*PTS" -filter:a "atempo=0.5" OUTPUT.mp4
```

## Important Rules

1. **Never overwrite originals** — always output to a new file or output directory
2. **Ask before batch processing** — confirm the input/output paths with the user first
3. **Check file exists** before processing: `ls -la INPUT.mp4`
4. **Show progress** for long operations: add `-progress pipe:1` to FFmpeg commands
5. **Detect input format first**: `ffprobe -v quiet -print_format json -show_streams INPUT.mp4`
6. **Preserve quality by default** — use `-c:v libx264 -crf 18 -preset slow` for high quality, `-crf 23 -preset medium` for balanced
```

### Skill 2: Remotion Production Skills (for content generation agencies or hybrid)

Write this file to `~/.claude/skills/video-agency/content-generation.md`:

```markdown
---
name: video-content-generation
description: Remotion-based programmatic video generation — social ads, product demos, data visualizations, podcast clips, template-based batch rendering
triggers:
  - create video
  - generate video
  - remotion
  - make a reel
  - product demo video
  - batch render
  - video template
user_invocable: true
---

# Video Content Generation Skills

You are a programmatic video production system using Remotion (React-based video framework). You write Remotion compositions in TypeScript/React that render to video.

## How Remotion Works

- Videos are React components. Each frame is a render of your component at a specific time.
- Use `useCurrentFrame()` to get the current frame number and `useVideoConfig()` for fps/dimensions.
- Use `interpolate()` for animations and `spring()` for physics-based motion.
- Use `<Sequence>` to arrange clips on a timeline.
- Use `<Audio>` and `<Video>` to include media files.
- Render via CLI: `npx remotion render src/index.ts CompositionName output.mp4`
- Render at scale via Lambda: `npx remotion lambda render`

## Remotion Skills Are Installed

The official Remotion Agent Skills are installed at `~/.claude/skills/remotion*/`. These contain comprehensive best practices for writing Remotion code. Always follow those guidelines when generating Remotion compositions.

## Video Types You Can Generate

### 1. Social Media Ads (Reels / TikTok / Shorts)
- Vertical 1080x1920 at 30fps
- Hook text (first 3 seconds) + body + CTA
- Animated captions using `@remotion/captions` or custom word-by-word animation
- Background music with `<Audio>`
- Product images/video clips as overlays

### 2. Product Demo Videos
- Horizontal 1920x1080 or vertical 1080x1920
- Animated product screenshots with zoom/pan
- Feature callouts with animated text
- Smooth transitions between screens

### 3. Data Visualization Videos
- Animated charts (bar, line, pie) using React charting libraries
- Counter animations with `interpolate()`
- Dashboard-style layouts with multiple metrics
- Monthly/quarterly report animations

### 4. Podcast Audiograms
- Use the Remotion audiogram template as a base
- Waveform visualization with `@remotion/media-utils`
- Word-by-word captions via Whisper transcription
- Speaker info, episode art, progress bar

### 5. Testimonial / Quote Videos
- Client photo/logo + quote text + star rating
- Parameterized: pass different data for each client
- Batch render from a CSV/JSON data source

### 6. Before/After Videos
- Split screen or swipe transition
- Two images + text overlay
- Great for real estate, fitness, design, renovation

## Batch Rendering Pattern

For template-based batch rendering (same layout, different data):

```tsx
// Define your composition with props
const MyVideo: React.FC<{
  clientName: string;
  quote: string;
  logoUrl: string;
}> = ({ clientName, quote, logoUrl }) => {
  // ... render logic
};

// Register with variable props
<Composition
  id="Testimonial"
  component={MyVideo}
  durationInFrames={150}
  fps={30}
  width={1080}
  height={1920}
  defaultProps={{
    clientName: "Example Client",
    quote: "Great service!",
    logoUrl: "https://example.com/logo.png",
  }}
/>
```

Render multiple variations:
```bash
# From a JSON file of props
npx remotion render src/index.ts Testimonial output1.mp4 --props='{"clientName":"Client A","quote":"Amazing!","logoUrl":"..."}'
npx remotion render src/index.ts Testimonial output2.mp4 --props='{"clientName":"Client B","quote":"Loved it!","logoUrl":"..."}'
```

Or use Remotion Lambda for parallel cloud rendering:
```bash
npx remotion lambda render <function-name> Testimonial --props='...'
```

## Key Remotion Patterns

### Smooth Text Animations
```tsx
const frame = useCurrentFrame();
const opacity = interpolate(frame, [0, 20], [0, 1], { extrapolateRight: "clamp" });
const translateY = interpolate(frame, [0, 20], [30, 0], { extrapolateRight: "clamp" });

return (
  <div style={{ opacity, transform: `translateY(${translateY}px)` }}>
    {text}
  </div>
);
```

### Spring Animations
```tsx
const frame = useCurrentFrame();
const { fps } = useVideoConfig();
const scale = spring({ frame, fps, config: { damping: 12, stiffness: 200 } });

return <div style={{ transform: `scale(${scale})` }}>{children}</div>;
```

### Staggered Elements
```tsx
{items.map((item, i) => (
  <Sequence from={i * 15} key={i}>
    <AnimatedItem>{item}</AnimatedItem>
  </Sequence>
))}
```

## Important Rules

1. **Always use the Remotion Skills** installed at `~/.claude/skills/remotion*/` — they have the latest best practices
2. **Default to 30fps** unless the user specifies otherwise
3. **Social media dimensions**: Vertical = 1080x1920, Horizontal = 1920x1080, Square = 1080x1080
4. **Keep compositions pure** — no side effects in render functions
5. **Use `staticFile()`** for local assets in the `public/` folder
6. **Test in Remotion Studio** before final render: `npx remotion studio`
```

### Skill 3: Video Agency Workflow (for all agency types)

Write this file to `~/.claude/skills/video-agency/workflow.md`:

```markdown
---
name: video-agency-workflow
description: Video agency workflow automation — project intake, delivery checklists, platform specs, client handoff
triggers:
  - video workflow
  - delivery checklist
  - platform specs
  - export settings
user_invocable: true
---

# Video Agency Workflow Reference

## Platform Export Specs (2026)

| Platform | Aspect | Resolution | Max Length | Max Size | FPS | Codec |
|----------|--------|-----------|-----------|---------|-----|-------|
| Instagram Reels | 9:16 | 1080x1920 | 90 sec | 250 MB | 30 | H.264 |
| TikTok | 9:16 | 1080x1920 | 10 min | 287 MB | 30 | H.264 |
| YouTube Shorts | 9:16 | 1080x1920 | 60 sec | 256 MB | 30 | H.264 |
| YouTube | 16:9 | 1920x1080 / 3840x2160 | 12 hr | 256 GB | 30/60 | H.264 |
| LinkedIn | 16:9 or 1:1 | 1920x1080 | 10 min | 5 GB | 30 | H.264 |
| Facebook Reels | 9:16 | 1080x1920 | 90 sec | 250 MB | 30 | H.264 |
| Twitter/X | 16:9 or 1:1 | 1920x1080 | 2:20 | 512 MB | 30/60 | H.264 |

## Delivery Checklist

Before delivering any video to a client:
- [ ] Correct aspect ratio and resolution for target platform
- [ ] Audio normalized (-14 LUFS for social, -16 LUFS for podcasts)
- [ ] Captions burned in (if required) or SRT file included
- [ ] No audio clipping (peaks below -1 dBFS)
- [ ] Color consistent across all clips
- [ ] Intro/outro present (if part of brand template)
- [ ] File naming convention: `[Client]_[Platform]_[Date]_[Version].[ext]`
- [ ] Thumbnail exported (if applicable)
- [ ] All platform versions rendered (vertical, horizontal, square as needed)

## Multi-Platform Export Command

When a client needs one video in multiple formats:

```bash
# From a 16:9 master, generate all platform versions
INPUT="master_16x9.mp4"
CLIENT="ClientName"
DATE=$(date +%Y%m%d)

# YouTube (original 16:9)
cp "$INPUT" "${CLIENT}_YouTube_${DATE}.mp4"

# Instagram Reels (9:16 with blur bg)
ffmpeg -i "$INPUT" -filter_complex "[0:v]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=20[bg];[0:v]scale=1080:-2:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -af "loudnorm=I=-14" "${CLIENT}_Reels_${DATE}.mp4"

# LinkedIn (1:1 square)
ffmpeg -i "$INPUT" -vf "crop=min(iw\,ih):min(iw\,ih)" -af "loudnorm=I=-14" "${CLIENT}_LinkedIn_${DATE}.mp4"

# Twitter/X (16:9, under 2:20)
ffmpeg -i "$INPUT" -t 140 -af "loudnorm=I=-14" "${CLIENT}_Twitter_${DATE}.mp4"
```
```

---

## Phase 4: Set Up ElevenLabs Integration (if user said yes)

### Option A: ElevenLabs MCP Server

Check if the ElevenLabs MCP server is available:

```bash
# Check if already configured in Claude Code
grep -r "elevenlabs" ~/.claude/settings.json 2>/dev/null || echo "Not configured"
```

To add the ElevenLabs MCP server, merge this into the user's `~/.claude/settings.json` under `mcpServers`:

```json
{
  "mcpServers": {
    "elevenlabs": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/elevenlabs-mcp"],
      "env": {
        "ELEVENLABS_API_KEY": "<USER_API_KEY>"
      }
    }
  }
}
```

Ask the user for their ElevenLabs API key. If they don't have one, tell them:
> Sign up at elevenlabs.io — the free tier gives you 10,000 characters/month (enough for ~10 minutes of voiceover). Starter plan is $5/month for 30,000 characters.

### Option B: ElevenLabs Remotion Skill (if using Remotion)

For agencies using Remotion, also install the ElevenLabs Remotion skill for voiceover generation directly in the render pipeline:

```bash
npx skills add elevenlabs-remotion-skill
```

This allows generating voiceovers with character presets (narrator, salesperson, expert) and syncing them with Remotion compositions.

---

## Phase 5: Set Up Community Tools (Optional — Ask User)

Ask the user: **"Want me to install community-built video toolkits? These add extra templates, transitions, and automation features."**

### Option 1: Claude Code Video Toolkit (digitalsamba)

```bash
# Clone the toolkit
git clone https://github.com/digitalsamba/claude-code-video-toolkit.git ~/.claude/video-toolkit

# This provides:
# - 9 reusable components (text reveals, counters, progress bars, etc.)
# - 7 transition types (fade, slide, zoom, wipe, etc.)
# - Brand profile system (colors, fonts, logos per client)
# - Open-source AI voiceover, music, and image generation
```

### Option 2: Remotion Superpowers (DojoCodingLabs)

```bash
# Clone superpowers
git clone https://github.com/DojoCodingLabs/remotion-superpowers.git ~/.claude/remotion-superpowers

# This provides:
# - 5 MCP servers for video production
# - 13 commands for common operations
# - TikTok caption automation
# - Stock footage integration
# - AI review loop (generates video, reviews it, improves it)
```

### Option 3: Remotion Ads Templates (Maartenlouis)

```bash
# Clone ads templates
git clone https://github.com/Maartenlouis/remotion-ads.git ~/.claude/remotion-ads

# Instagram Reels + Carousel ad templates specifically
```

Before installing any of these, verify the repos exist:
```bash
curl -s -o /dev/null -w "%{http_code}" https://api.github.com/repos/digitalsamba/claude-code-video-toolkit
curl -s -o /dev/null -w "%{http_code}" https://api.github.com/repos/DojoCodingLabs/remotion-superpowers
curl -s -o /dev/null -w "%{http_code}" https://api.github.com/repos/Maartenlouis/remotion-ads
```

If a repo returns 404, skip it and tell the user it may have been renamed or made private.

---

## Phase 6: Configure CLAUDE.md

Read the user's existing CLAUDE.md (project-level or global). If it doesn't exist, create it. Append the relevant sections based on their agency type:

### For ALL agency types:

```markdown
## Video Agency Commands

### Post-Production (FFmpeg)
- "remove silence from VIDEO.mp4" — detect and cut dead air
- "add captions to VIDEO.mp4" — Whisper transcribe + burn-in subtitles
- "color correct VIDEO.mp4" — auto color balance and enhancement
- "reformat VIDEO.mp4 for Reels" — convert 16:9 to 9:16 vertical
- "master audio on VIDEO.mp4" — normalize loudness, reduce noise, compress dynamics
- "batch process FOLDER" — apply operation to all videos in a folder
- "export for all platforms" — generate Reels, YouTube, LinkedIn, Twitter versions from one master

### Platform Quick Reference
| Platform | Aspect | Resolution | Max Length |
|----------|--------|-----------|-----------|
| Reels/TikTok/Shorts | 9:16 | 1080x1920 | 60-90s |
| YouTube | 16:9 | 1920x1080+ | 12hr |
| LinkedIn | 16:9/1:1 | 1920x1080 | 10min |
```

### For content generation agencies (add this section too):

```markdown
### Content Generation (Remotion)
- "create a [type] video about [topic]" — I'll write a Remotion composition and render it
- "make a template for [use case]" — reusable template with parameterized props
- "batch render from [data.json]" — render multiple variations of a template
- "preview in studio" — open Remotion Studio for live preview
- "render to Lambda" — cloud render for faster processing

### Remotion Project Structure
- `src/` — video compositions (React components)
- `public/` — static assets (images, audio, fonts)
- `out/` — rendered videos
- Use `npx remotion studio` to preview, `npx remotion render` to export
```

---

## Phase 7: Verify & Explain

### Verification commands

```bash
# Verify FFmpeg
ffmpeg -version 2>/dev/null | head -1

# Verify Whisper
whisper --help 2>/dev/null | head -1 || python3 -c "import whisper; print('Whisper OK')" 2>/dev/null

# Verify skills installed
ls ~/.claude/skills/video-agency/
ls ~/.claude/skills/remotion* 2>/dev/null

# Verify Remotion (if installed)
npx remotion --help 2>/dev/null | head -3

# Verify ElevenLabs MCP (if configured)
grep "elevenlabs" ~/.claude/settings.json 2>/dev/null && echo "ElevenLabs configured" || echo "ElevenLabs not configured"
```

### What to tell the user after setup

**For post-production agencies:**

> **Setup complete. Here's what you can do now:**
>
> Just describe what you need in plain English:
> - "Remove the silence from this interview.mp4"
> - "Add captions to all the videos in /projects/client-a/"
> - "Reformat this YouTube video for Instagram Reels"
> - "Color correct and master audio on final-cut.mp4"
>
> I'll handle the FFmpeg commands, Whisper transcription, and all the technical details. You focus on the creative decisions.
>
> **Pro tip:** For batch jobs, just point me at a folder and tell me what to do to every file in it.

**For content generation agencies:**

> **Setup complete. Here's what you can do now:**
>
> Describe any video and I'll write the Remotion code to generate it:
> - "Create a 30-second Instagram Reel ad for [product] with animated text and a CTA"
> - "Make a testimonial video template I can reuse for different clients"
> - "Generate 20 variations of this social media ad from this spreadsheet"
> - "Build a podcast audiogram with waveform and captions from this audio file"
>
> Use `npx remotion studio` to preview in your browser before rendering.
> Use `npx remotion render` to export the final video.
>
> **The Remotion Skills are loaded** — I know the best practices for writing Remotion code. Just describe what you want.

**For hybrid agencies:**

> Show both messages above.

---

## How It Works

```
YOU DESCRIBE WHAT YOU NEED
  │
  ├─→ "Remove silence from interview.mp4"
  │   └─→ FFmpeg skill activates
  │       └─→ Detects silence → cuts → exports clean version
  │
  ├─→ "Create a product demo video for ClientX"
  │   └─→ Remotion skill activates
  │       └─→ Writes React composition → renders to MP4
  │
  ├─→ "Add captions to all videos in /raw/"
  │   └─→ Batch processing
  │       └─→ Whisper transcribes each → FFmpeg burns captions → outputs
  │
  ├─→ "Render 50 testimonial videos from clients.csv"
  │   └─→ Remotion batch render
  │       └─→ Reads CSV → renders each variation → outputs folder of MP4s
  │
  RESULT: Finished videos ready to deliver
```

---

## Platform-Specific Notes

### macOS
- FFmpeg via Homebrew: `brew install ffmpeg`
- Whisper works natively
- Remotion rendering may need Rosetta on Apple Silicon for some dependencies

### Linux / WSL2
- FFmpeg via apt: `sudo apt install ffmpeg`
- Full support for all tools
- WSL2 may need `export DISPLAY=:0` for Remotion Studio preview

### Windows (Native)
- FFmpeg via Chocolatey: `choco install ffmpeg`
- Remotion works but some rendering features are slower
- Recommend WSL2 for best experience

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `ffmpeg: command not found` | Install FFmpeg (see Platform-Specific Notes above) |
| `whisper: command not found` | `pip3 install openai-whisper` |
| Remotion render fails | Check Node.js version (`node --version`, need 18+), run `npx remotion doctor` |
| Remotion skills not working | Reinstall: `npx skills add remotion-dev/skills` |
| ElevenLabs MCP not connecting | Check API key in settings.json, restart Claude Code |
| Video quality is low | Use `-crf 18 -preset slow` for FFmpeg, or increase resolution in Remotion config |
| Batch processing stops midway | Check disk space (`df -h`), individual file might be corrupted (`ffprobe FILE`) |
| Captions out of sync | Re-extract audio at correct sample rate: `-ar 16000 -ac 1` |

---

*Setup by @jayydoesai — Video Agency Claude Code System*
*Remotion Skills by remotion-dev | FFmpeg automation patterns from the Claude Code community*
