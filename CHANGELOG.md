# Changelog

All notable changes to the `video-speed` Agentino skill are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this skill adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] — 2026-04-23

First public release for the Agentino marketplace.

### Added

- `agentino skill exec video-speed` time-warps a video by a configurable factor:
  - Range `[0.25, 4.0]`; `1.0` rejected as a no-op.
  - Video re-timed via `setpts=<1/speed>*PTS`.
  - Audio pitch-preserving path: `atempo` chain decomposes extreme factors into stages within the `[0.5, 2.0]` native range (e.g. `4×` → `atempo=2,atempo=2`).
  - Audio pitch-varying path: `asetrate` + `aresample` gives the classic chipmunk/doom effect.
  - Optional `drop_audio=true` for extreme factors where pitch artefacts show up.
  - Single `filter_complex` pass with `libx264` CRF 20 + AAC 192 kbps + `+faststart`.

### Tested

- 13.57 s input @ 2× → 6.87 s output, voice natural pitch.
- 13.57 s input @ 0.5× → 27.10 s output, voice natural pitch.
- Zero findings from `agentino skill exec skill-security-check -i path=skill.yaml` (fail-on = high).

### Requires

- Agentino ≥ 1.2.0-rc.1
- `ffmpeg` (and `ffprobe`) on `PATH`
