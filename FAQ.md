# FAQ

## Which Forza Horizon games does FHRE support?

FHRE supports adding custom tracks to radio stations in Forza Horizon 2 (Xbox One), Forza Horizon 3 (Xbox One and UWP), and Forza Horizon 4, 5, and 6.

## Can I replace or disable the original tracks?

Yes. You can replace stock tracks with your own music, disable individual original tracks, or keep them alongside your custom tracks.

## Do I have to edit the track markers?

No. FHRE provides default marker values, so you can add tracks and play without manually editing them.

Marker editing is optional and is mainly intended to make custom tracks behave more naturally during races, post-race screens, and DJ transitions.

## I added custom tracks to Horizon Opus, but they switch to other tracks in event zones. Why?

This is normal behavior for the **Horizon Opus** station.

The game can switch tracks when entering certain event areas. The same thing happens with the original soundtrack and is part of how the station works.

FHRE cannot disable this behavior.

## I added tracks and built the bank, but they do not play or behave incorrectly. What should I check?

Make sure the game files used by FHRE are the **original, unmodified files**.

FHRE relies on the structure of the original radio sound banks. If those files were previously modified by another radio replacement tool, FHRE may be unable to read or rebuild them correctly.

Restore or verify the original game files and try again.

## Can using FHRE get me banned?

I consider the risk to be **very low**, but no third-party modification can be guaranteed to be completely risk-free.

FHRE modifies the game's audio banks and does not inject code into the game process. In my opinion, this is considerably less invasive than modifications that rely on DLL injection.

Use the tool at your own risk.

## Can I turn off race and post-race loops?

Yes. In the Marker Editor, clear `TrackLoopStart`, `TrackLoopEnd`, `PostRaceLoopStart`, and `PostRaceLoopEnd`. With both loops off, the radio can move on to the next track when the current one ends during a race. This behavior has been tested in Forza Horizon 4, 5, and 6. See [Track Markers](https://github.com/slpf/fhre/wiki/Track-Markers) for details.