This guide covers the Marker Editor in Forza Horizon 2 (Xbox One), Forza Horizon 3 (Xbox One and UWP), and Forza Horizon 4, 5, and 6.

## 1. Decide whether to use loops

In Forza Horizon 2, skip to step 2. The loop settings in this step apply to Forza Horizon 3, 4, 5, and 6.

I recommend turning both loops off. This simplifies marker setup and lets the radio move on to the next track when the current one ends during a race. This track-switching behavior has been tested in Forza Horizon 4, 5, and 6.

To turn off both loops, clear `TrackLoopStart`, `TrackLoopEnd`, `PostRaceLoopStart`, and `PostRaceLoopEnd`, then skip to step 2.

### 1a. Find loops if you want to use them

Use **Suggest seamless loops**, the two-arrow button next to `TrackLoopStart` or `PostRaceLoopStart`. See [Loop Search](https://github.com/slpf/fhre/wiki/Loop-Search) for details.

Preview how each suggestion transitions from the end back to the start, then pick the one that sounds best. I usually skip close to the end of the loop to listen to the transition itself. In most cases, checking the first few suggestions is enough.

For the race loop, I prefer the longest suitable section because it may repeat throughout the race. The position and length of the post-race loop are generally less important.

## 2. Set TrackDrop

Place `TrackDrop` at the start of the track's main section, just after the intro. This is the point the game plays after the race countdown. If the race loop is enabled, `TrackDrop` must be before `TrackLoopEnd`.

## 3. Set the finish marker

Use `TrackBreakDown` in Forza Horizon 3 or `PostDrop` in Forza Horizon 4, 5, and 6. Place the marker on a final drop or another strong section for the finish. If the post-race loop is enabled, place the finish marker before `PostRaceLoopEnd`.

Forza Horizon 2 uses `TrackBreakDown` as an event marker. Continue to step 4 for DJ transitions.

## 4. Set the DJ markers

You can leave these markers at their defaults or fine-tune them for the track.

- In Forza Horizon 3, 4, 5, and 6, `DJSegment` works well in a quieter instrumental section in the second half of the track.
- `DJDrop` works well in an instrumental section near the beginning. I usually place it 10 to 15 seconds into the track.
- `DJStart` works well near the end, where the fade-out begins.
- In Forza Horizon 2, use `StingerStart` to set where the station stinger begins before the DJ transition.

## 5. Trim silence

Use `TrackStart` and `End` to trim silence at the beginning or end of the track. Keep all active timing markers within those boundaries.

## Quick way to place a marker

1. Left-click the desired position on the waveform.
2. Click **Set this marker to start** next to the marker you want to update.