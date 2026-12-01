# Metadino 🦖

A daily dinosaur guessing game. Find the mystery dinosaur by using the family tree: each guess tells you the closest group you share with the answer.

**Play it:** [Metadino](https://metadino.ridwanb.com)

## How to play

- Guess a dinosaur genus. You get **20 guesses**.
- After each guess you see the smallest group (clade) you share with the mystery dinosaur, such as Theropoda or Ceratopsia. Smaller shared groups mean a closer relative.
- A family tree grows as you explore. Branches your guesses rule out fade away, and an info box explains your closest group so far.
- Aim for variety early (a theropod, a sauropod, an armored dinosaur) to find the right branch, then narrow in.
- The **daily puzzle** is the same for everyone and changes at midnight UTC. Every dinosaur appears once per cycle before any repeats. **Random** mode is for practice.
- Stats (streaks, win rate, average guesses) are saved in your own browser only.

## Features

- 898 dinosaur genera across 42 groups
- Interactive family tree with a "reveal full tree" option for beginners
- Emoji results grid to share without spoilers
- Light and dark mode
- A single static HTML file with no backend and no build step

## Running it

Open `index.html` in a browser. To host it, upload `index.html` to any static host. This site runs on GitHub Pages.

## Credit

Metadino is a fan-made game **inspired by [Metazooa](https://metazooa.com)**, created by Abe Train of [Trainwreck Labs](https://trainwrecklabs.com). It is an independent project and is not affiliated with or endorsed by them. Please go and play the original.

## Transparency: this was written by an AI

**All of the code, the dinosaur list, the family tree and the group descriptions in this project were written by Claude, an AI assistant made by Anthropic.** [Your name] directed the project through conversation, made the design decisions, and is responsible for publishing it, but did not write the code by hand.

What that means in practice:

- The dinosaur names, their groupings and their time periods came from the AI's own knowledge, not from a database. They were checked with scripts for things like duplicates and implausible ages, but **not verified name by name against a scientific source**. Expect some errors.
- The family tree is a **simplified cladogram**. Real relationships between dinosaurs are debated, and some placements here are one reasonable choice among several.
- The group summaries are short descriptions written for this game, and each links to Wikipedia for fuller, human-written information.
- The game has been tested with automated checks of its logic, but it has not had a full human code review.

If you spot a wrong name, period or placement, please open an issue or a pull request. Corrections are very welcome.

## License

MIT. See the [LICENSE](LICENSE) file. Wikipedia content, if shown or linked, remains under its own CC BY-SA license.
