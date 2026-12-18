# Caro-Kann Trainer

A free, offline-capable web app for mastering the Caro-Kann Defence (1.e4 c6), from either side.
Live at https://set0panda.github.io/CaroKannTrainer/

It is a sister app of the [Queen's Gambit Trainer](https://github.com/Set0Panda/QueensGambit), with the same features:
drills with spaced repetition, Explore with the Lichess masters database, about 200 master games to guess through,
Stockfish 19 to play against and review your games, short lessons on Caro-Kann plans and traps, and My games for your own
Lichess and Chess.com games. English and Spanish.

**Separate from the other apps on set0panda.github.io:** its own install identity (`/CaroKannTrainer/`), its own saved
progress (`ck1`), its own offline cache (`ck-…`) and its own sign-in storage (`ck-auth`), so installing or resetting it
never touches En Prise, the Queen's Gambit Trainer, the Catalan Trainer or the rest.

**Account sync** uses the Queen's Gambit Trainer's Supabase project, so one account works in both apps, with a separate
table (`ck_progress`). To turn it on, in that project:
1. SQL Editor: run `supabase/schema.sql` from this repo.
2. Authentication -> URL Configuration: add `https://set0panda.github.io/CaroKannTrainer/` to Redirect URLs.

**Data:** `tools/build.py` downloads the positions and games from Lichess (`py -3 tools/build.py 4000 200`). Positions
without a stored evaluation are worked out with Stockfish on the device.

Licence GPL-3.0 (Stockfish). Sounds: Lichess SFX set by Enigmahack (AGPLv3+). Fonts: Archivo and Inter (OFL).
