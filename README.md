# pitch-deck-from-notes

Turns a founder's scattered notes into a 10-slide PowerPoint pitch deck (problem, solution, product, market, model, traction, competition, team, ask, contact) with one full-sentence headline per slide and only the numbers in the notes.

It asks the questions your material leaves open (each with a default) before it builds anything, then runs a "Done means" check and reports the result.

## Install

- Upload `pitch-deck-from-notes.zip` in your Claude skills settings, or
- Copy this folder into `~/.claude/skills/pitch-deck-from-notes/` (Claude Code), or
- `npx skills add arm-pz/pitch-deck-from-notes`

Check: start a new session and confirm `pitch-deck-from-notes` appears in the skill list.

## Try it

- "Make a pitch deck from my notes for investors."
- "I need slides for the bank loan meeting next week, my notes are in notes.txt."

## Boundaries

See the description in `SKILL.md`: the "Not for" clause names which skill takes each excluded request.

## Test results

Version 0.1.0: 4 pass, 0 fail executed live. Details in `TEST-CASES.md`.

## Credits

Prompt adapted from the freelancer workflows thread by @claudeskills101 on X.

## Version

See CHANGELOG.md.
