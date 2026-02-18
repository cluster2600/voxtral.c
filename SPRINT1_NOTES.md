# Sprint 1 Notes — voxtral.c fork

## Upstream Sync

Synced fork with [antirez/voxtral.c](https://github.com/antirez/voxtral.c) upstream. Commits merged:

- `--monitor` live continuous transcription mode
- WAV parsing fix for piped `ffmpeg` output (non-seekable streams)
- New audio samples added to `samples/`
- Adapter buffer compaction: reclaims consumed tokens to reduce memory pressure
- MPS (Metal Performance Shaders) speedups
- `--from-mic` live microphone transcription + `vox_stream_flush()` API
- README updates: benchmark tables, `-I` flag documentation, latency/efficiency tradeoffs
- `benchmark.py` improvements

## Upstream Contribution

Opened PR against upstream: [antirez/voxtral.c#16](https://github.com/antirez/voxtral.c/pull/16)

**Title**: `docs: add yt-dlp stdin transcription example (closes #9)`

**Summary**: Documents how to pipe `yt-dlp` audio directly to `voxtral.c` via stdin for live YouTube/URL transcription. Addresses upstream issue #9 which identified a missing documentation gap for a common use case.

Key notes documented in the PR:
- WAV format requires seekability for header parsing; pipe output from `yt-dlp`/`ffmpeg` must use PCM or re-muxed WAV with `-fflags +genpts`
- Working command: `yt-dlp -x --audio-format wav -o - <URL> | ./voxtral <model>`
- Limitations: live streams require `--monitor` mode; VOD works directly

## Status

- Fork main: up to date with upstream as of 2026-02-18
- Upstream PR #16: open, under review
