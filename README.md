# 🚀 Capital Launch

A free, open-source game for learning all 50 US state capitals.

**Play it:** https://avetsedrakyan1-eng.github.io/capital-launch/

Type the capital of each state before the 20-second timer runs out. Every correct answer blasts your rocket higher toward the Moon.

## Features

- **Four modes:** Classic (10 states), Endless (keep going until you lose 3 lives), Reverse (see the capital, type the state), and Map (a state glows on a US map and you name its capital).
- **Thrust and altitude:** harder capitals and faster answers give more thrust (Tourist, Cadet, Astronaut, Deep Space, One in a Galaxy). The rocket flies up through the clouds, the edge of space, and orbit, then past the Moon, Mars, Jupiter, Saturn, Neptune, and beyond the galaxy.
- **Speed Run:** start with a 60-second clock and answer as many capitals as you can. Each right answer adds 3 seconds and each wrong answer takes 2 away.
- **Multiple choice:** switch from typing to picking 1 of 4 answers (click or press keys 1–4). Works in every mode and in friend lobbies. Answers are worth 75 points, and the hint removes two wrong choices. In Map mode, every state is labeled with its name (tiny East Coast states use callout abbreviations).
- **New places:** in Endless, every 10 correct answers takes you to a new destination: the Moon, Mars, Jupiter, Saturn, then Neptune.
- **Play with friends:** create a lobby to get a 5-character code. Friends type the code to join from their own device, the host picks the mode and starts the game, and everyone plays the same states with a live leaderboard.
- **Light and dark mode:** switch with the ☀️/🌙 button in the corner.
- **Home button:** leave a game at any time (tap twice to confirm).
- **Weak-spot learning:** states you miss come back more often, and the menu tracks how many of the 50 you've mastered.
- **Time Boost:** every 5 correct in a row earns a power-up that adds 10 seconds.
- **Autocorrect:** misspell a capital and the right spelling pops up. Press Enter to fix it, then Enter again to answer.
- **Points:** +100 per correct answer, up to +100 for speed, up to +125 for streaks. A hint halves the answer points; a wrong answer costs 25.
- **Badges:** Perfect Mission, No Hints Needed, On Fire, and Speed Demon bonuses at the end of each round.
- **Ranks and rockets:** points become XP to rank up from Cadet to Space Legend, plus stardust to unlock rocket skins in the Hangar.
- **Study mode:** see the states you missed after every round and practice just those.
- **Extra study tools:** `study.html` has flashcards, a multiple-choice quiz, and a searchable list of all states and capitals.

Everything runs in the browser. No install, no account, and progress is saved on your device.

## Run it locally

Download the files and open `index.html` in any web browser.

## Changing the data

State and capital pairs live in the `DATA` array in `index.html`.

## Contributing

Pull requests are welcome. Ideas: more study sets (state nicknames, abbreviations, US history), new rocket skins, or sound settings.

## License

MIT. See `LICENSE`.

## Third-party code and data

`peerjs.min.js` is [PeerJS](https://github.com/peers/peerjs) 1.5.5 (MIT license). It connects players' browsers directly for multiplayer lobbies, using the free PeerJS cloud server to find each other.

## Map data

`map-data.js` holds simplified US state shapes from [us-atlas](https://github.com/topojson/us-atlas), which is based on public domain US Census Bureau data.
