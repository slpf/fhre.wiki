## Cursors

- `Start` - dashed line showing where playback begins. Set using left-click.
- `Head` - moving playback head. Move with right-click or adjust using the arrow keys.

## Playback

- `Space` - play / pause-resume / stop.
- `P` - pause / resume.
- `L` - play the selected region as a loop.
- `Left / Right` - move the playback head within the region.

## Position and view

- `Left-click / drag` - set the playback start position.
- `Right-click / drag` - move the playback head.
- `Left-click marker label` - move playback start to that marker.
- `Ctrl + Mouse wheel` - zoom around the cursor position.
- `Middle-button drag` - pan across the waveform.
- `Esc` - leave a text field and return keyboard focus to the waveform.

## Play region

- `Ctrl + Left-click` - set region start.
- `Ctrl + Right-click` - set region end.
- `Ctrl + click marker label` - snap the nearest region edge to the marker.

## Editing markers

- `Shift + hover marker label` - focus the marker.
- `Shift + drag` - move the focused marker.
- `Shift + Mouse wheel` - move the marker label vertically to separate overlapping labels.
- `Right-click marker label` - lock or unlock the marker.

Locked markers are displayed in a reddish color and cannot be moved or edited until unlocked.

## Marker value formats

Marker fields accept several formats.

Examples: 
`50%` - 50% of the track duration.
`2.5` - 2.5 seconds from the beginning.
`44100s` - 44100 samples from the beginning.

Negative values count backward from the end of the track.

For example:
`-2000s` - places the marker 2000 samples before the end.