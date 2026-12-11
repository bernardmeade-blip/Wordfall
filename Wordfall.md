---
type: project
domain: personal
status: prototype
visibility: private
classification: personal
source_refs:
  - "[[Wordfall - Design Brief v1.0]]"
related:
  - "[[Development/README]]"
created: 2026-12-07
updated: 2026-12-08
---

# Wordfall

**Game concept** · [[Wordfall - Design Brief v1.0|Original design brief]] · [[Development/README|Development experiments]]

Word tiles fall into a transparent container. Drag related words together to make space before the pile overflows. A group of four words becomes explosive. Five words increase the blast radius, and six or more give the largest blast. Detonate it now to clear nearby tiles, or wait for more tiles to land within reach.

## What makes a match interesting?

Mercury and Venus can be planets or Roman gods. Adding Mars keeps both possibilities open. Adding Earth commits the group to planets. Gold could have paired with Mercury at the start, but it can’t join Mercury and Venus.

Each merge keeps every category shared by **all** words on the new tile. This rule also applies when joining two groups. A word can appear only once in a group.

## Numberfall

The companion mode uses the same falling tiles. Players combine numbers to reach a target total. The prototype uses addition only. A total below the target stays in play, an exact match becomes explosive and an overshoot is rejected. Using more tiles makes the blast stronger. Suggested targets range from 10 to 100 and stay fixed during each game.

## Current build · 8 December 2026

Open [Wordfall-v1.1.html](Wordfall-v1.1.html) locally. The previous build remains available below.

- **Challenge** adds two extra drops after each invalid merge or submitted word and resets the combo. Scheduled drops continue. Tutorials and the other difficulties have no penalty.
- **Pace** increases after six merges or a time limit, whichever comes first. The time limits are 55, 36 and 25 seconds for Relaxed, Classic and Challenge. Challenge starts at 3.5 seconds per drop and reaches 1.2 seconds. Score-based level bonuses require successful play.
- **Spellfall** uses 3–12 letters, with a minimum of four in Challenge. Tap letters in order, then press Burst. The last letter centres the blast. Longer words score more and reach farther. Three short words or two six-letter words earn a level. Undo and clear are free.
- **Word list** contains 68,531 entries from the local British English Hunspell dictionary and additional common words. This is a prototype list. Check dictionary attribution and redistribution terms before public release.
- **Playtest** whether the two extra drops feel fair at higher speeds and how often the list rejects a familiar word. Edge checks covered all nine mode and difficulty combinations, both tap and drag controls, a simulated touch tutorial and phone, tablet and desktop layouts.

## Playable prototype · 7 December 2026

Open [Wordfall-v1.0.html](Wordfall-v1.0.html) in a browser. Both modes work offline. Choose **How to play** for a short interactive tutorial.

- **Wordfall** has 714 words in 80 categories. Drag related tiles together or tap them in turn. Select a group of four or more and choose **Burst**.
- **Numberfall** uses fixed targets of 10, 25 and 50 for Relaxed, Classic and Challenge. Reach the exact total to unlock a burst.
- **Testing** — Press **D** or use **Settings → Developer tools**. Practice rounds exclude new points from records. Set a seed, pause drops, change gravity or timing, and add tiles to test combinations. Press **P** to pause.
- **Balancing** — The configuration object at the start of the script controls scoring, difficulty, physics, generation weights, hints and blast radii.

Tiles settle in five columns with eight rows below the fill line. Browser checks covered both tutorials, scoring, merges, overflow recovery, a 60-tile chain and simulated touch input in Edge. Physical tablet and phone playtesting remains open. Check whether five columns feel restrictive, the first drop interval feels right and players spot the Burst control.

## Prototype scope

The brief calls for one self-contained HTML file with embedded game data, graphics, styles and JavaScript. The game should support mouse and touch controls, keep grouped words legible and increase the pace as the player gains confidence.

## Source and status

Captured on 7 December 2026. Bernard’s second attachment, `Pasted text(1).txt`, contains the entire first copy and continues through section 23. The [[Wordfall - Design Brief v1.0|full brief]] includes both modes, balancing tools, acceptance criteria and delivery instructions. The first playable build is available for playtesting.
