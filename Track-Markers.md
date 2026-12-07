## General
The FHRE Marker Editor supports Forza Horizon 2 (Xbox One), Forza Horizon 3 (Xbox One and UWP), and Forza Horizon 4, 5, and 6. Timing markers tell the game which parts of a track to play in different situations.

Depending on the game, you can use markers to control the following.
* where a track begins;
* when the DJ speaks;
* which section plays when a race starts;
* which section loops during a race;
* which section plays after crossing the finish line;
* which section loops on the results screen.

When you add or replace a track, FHRE can automatically assign default marker values for the selected game.

However, manually tuning the markers can make custom tracks behave much more like native Forza Horizon radio music.

FHRE includes a built-in marker editor for this purpose.

## Marker reference

### Global markers

| Marker | Description | Default |
|---|---|---:|
| `TrackStart` | Beginning of the track. | `0` |
| `End` | End of the track. | `100%` |

### Open-world / DJ markers

| Marker | Games | Description | Default |
|---|---|---|---:|
| `DJStart` | All supported games | Point where the DJ begins talking over the ending while the music fades. Usually best around 3 to 5 seconds before the end. | `100% - 5 sec` |
| `DJDrop` | All supported games | Point where the opening DJ speech ends and the music comes to the front. Usually placed after the intro or on an early drop, within the first 30 seconds. | `5 sec` |
| `DJSegment` | FH3 to FH6 | DJ insert played over the middle of the track. A calmer section usually works best. | `60%` |
| `StingerStart` | FH2 | Where the station stinger begins before the DJ transition. | 1 second before `DJStart` |

### Race markers

| Marker | Games | Description | Default |
|---|---|---|---:|
| `TrackDrop` | All supported games | Where playback starts after the race countdown. Best placed at the start of the track's main section, just after the intro. | `0 sec` |
| `TrackBreakDown` | FH2 | Track breakdown marker used during events. | `70%` |
| `TrackLoopStart` | FH3 to FH6 | Where playback resumes each time the race loop repeats. | `off` |
| `TrackLoopEnd` | FH3 to FH6 | Where the race loop ends. | `off` |

If the race loop is enabled, playback starts at `TrackDrop` and continues to `TrackLoopEnd`, then jumps back to `TrackLoopStart`.

### Post-race markers

| Marker | Games | Description | Default |
|---|---|---|---:|
| `TrackBreakDown` | FH3 | Where playback jumps when you cross the finish line. Usually best on a final drop or musical high point. | `70%` |
| `PostDrop` | FH4 to FH6 | Where playback jumps when you cross the finish line. Usually best on a final drop or musical high point. | `70%` |
| `PostRaceLoopStart` | FH3 to FH6 | Where playback resumes each time the post-race loop repeats. | `off` |
| `PostRaceLoopEnd` | FH3 to FH6 | Where the post-race loop ends. | `off` |

If the post-race loop is enabled, playback starts at the finish marker and continues to `PostRaceLoopEnd`, then jumps back to `PostRaceLoopStart`.

Use [Loop Search](https://github.com/slpf/fhre/wiki/Loop-Search) to find sections that could loop smoothly.

## Disabling race and post-race loops

In Forza Horizon 3, 4, 5, and 6, clear `TrackLoopStart`, `TrackLoopEnd`, `PostRaceLoopStart`, and `PostRaceLoopEnd` in the Marker Editor to turn off both loops. Keep `TrackDrop` and your game's finish marker set to the points you want to hear at the start and finish of the race. With both loops off, the radio can move on to the next track when the current one ends during a race. This track-switching behavior has been tested in Forza Horizon 4, 5, and 6.

## Important marker rules

- Keep all active timing markers within the `TrackStart` and `End` boundaries. Use those two markers to trim silence if needed.
- If the race loop is enabled, `TrackDrop` must be before `TrackLoopEnd`. If the post-race loop is enabled, the finish marker must be before `PostRaceLoopEnd`.