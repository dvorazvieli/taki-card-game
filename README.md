# Taki Card Game – Browser Game Hub

A browser game hub written in plain JavaScript, HTML and CSS, without frameworks. Its main game is **Taki**, a popular Israeli card game similar to Uno, played against a computer opponent. The hub also includes sign-in and three smaller games.

Written by hand, without AI tools.

![Taki game](screenshots/game.png)

## Taki: the computer opponent

On its turn, the computer player looks at its hand and at the card on the pile, and chooses a move by priority:

1. A **Taki** card in the pile's color: it plays it and then throws, one after another, all its other cards of that color.
2. Otherwise, a regular card that matches the pile's color or number.
3. If nothing fits, it draws a card from the deck.

The game keeps track of the full game state: whose turn it is, both hands, the pile and the deck, special cards such as Plus 2, and the end of the game.

## The game hub

| | |
|---|---|
| ![Game hub](screenshots/game-hub.png) | **Sign-in and registration**, stored in the browser (localStorage)<br><br>**Taki** against the computer<br><br>**Bul Pgia**: a code-breaking game in the style of Mastermind<br><br>**Catch the Square**: a reaction game with a score<br><br>**Memory game**: matching pairs of pictures |

## Tech

Vanilla JavaScript (DOM, timers, game state), HTML5, CSS3. Runs entirely in the browser, no server.

## How to run

Open `html/enter.html` in a browser, register, and choose a game.
