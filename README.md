# FrameMux

FrameMux v0.1.0 combines an explicitly supplied picture-only clip and one to eight separate, full-duration PCM WAV tracks into a new QuickTime MOV. It **does not re-encode the picture or audio**, mix tracks, replace embedded sound, infer sync, pad or trim anything. It is a deliberately strict, functional command-line proof, not a finished GUI or NLE integration.

## Requirements

- Python 3.10 or newer, with modern FFmpeg/FFprobe (locally verified on 7.1.6) available on PATH.
- A destination filesystem supporting exclusive hard links. FAT/exFAT or shares that cannot create hard links are refused rather than weakening no-overwrite behavior.
- Enough disk space for a staged output. No network access is needed by the tool.

Run from this source tree without installing:

```sh
python -m framemux --version
python -m framemux mux picture_only.mov --audio dialogue.wav --audio ambience.wav --zero-offset --output sync_review.mov --report sync_review.json
```

Or install from extracted source with `python -m pip install .` and use `framemux` in place of `python -m framemux`. Only Python's standard library is used at runtime.

The picture must contain exactly one video stream and **no existing audio, timecode data track, chapters or other streams**. Supply every desired audio track explicitly in playback order. The first audio track is flagged as the default, the others as alternatives. All tracks must begin at zero and have exactly the same decoded end time as the picture. `--zero-offset` is required: this acknowledges the strict zero-mapping rule, not proof of artistic sync. For a 25-frame 25fps picture this means exactly 48,000 samples per channel at 48kHz (or 44,100 at 44.1kHz). If a track differs by even one sample, FrameMux holds the job. It will not automatically discard existing sound or guess a sync point.

## Supported v0.1 scope

| Item | Scope |
| --- | --- |
| Picture | Local MOV/MP4-family file, one H.264/HEVC/ProRes stream, progressive exact CFR, zero-origin presentation timestamps, square-pixel (or unspecified SAR), no stream side data or embedded timecode, no HDR PQ/HLG |
| Sound | Explicit local WAV files, each one PCM signed integer little-endian stream (16, 24 or 32 bit), mono/stereo, 8–192 kHz, exact continuous sample timeline from zero |
| Output | New MOV only, verified QuickTime brand, explicit stream-copy mapping, optional new JSON report |
| Verification | SHA-256 source hashes, ordered encoded video packet payload hashes and exact PTS/DTS/durations/flags, ordered native-pixel decoded frame SHA-256 hashes and exact rational CFR frame timestamps, count and endpoint, video codec/geometry/color/extradata metadata, meaningful picture container/stream tags, exact decoded canonical integer PCM32 hashes and sample counts/channel layout/rate/endpoint for every track |

A conventional mono/stereo layout is inferred from channel count only if the WAV's channel layout is unspecified. No channels are mixed or remapped. File-global WAV metadata/chunks are not transplanted into a MOV; recognized meaningful tags cause a HOLD. This is not a WAV archival backup. Artwork, subtitles, extra picture streams, side-data rotations/HDR, nontrivial edits, unusual codecs, VFR, nonzero start, gaps, chapters, float PCM, inconsistent metadata, or unverified exact timing/content are explicitly unsupported. A codec/format combination within these nominal categories may still be refused if the muxer changes packet payload, timestamps, metadata or decoded content.

## Safety and limitations

- Never overwrites sources or outputs. The staged output is created on the destination filesystem. FrameMux verifies it, checks source hashes again, and publishes with an exclusive hard link. It never uses `-shortest`, automatic audio mapping, conversion, arbitrary offsets, or automatic fallback encoding.
- All inputs must be explicit local regular files. Symlink inputs and duplicate input aliases are rejected. Inputs are rehashed immediately before publishing, not silently repaired.
- `PASS_TECHNICAL_ONLY` certifies the observed requested stream mapping, timing and content equivalence, not creative sync, NLE compatibility, monitor playback, broadcast compliance or all possible container-specific metadata. It is not a substitute for listening and viewing.
- Packet equality is verified for video; PCM audio can be repacketized by the MOV muxer, so audio is verified via native codec properties, exact canonical decoded integer samples, count, layout, rate and continuity. The WAV container itself is intentionally not copied.
- Audio/source file metadata sidecars contain local paths; only share if appropriate. Source files are not published by FrameMux. Verification requires multiple full reads and can take substantial time for long/high-resolution files. FFmpeg subprocesses have a one-hour per-process timeout and frame/packet metadata is held in memory, so very large assets may be impractical.
- A report sidecar is optional; JSON is also returned on stdout. Exit code 0 is a technically verified publication; exit code 2 is a HOLD or invalid arguments. A hardlink failure withholds the requested output and rolls back only its own linked sidecar. Unsupported cases are not fixed silently.

## Tests

```sh
python -m unittest discover -s tests -v
```

Tests use generated color-motion test patterns and simple synthetic sine tones, not actual music or private footage. They exercise real stream-copy MOV/MP4/H.264/HEVC/ProRes, exact fractional rates and sample offsets, multiple independent PCM tracks, actual raw decoded image/audio comparisons and video packet payload hashes, malformed inputs, disallowed timing, late output collision and fail-closed verification paths. Linux tests have been run locally; Windows/Linux hosted CI configuration is included for future independent runs. No real camera/NLE/Windows/macOS/hardware certification is implied.
