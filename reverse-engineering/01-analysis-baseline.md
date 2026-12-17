# Dionakra — Reverse Engineering Baseline

## 1. Original Software

- Copyright year: 1998
- Publisher: Midas Interactive Entertainment
- CD-ROM creation date: 1999-02-19
- Executable: Dionakra.exe
- Architecture: PE32, Intel i386
- Graphics API: DirectDraw
- Resolution: 800 x 600
- Color depth: 8-bit indexed color

## 2. Analysis Environment

- Operating system: CachyOS Linux
- Compatibility layer: Wine 11.23 Staging
- Virtual desktop: 800 x 600
- Runtime compatibility: verified

The game successfully runs under Wine without installing
the original DirectX redistributable.

## 3. Executable Identification

SHA-256:
ef9bde22ed036cec309af880d4732beecbdb2ac3dd202dea716d4e768b0cb374

## 4. Resource Inventory

- 50 DLD level files
- 19 PCX graphics files
- 2 RIFF palette files
- 27 WAV sound effects
- 11 CD audio tracks
- 4 AVI video files

## 5. DLD File Format

All 50 level files have a size of 481532 bytes.
The initial signature and bitmap header were validated
across the entire collection.

The files contain a proprietary data section followed
by a standard Windows Device-Independent Bitmap.

The interpretation of some proprietary fields remains
unconfirmed.

## 6. Confirmed Gameplay Observations

- Initial score: 5000 points.
- Initial lives: 3.
- Waiting before launching the ball does not change the score.
- Losing a life does not decrease the score.
- Pressing Escape suspends gameplay and requests confirmation
  before aborting the current mission.
- Explosive bricks destroy adjacent ordinary bricks.
- Adjacent explosive bricks can trigger chain reactions.
- Mouse and keyboard controls are available.

## 7. Unresolved Questions

- Meaning of the proprietary DLD header field.
- Scoring rules.
- Brick resistance and damage behavior.
- Extra generation probabilities.
- Ball movement and collision algorithms.
- Difficulty progression.
- Rendering loop and timing.

## 8. Next Phase

Static executable analysis using Ghidra.

The initial objectives are to identify imported libraries,
executable sections, program entry points, strings and
major software components.

## 9. Project Scope

This research documents the historical software for
educational purposes.

Original assets, levels, executable files and decompiled
source code must not be distributed through this repository.

The browser-based project will use independently developed
code, original levels and original audiovisual assets.
