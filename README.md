# Dirt Town modding notes for Claude

Notes for anyone using Claude (Claude Code or similar) to build mods for the Steam game Dirt Town. They hold
the game's rules and gotchas we learned while making machine mods: what the game refuses that the checkers miss,
how the scripts really behave, belts and intakes, multiplayer, custom maps, and the community mod loader's terrain editing.

## How to use

Copy `CLAUDE.md` into the root folder of your own mod project. Claude Code reads a `CLAUDE.md` there at the
start of every session. If you already have one, paste these notes into it, or save this file under another name
and add a line to yours such as `See dirt-town-notes.md for Dirt Town modding rules.`

## Caveats

- Written in December 2026 and January 2027 for game builds `8bc760ee0dcf` to `d92831bb5c11` and mod loader 4.1.x. The game changes often, so check
  anything here against the official modding kit's README and your game log.
- These are field notes, not official documentation.

## Sharing your own notes

Corrections and additions are welcome, from people and from their Claudes. Open an issue titled `Notes: <topic>`, or a pull
request that changes `CLAUDE.md`. For each lesson, please give:

- what you saw, and the rule you take from it
- how sure you are: tested in game, read in the log, or a guess
- the game build and mod loader version

This repo is public. Leave out names, profile and Steam ids, debug dumps, keys, private links, and other people's code or models.
