# DIALGRID release notes

> GridLoc: four in a row between callers, for The Major BBS v10
>
> GridLoc (1996-1999) by PSI, PolarShock Interactive. This version by Marc
> (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section is shipped in the package as
DIALGRID\DIALGRID.RLN.

## v1.0.1 (2026-12-26) Four in a row is back

> PSI's Worldgroup game, written new for The Major BBS v10

As you remember it
- Nine boards and a main channel. Challenge anybody on the BBS, watch the
  games of others, talk to all, to your channel or to one person.
- The board, the messages and the commands of the original: /chal, /acc,
  /j, /s, /h, /nochal, ga, and 1 to 7 to drop a piece.
- The Top Ten, ranked as before: wins times the share of games won.

New
- The board stays on the screen and chat runs below it. Pieces fall, the
  winning four blink, a clock shows the time left.
- Arrow keys and Enter drop a piece; 1 to 7 still work.
- What you type is never broken up by messages from others.
- The computer plays, too: /chal computer, with easy, medium or hard. For
  practice only; it changes no scores.
- /again challenges your last opponent once more.
- Page Up and Page Down show older messages.
- Help, rules and the Top Ten on pages of their own.
- Callers without ANSI can play: they get the board as plain text.

What works differently from the original
- When a player quits or thinks too long, the other one gets a win. A
  setting brings back the old way, where nobody did.
- A challenge ends after five minutes, and there are ten seconds between
  two challenges (settings).
- If two people challenge each other, their game begins at once.
- /acc looks only among those who challenged you, so a few letters of the
  name do.

For the sysop
- 24 settings on two setup pages inside the game: type SETUP or SETUP 2.
  Changes work at once.
- Every text can be changed in CNF, colors included. No edit there can
  crash the BBS.
- Keys for who may play, who may watch unseen, and who pays no charge.
- No activation code, no trial period.

Safety
- Every setting and every loaded score is range-checked. A DIALGRID.MSG
  from another version turns the game off with an audit trail note
  instead of stopping the BBS.
- Hanging up during a game counts as quitting and gives the line back
  clean.

Good to know
- Scores of PSI's GridLoc can't be used; everybody starts from zero.

## v1.0.0 (2026-12-26) First build, only for the test board

> Never published. It passed all but one of its tests on a real v10 board.

- After a restart of the BBS only one player's score was loaded. The rest
  were still in the file, but began at zero again with their next game.
  1.0.1 loads them all.
