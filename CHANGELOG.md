# Changelog

## [1.3.1] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.3.0] - 2026-12-09

### Added
- Three times as many English cards: 6,365 (was 2,021), as many as in
  French, with every theme at least doubled (animals 435, arts 462,
  fiction 417, food 611, history 361, inventions 453, kids 436, monuments
  361, music 523, myth 352, places 520, science 464, screen 457, sport
  513). The no-repeat history (7,000 cards) already covers them.

### Removed
- Owner's content rule (2026-12-09): no character, film, series or product
  still under copyright or trademark, in both languages (superheroes, Disney
  and Pixar, Star Wars, Harry Potter, Tolkien, Narnia, Roald Dahl, Dr Seuss,
  Peanuts, Garfield, Muppets, Looney Tunes, Smurfs, Tintin, Asterix, Lucky
  Luke, Le Petit Prince, video-game heroes, copyrighted films and TV shows,
  brand toys and foods...), and Guy Fawkes and Emperor Hirohito. Public-domain
  tales, myths and classics (Sherlock Holmes, Alice, Peter Pan, Oz, the
  Jungle Book, Winnie-the-Pooh's 1926 names) and real people stay. About 300
  public-domain or generic cards per language replace part of them: English
  5,877 cards (fiction 272, screen 300, animals 262, kids 426), French 5,925
  (fiction 293, screen 259, animals 285, kids 545). Decks dealt from the same
  seed differ from before.

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.


## [1.2.9] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.2.8] - 2026-12-09

### Fixed
- The countdown reads the clock instead of counting ticks: a tick that runs
  late (slow repaint) no longer stretches the turn, and the time the reader
  sleeps is not counted.

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.
- Each second only the clock is repainted, not the whole screen (less work
  for the reader's single core).

## [1.2.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.2.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.2.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.
- The README screenshot shows the game in English.

## [1.2.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.2.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.2.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.2.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.2.0] - 2026-11-10

### Added
- More than twice as many French cards: 6,347 (was 2,774), with every
  theme at least doubled except history (331, was 176). The game
  remembers the last 7,000 cards it dealt (was 3,000), so it goes through
  the whole bank before repeating one.

## [1.1.3] - 2026-11-09

### Fixed
- A language tried once in the game's Language menu no longer sticks for
  good: the game follows KOReader's language (French when KOReader is in
  French), and a language picked in the game holds until KOReader's language
  changes. A language picked with an earlier version is forgotten once.

## [1.1.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.0] - 2026-11-03

### Changed
- Cards are remembered across games until every card of the selected themes
  has been dealt (the whole deck, instead of the last 150 cards). The cards
  already remembered are carried over.

## [1.0.2] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: Three Rounds (Trois manches) — 2–4 teams, one deck of 30/40/60 cards played in three rounds (describe freely, one word only, mime only).
- Timed turns (30/45/60 s) with big Found / Pass / Undo buttons, hand-over screens between turns, per-round and total scores, round-over bar with New game.
- Configurable passing (rounds 2–3, all rounds, never) and card themes; recently played cards are dealt last.
- 2,774 French and 2,021 English cards in 14 themes, mostly famous names (historical figures, scientists, inventions, artists, musicians, fictional characters, places, monuments, sports stars, myths, food, animals, kids).
- Team names remembered, game in progress saved.
- Interface in English, French, Spanish and German; content in French or English.
