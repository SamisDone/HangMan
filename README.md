<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/media/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/media/banner-light.svg">
    <img alt="HangMan. Guess the word before the figure is drawn." src="docs/media/banner-light.svg" width="880">
  </picture>
</p>

<p align="center">
  Hangman in the browser, with nearly 700 words across 25 categories, a figure drawn one stroke per wrong guess, and a win/loss count that survives a refresh. Plain HTML, CSS and JavaScript, no build step.
</p>

<p align="center">
  <a href="https://hangman-sam.netlify.app/"><strong>Play HangMan</strong></a> ·
  <a href="#run-it-locally">Run it locally</a>
</p>

<p align="center">
  <img alt="HTML, CSS and JavaScript" src="https://img.shields.io/badge/HTML%20%C2%B7%20CSS%20%C2%B7%20JS-no%20dependencies-15181c?style=flat-square">
  <img alt="697 words" src="https://img.shields.io/badge/words-697-15181c?style=flat-square">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-15181c?style=flat-square"></a>
</p>

<p align="center">
  <img alt="A game in progress. The gallows and most of the figure are drawn, the word shows O, E and A in place, the message reads: Wrong! The letter R is not in the word. Lives remaining: 1. Below is an on-screen keyboard with used letters marked green or red." src="docs/media/hangman.webp" width="880">
</p>

## How to play

A random word is picked and shown as blank tiles. Guess one letter at a time, either by clicking the on-screen keyboard or by typing on your own keyboard.

- A correct letter fills in every tile where it appears and turns its key green.
- A wrong letter costs one of your six lives, turns its key red, and adds a stroke to the figure: head, body, arms and legs.
- Fill in the whole word to win. Lose all six lives and the word is revealed.

**Hint** reveals one letter of the word for you. **New game** picks a new word.

## The words

There are 697 unique words in 25 categories, including animals, food, countries and cities, sports, films, nature, technology, professions, music, space and a set of "random fun words" such as *petrichor* and *serendipity*. Multi-word names are written as one word, for example `NEWYORK` and `STARWARS`.

To add your own, edit the `this.words` array at the top of [`script.js`](script.js).

## Scores

Wins and losses are kept in your browser's `localStorage` (`hangmanWins` and `hangmanLosses`), so they stay after a refresh. Nothing is sent anywhere.

## Run it locally

There is nothing to install. Clone the repository and open `index.html` in a browser:

```sh
git clone https://github.com/SamisDone/HangMan.git
cd HangMan
start index.html        # Windows; use open on macOS or xdg-open on Linux
```

## Files

| File | What it holds |
|---|---|
| [`index.html`](index.html) | The page: canvas, word tiles, keyboard and the game-over dialog |
| [`styles.css`](styles.css) | Layout and the responsive design |
| [`script.js`](script.js) | The `HangmanGame` class: word list, guessing, canvas drawing, hints and scores |

## License

[MIT](LICENSE)
