
## Track markers
Forza Horizon 4, 5, and 6 use timing markers that tell the game which parts of a song should play in different situations.

These markers control things such as:
* where a track begins;
* when the DJ speaks;
* which section plays when a race starts;
* which section loops during a race;
* which section plays after crossing the finish line;
* which section loops on the results screen.

When you add or replace a track, FHRE automatically assigns safe universal marker values so the track can work without manual configuration.

However, manually tuning the markers can make custom tracks behave much more like native Forza Horizon radio music.

FHRE includes a built-in marker editor for this purpose.

## Marker reference

### Global markers

| Marker | Description | Default |
|---|---|---:|
| `TrackStart` | Beginning of the track. | `0` |
| `End` | End of the track. | `100%` |

### Open-world / DJ markers

| Marker | Description | Default |
|---|---|---:|
| `DJStart` | Point where the DJ begins talking over the ending while the music fades. Usually best around 3–5 seconds before the end. | `100% - 5 sec` |
| `DJDrop` | Point where the opening DJ speech ends and the music comes to the front. Usually placed after the intro or on an early drop. | `0 sec` |
| `DJSegment` | DJ insert played over the middle of the track. A calmer section usually works best. | `60%` |

### Race markers

| Marker | Description | Default |
|---|---|---:|
| `TrackDrop` | Point played immediately after the race countdown. | `0 sec` |
| `TrackLoopStart` | Beginning of the section that loops during a race. | `0 sec` |
| `TrackLoopEnd` | End of the section that loops during a race. | `100%` |

During an event, the game plays:

`TrackDrop → TrackLoopEnd`

and then repeatedly loops:

`TrackLoopStart → TrackLoopEnd`

### Post-race markers

| Marker | Description | Default |
|---|---|---:|
| `PostDrop` | Point triggered when crossing the finish line. Usually best on a final drop or musical high point. | `70%` |
| `PostRaceLoopStart` | Beginning of the results-screen loop. | `70%` |
| `PostRaceLoopEnd` | End of the results-screen loop. | `90%` |

After finishing a race, the game plays:

`PostDrop → PostRaceLoopEnd`

and then repeatedly loops:

`PostRaceLoopStart → PostRaceLoopEnd`

## Important marker rules

- All markers must remain inside the `TrackStart` / `End` boundaries.
- `PostDrop` must not exceed `PostRaceLoopEnd`.
- `TrackDrop` must not exceed `TrackLoopEnd`.
- `TrackDrop`, `TrackLoopStart`, `TrackLoopEnd`, `PostDrop`, `PostRaceLoopStart`, and `PostRaceLoopEnd` are best tuned manually for each track.
- `TrackStart` and `End` may also be usable for trimming a track, but all other markers must remain inside those boundaries.