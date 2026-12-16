# Run-On Run

An arcade maze-chase grammar game. Read the sentence at the top, then run to the joining word that fits (and, but, so, or), with or without a comma, while dodging the drones. The game never ends: every 5 sentences is a new level with faster drones, more drones and harder sentences. Wrong answers only count as misses; three drone hits end the run. Grab the star for 5 seconds of invincibility.

**Play it:** https://cmsjfushc.github.io/run-on-run/

At the end of a run, type your name to put your score on the online top-10 board (press Esc at any time to see it; during a run this pauses the game). Scores are stored in Supabase; the page uses the project's public publishable key, and the table only allows reading scores and adding new ones. Names with rude words are refused both in the game and by the database.

Controls: arrow keys or WASD to steer, Space to continue, Enter to skip the intro, M to mute. Swipe on a phone or tablet.
