**English** · [Русский](README.ru.md)

# Social Video Compressor Skill for AI Agents

[![Latest release](https://img.shields.io/github/v/release/asv3nd3r/social-video-compressor-skill)](https://github.com/asv3nd3r/social-video-compressor-skill/releases/latest)
[![MIT License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Test FFmpeg presets](https://github.com/asv3nd3r/social-video-compressor-skill/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/asv3nd3r/social-video-compressor-skill/actions/workflows/test.yml)

Compress videos locally with FFmpeg in **Codex, Claude Code or Antigravity** and other [Agent Skills](https://agentskills.io/) clients. Get a verified MP4 copy and a size comparison. Your original stays intact. The skill never uploads your video. **Presets cannot guarantee a target file size.**

[Install](#install) · [First request](#first-request) · [What to ask](#what-to-ask) · [Follow-up questions](#follow-up-questions) · [Results](#example-results)

## Install

Run this in your project and choose your agent. Add `--global` to install for all projects.

```sh
npx skills add asv3nd3r/social-video-compressor-skill
```

[Download the install ZIP](https://github.com/asv3nd3r/social-video-compressor-skill/releases/latest/download/social-video-compressor-skill.zip) · [View on Skills.sh](https://www.skills.sh/asv3nd3r/social-video-compressor-skill/social-video-compressor) · [Skills CLI](https://github.com/vercel-labs/skills)

**Requirements** · FFmpeg 5.0+ with `libx264`, AAC and `ffprobe` on your PATH. The optional Python 3.9+ helper uses only the standard library. The [direct FFmpeg commands](.agents/skills/social-video-compressor/references/presets.md) also work without Python.

**Installer** · The `npx` command uses npm and Node.js. [Skills CLI 1.11.0](https://github.com/vercel-labs/skills/blob/v1.11.0/package.json#L160-L162) declares Node.js 22.20+. The ZIP works without Node.js or npm.

<details>
<summary>Ask your agent to install it in this project</summary>


```text
Install https://github.com/asv3nd3r/social-video-compressor-skill in this project.
Copy the entire .agents/skills/social-video-compressor folder into .agents/skills/
for Codex or Antigravity, or .claude/skills/ for Claude Code. Keep the subfolders intact.
Do not overwrite an existing installation. Check for FFmpeg and ffprobe.
If Python 3.9+ is available, run python3 scripts/compress.py check from the skill folder.
```

</details>

<details>
<summary>Manual installation, agent directories, invocation and upgrades</summary>

Extract the `social-video-compressor` folder from the install ZIP or copy [the skill folder](.agents/skills/social-video-compressor) from this repository. Place it in **one** directory below. Use a project directory for one repository or a personal directory for all projects.

| Agent | Project directory | Personal directory | Explicit invocation |
| --- | --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/social-video-compressor` |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/` | `~/.agents/skills/` | `$social-video-compressor` |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/` | `~/.gemini/config/skills/` | `/social-video-compressor` in the CLI |
| [GitHub Copilot in VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `.github/skills/` | `~/.copilot/skills/` | `/social-video-compressor` |
| [OpenCode v2](https://opencode.ai/docs/skills/) | `.agents/skills/` | `~/.agents/skills/` | `@social-video-compressor` |

For example, Codex should find `.agents/skills/social-video-compressor/SKILL.md` in your project. Keep `references/presets.md` alongside the scripts because the Python helper reads the FFmpeg commands from it. If the skill does not appear, start a new chat in the project.

`~` means your home folder. On Windows, open `%USERPROFILE%` in File Explorer. Use `py -3` instead of `python3` if needed.

**Upgrading** · Version 0.1.5 ships the same five files as 0.1.1 through 0.1.4. You can keep any of these installations. Preserve any local edits outside the skills directory. For a CLI installation, rerun the install command with the same scope. For a manual install, move the old folder elsewhere and replace it with the whole new folder, including `LICENSE` and `references/presets.md`. With Python available, open the installed folder and run `python3 scripts/compress.py check`. The check uses a generated clip and leaves no media behind.

The table lists documented paths and invocation syntax. The automated tests exercise FFmpeg and the helper independently of each agent interface.

</details>

## First request

Use a local test clip named `clip.mp4`, or substitute its path.

```text
Inspect clip.mp4 without converting it. Report the file size, resolution, frame rate and audio format. Could I keep the audio unchanged with the quality preset?
```

Expect a report and no new media file. For a mono or stereo AAC-LC first track, the Python helper can copy the audio in `quality` mode. A silent clip has no audio to copy.

## What to ask

| Goal | Prompt |
|---|---|
| Quick share | Compress `clip.mp4` for Telegram. Save a separate MP4 and compare both sizes in MB. |
| Screen recording | Make a small copy of `demo.mp4` for sharing. The narration can be mono. |
| Fine text | Keep `tutorial.mp4` in Full HD if possible. Tell me how to compare the burned-in captions at 00:12 in both files. |
| Music | Compress `concert.mp4`. Keep stereo and tell me whether you copied or re-encoded the audio. |
| Motion | Compress `gameplay.mp4` for Discord. Prioritize motion and report any change in frame rate. |
| Vertical video | Prepare `portrait.mp4` for a story. Keep it vertical and check its dimensions. |
| Size limit | Check whether `teaser.mp4` already fits in 3 MB. If it does, leave it alone. Otherwise suggest options before encoding. |
| Multiple files | Inspect all MP4s in `clips/`. List the ones larger than 10 MB and report unreadable files separately. |
| Extra tracks | Check `talk.mp4` for extra audio or subtitle tracks. Tell me what a preset would discard before you convert anything. |
| Larger copy | Compare `source.mp4` and `copy.mp4`. If the copy is larger, explain why and keep both files. |

## Follow-up questions

These are sample conversations. The first two use the [measured teaser](#example-results). The last two illustrate decisions before encoding. Results depend on the input.

### Keep the original audio

> **You** · Can we keep the audio from this teaser?
>
> **Agent** · It has stereo AAC-LC audio, which `quality` can copy.
>
> **You** · Use that preset and verify the audio.
>
> **Agent** · The 1080p copy is 4.61 MB. The AAC packets match the source.

### Meet a file limit

> **You** · Does the Full HD copy fit in 3 MB?
>
> **Agent** · It is 4.61 MB. We could try 720p from the original and measure again.
>
> **You** · Try 720p from the original. Keep stereo.
>
> **Agent** · The new copy is 2.34 MB. It fits, with re-encoded stereo audio.

### Protect subtitles

> **You** · Can you make a smaller version of my recorded talk?
>
> **Agent** · There is a separate subtitle track. The presets would drop it. Do you need it?
>
> **You** · Yes. Keep it selectable. What should we check first?
>
> **Agent** · Let’s identify its format and check player compatibility before choosing a custom export. I’ll leave the file untouched.

### Avoid unnecessary conversions

> **You** · Which videos in `clips/` are still over 10 MB?
>
> **Agent** · Only `demo.mp4` and `concert.mp4` are over the limit.
>
> **You** · Which preset would you use for each? Wait for my approval.
>
> **Agent** · I’d use `voice` for the narrated demo if mono is fine and `stereo` for the concert. We’ll need to measure each copy to confirm it fits. No files changed.

## Example results

We compressed the same 37-second podcast teaser twice, starting from the original each time. The source was a 1920×1080 H.264 MP4 at 25 fps with stereo AAC-LC audio.

| Profile | Resolution | File size | Space saved | Audio |
| --- | --- | ---: | ---: | --- |
| Original | 1920×1080 | 14.09 MB | — | Stereo AAC-LC |
| `quality` | 1920×1080 | 4.61 MB | 67.3% | Original audio copied |
| `stereo` | 1280×720 | 2.34 MB | 83.4% | Stereo AAC re-encoded |

Both copies retained 25 fps. The `quality` audio matched the source byte for byte. We measured local files before upload using v0.1.0 and FFmpeg 9.0.2 on macOS (1 MB = 1,000,000 bytes). Results vary by source. Already compressed clips can grow when re-encoded.

To reproduce the comparison method without the original footage, run `python3 -I -B bench/measure.py` from a clone. The [synthetic benchmark](BENCHMARKS.md) compares the same two profiles on a generated two-second input and verifies the audio and file sizes. Its numbers are specific to that input.

## Choose a preset

Choose based on the footage and audio. The same presets work for Telegram, WhatsApp, Discord and other apps. If the destination has a file size limit, include it in your request.

| Profile | Use for | x264 | Audio when present |
| --- | --- | --- | --- |
| `voice` | Speech, screencasts and commentary | slow, CRF 26 | AAC mono, 80 kb/s |
| `stereo` | Music or general use (default) | slow, CRF 26 | AAC stereo, 128 kb/s |
| `action` | Gameplay, sports and camera movement | slow, CRF 24 | AAC stereo, 128 kb/s |
| `quality` | Full HD, fine text and faces | slower, CRF 26 | Copy mono/stereo AAC-LC when available |

All presets export H.264 SDR with MP4 fast start at up to 30 fps. They preserve orientation and fit within 1280×720 (720×1280 for portrait) or 1920×1080 (1080×1920) for `quality`. The presets do not upscale lower-resolution video. Silent clips stay silent.

The `quality` preset trades encoding time for detail. The Python helper copies mono or stereo AAC-LC without re-encoding. For other audio it encodes AAC at 48 kHz with a 192 kb/s target, preserving mono and downmixing multichannel audio to stereo. For direct FFmpeg use, follow the [audio instructions](.agents/skills/social-video-compressor/references/presets.md#quality) before running the recipe. The JSON report identifies the audio mode as `copy`, `encode` or `silent`.

The older `--profile sample` remains available as an [extra recipe](.agents/skills/social-video-compressor/references/presets.md#sample).

**Trade-offs.** Encoding is lossy. CRF adapts to the scene, so a smaller file or an exact size is never guaranteed. The presets select the first video and audio tracks, omit soft subtitles and drop chapters. If extra tracks, 60 fps, HDR or a strict size cap matter, use a tailored workflow. The helper declines marked HDR and non-right-angle display transforms.

## Command line

Run from the repository root. Use `python` or `py -3` where appropriate.

```sh
python3 .agents/skills/social-video-compressor/scripts/compress.py check
python3 .agents/skills/social-video-compressor/scripts/compress.py inspect "input.mp4"
python3 .agents/skills/social-video-compressor/scripts/compress.py encode "input.mp4" "output.mp4" --profile quality
```

The helper reads the same recipes used by the agent. It stages the output, checks the selected streams and reports sizes, percentage saved and warnings as JSON. It refuses to overwrite existing files. Successful encoding does not measure subjective quality. Review fine text and motion at matching timestamps.

### Verify copied AAC audio

For a `quality` export with mono or stereo AAC-LC, `audio_mode` set to `copy` reports the selected mode. To confirm that the first audio track kept the same encoded data, run both commands on the local files from the example above.

```sh
ffmpeg -nostdin -v error -xerror -protocol_whitelist file -i "input.mp4" -map 0:a:0 -c:a copy -f hash -hash sha256 -
ffmpeg -nostdin -v error -xerror -protocol_whitelist file -i "output.mp4" -map 0:a:0 -c:a copy -f hash -hash sha256 -
```

Both commands must finish without errors and print the same `SHA256=` value. This compares the AAC payload, excluding timestamps and MP4 metadata. If either command fails, the comparison is inconclusive. Re-encoding (`encode`) can change the hash. Skip this check for silent clips.

## Development

Run these offline checks from a full clone with Python 3.9+ and the FFmpeg tools on PATH. The generated tests use `lavfi` and the hash muxer.

```sh
python3 -I -B tests/install.py
python3 -I -B tests/smoke.py
python3 -I -B bench/measure.py
```

The [standalone installation test](tests/install.py) copies the skill outside the repository, verifies the license, runs `check` and confirms that missing recipes cause a clear failure. The [CI workflow](.github/workflows/test.yml) tests Linux, macOS and Windows. On Linux it also checks both guides using a pinned [Skill Publisher 0.8.1](https://github.com/asv3nd3r/skill-publisher/releases/tag/v0.8.1). This development check adds no runtime dependency.

The smoke suite generates short synthetic clips in a temporary directory. It covers all presets, AAC packet preservation, audio conversion and selection, rotation, silent input, Unicode paths, fast start, invalid input, HDR detection and overwrite protection. The suite and the `check` command use FFmpeg's `lavfi` test sources. No personal footage is required.

Skills CLI 1.11.0 copied all five files from a local checkout into fresh projects for Codex, Claude Code and Antigravity on macOS. These checks verify file placement. They do not exercise conversations inside the agents.

### Build the install ZIP

Use a clean checkout and Python 3.9+ with the standard library. The packaging step does not run FFmpeg.

```sh
python3 -I tools/build_zip.py --check
python3 -I tools/build_zip.py
```

The first command verifies two in-memory builds. The second creates `social-video-compressor-skill.zip` in the current directory and prints its SHA-256. It refuses to overwrite an existing file. The archive contains exactly five files under `social-video-compressor/`, including one MIT notice. Keep the root and installed copies of `LICENSE` identical.

The install ZIP stores files without compression (`ZIP_STORED`). On Ubuntu, Skill Publisher builds a ZIP from the same source and compares it byte for byte with the project ZIP (`--require-canonical`). The `Compare ZIP SHA-256` job requires byte-identical archives from Ubuntu, macOS and Windows. Before tagging, match the candidate ZIP and `SHA256SUMS` to the `ZIP parity PASS` digest in that job.

The builder fixes paths, order, timestamps and permissions. For a release, run these commands from the installed Skill Publisher 0.8.1 folder containing `scripts/publish.py`. In a clone of the Skill Publisher repository, first change to `.agents/skills/skill-publisher/`. Replace the paths and use a new output directory.

```sh
python3 -I scripts/publish.py audit "/path/to/social-video-compressor-skill" --strict --require-bilingual --repo asv3nd3r/social-video-compressor-skill
python3 -I scripts/publish.py prepare "/path/to/social-video-compressor-skill" --strict --require-bilingual --repo asv3nd3r/social-video-compressor-skill --version 0.1.5 --out "/path/to/new-release"
```

For a rebuild of 0.1.5 after tagging, check out `v0.1.5` and append `--rebuild --tag v0.1.5` to the second command. For a new version, update the changelog and the version argument. Review the checksum, both guides and release notes. Use `audit --gate --require-bilingual` with the exact ZIP, manifest, reviewed evidence and required CI jobs before publication.

[MIT license](LICENSE) · [Changelog](CHANGELOG.md) · [Benchmarks](BENCHMARKS.md)
