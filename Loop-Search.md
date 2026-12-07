## General

Loop Search is a Marker Editor feature that analyzes a track and suggests sections that could loop smoothly. Use **Suggest seamless loops** next to `TrackLoopStart` or `PostRaceLoopStart` to see a ranked list of candidates. Preview the suggestions and apply the one that sounds best.

## How Loop Search works

The analysis combines multiple audio features and techniques:

- Chroma / pitch-class features for harmonic content.
- MFCCs for timbre analysis.
- Onset envelope and beat tracking for rhythm.
- Self-Similarity Matrix analysis for structural repetition.
- Spectral flux.
- Phase continuity.
- Cross-correlation for seam quality.
- Vocal activity detection for phrase-aware snapping.
- Bar-grid snapping based on detected BPM.

Each candidate is evaluated according to how well the audio around the proposed beginning and end points matches.

When multiple independent analysis methods identify approximately the same region, the candidate receives additional confidence.

The result is a ranked shortlist containing:

- loop start and end positions;
- confidence score;
- information about which analysis methods identified the region.

## Automatic parameter tuning

Loop Search uses automatic parameter tuning by default.

It analyzes song-level characteristics and derives suitable internal thresholds automatically.

This gives electronic music and acoustic tracks different analysis settings automatically.

For unusual tracks, the individual parameters can also be adjusted manually.

## Loop Search is an assistant

Audio analysis is inherently approximate.

Two sections that sound similar to a human listener rarely have identical spectra, so Loop Search relies on thresholds and heuristics.

Keep in mind:

- The highest-scoring candidate is not necessarily the most musical one.
- Some songs do not contain any good loopable sections.
- A slightly lower-scoring loop at a natural musical boundary may sound better.
- Always preview the loop before using it.
- Confidence values are primarily useful for comparing candidates within the same song, not between different songs.

Let Loop Search perform the tedious first pass, then use your ears for the final decision.