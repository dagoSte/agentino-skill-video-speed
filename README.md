# video-speed

> **Speed up or slow down a video with optional pitch preservation. Handles 0.25× slow-mo to 4× fast, chaining atempo filters so voices stay natural.**

An Agentino skill that time-warps a video by a configurable factor. Video is re-timed via `setpts`, audio via either `atempo` (pitch-preserving, default — voices stay at natural pitch when you speed them up) or `asetrate` (classic chipmunk / doom-demon effect when you disable pitch preservation).

Range is `0.25× … 4.0×` in either direction. `atempo` only accepts `[0.5, 2.0]` natively, so for extreme factors the skill chains multiple atempo stages (`2× → atempo=2`, `4× → atempo=2,atempo=2`, `0.25× → atempo=0.5,atempo=0.5`).

## Install

Requires [Agentino](https://github.com/dagoSte/agentino) ≥ `1.2.0-rc.1` and `ffmpeg`.

```bash
brew install ffmpeg                                                    # macOS
# sudo apt install ffmpeg                                              # Debian / Ubuntu

agentino marketplace install agentino-os/agentino-skill-video-speed
agentino skill show video-speed
```

## Use

### 2× fast with natural voice

```bash
agentino skill exec video-speed \
  -i video_path=/tmp/tutorial.mp4 \
  -i speed_factor=2.0 \
  -i output_path=/tmp/tutorial.2x.mp4
```

### 0.5× slow-mo

```bash
agentino skill exec video-speed \
  -i video_path=/tmp/action.mp4 \
  -i speed_factor=0.5 \
  -i output_path=/tmp/action.slowmo.mp4
```

### Chipmunk mode (pitch varies with speed)

```bash
agentino skill exec video-speed \
  -i video_path=/tmp/interview.mp4 \
  -i speed_factor=1.5 \
  -i preserve_pitch=false \
  -i output_path=/tmp/interview.chipmunk.mp4
```

### Drop audio entirely (for extreme speeds)

```bash
agentino skill exec video-speed \
  -i video_path=/tmp/timelapse.mp4 \
  -i speed_factor=4.0 \
  -i drop_audio=true \
  -i output_path=/tmp/timelapse.4x.mp4
```

### Example output

```json
{
  "output_path": "/tmp/tutorial.2x.mp4",
  "input_duration_s": 613.2,
  "output_duration_s": 306.6,
  "speed_factor": 2.0,
  "preserve_pitch": true,
  "audio_dropped": false
}
```

## Use with agentino run

```bash
agentino run "speed up /tmp/tutorial.mp4 to 2x with natural voice, save to /tmp/tutorial.2x.mp4"
```

For slow-mo: `agentino run "slow /tmp/action.mp4 to half speed, save to /tmp/action.slow.mp4"`.

## Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `video_path` | string | **required** | Source video. |
| `speed_factor` | number | **required** | Playback multiplier. 1.0 = original, 0.5 = slow-mo, 2.0 = 2× fast. Range: [0.25, 4.0]. `1.0` is rejected as a no-op. |
| `output_path` | string | `<video>.<speed>x.<ext>` | Destination MP4. |
| `preserve_pitch` | boolean | `true` | Use `atempo` so voices keep natural pitch. Disable for chipmunk / doom-demon effects. |
| `drop_audio` | boolean | `false` | Strip audio entirely — useful for extreme speeds where pitch artefacts become audible. |

## Outputs

- **`output_path`** — absolute path to the time-warped MP4.
- **`input_duration_s`**, **`output_duration_s`** — expected relationship: `output ≈ input / speed_factor`.
- **`speed_factor`** — resolved factor.
- **`preserve_pitch`** — whether the audio was pitch-preserved in the final mix.
- **`audio_dropped`** — whether the audio was stripped.

## How it works

1. **Validate** `speed_factor` is in `[0.25, 4.0]` and not `1.0` (no-op).
2. **Video filter** — `[0:v]setpts=<1/speed>*PTS[vout]`.
3. **Audio filter (if audio present and not dropped):**
   - Pitch-preserving path: `_atempo_chain(speed)` decomposes the factor into a chain of atempo stages each within `[0.5, 2.0]` — e.g. `4×` → `atempo=2.0,atempo=2.0`, `0.3×` → `atempo=0.5,atempo=0.6`.
   - Pitch-varying path: `asetrate=<orig_rate * speed>,aresample=<orig_rate>,asetpts=PTS-STARTPTS` — shifts pitch then re-samples back to the original rate so downstream players handle it cleanly.
4. **Render** — `libx264` CRF 20 + AAC 192 kbps + `+faststart`.

## Safety

- `sandbox_level: none` (ffmpeg discovery).
- `network_access: false`.
- `file_access: read-write`.
- `agentino skill exec skill-security-check -i path=skill.yaml` → zero findings.

## License

MIT — see [`LICENSE`](./LICENSE).
