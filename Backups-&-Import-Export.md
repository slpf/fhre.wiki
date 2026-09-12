## General

FHRE provides several ways to preserve, restore, and transfer your radio configuration.

There are three separate systems:
- **Automatic backups** — preserve the original game files before FHRE modifies them.
- **Station backups** — save the complete current state of a radio station.
- **Import / Export** — transfer selected custom tracks between stations & Forza Horizon games.

These systems serve different purposes and are independent from each other.

## Automatic backups

When a modified station is built for the first time, FHRE automatically backs up the affected original game files.

The backups are stored next to the original files using the `.bak` extension.

Original files can be restored from the application's settings using the corresponding **Restore** option.

## Station backups

You can also manually back up an individual radio station.

A station backup saves the complete selected station.

The currently selected language or bank does not affect the backup.

Manual station backups are stored in `\backups\` inside the FHRE application directory.

## Import / Export

The Import / Export system allows you to create portable archives containing selected tracks from a station and later import any of those tracks into another station.

Exports are not tied to the station they were created from or to a specific Forza Horizon game. Tracks exported from **Forza Horizon 4, 5, or 6** can be imported into another compatible station in any of the supported games.

This makes Import / Export useful for:

- moving selected tracks between radio stations;
- transferring custom music between **Forza Horizon 4, 5, and 6**;
- reusing previously configured tracks;
- maintaining a personal collection of prepared tracks;
- sharing selected track configurations without sharing an entire station backup.

## Which system should I use?

### Automatic backup

Use this when you need to:

- restore the original game files;
- undo FHRE modifications;
- recover after a failed or unwanted build.

### Station backup

Use this when you need to:

- preserve the complete current state of a station;
- create a restore point before editing a station;
- return a modified station to an earlier FHRE configuration.

### Import / Export

Use this when you need to:

- save only selected tracks;
- move tracks between stations;
- transfer tracks between **Forza Horizon 4, 5, and 6**;
- reuse or share prepared track configurations.