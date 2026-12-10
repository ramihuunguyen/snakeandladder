# Snake and Ladder Game

**[Click here to view the simulation](https://ramihuunguyen.github.io/snakeandladder/)**

## What is Snakes and Ladders?

Snakes and Ladders is a board game with 100 squares. You roll a die and move forward that many squares.

- Land at the bottom of a **ladder**: you climb up.
- Land on the head of a **snake**: you slide down.
- Reach square **100**: you finish. You need the exact roll, otherwise you stay where you are.

## How does the Markov chain work?

A Markov chain is a way to describe something that moves step by step, where **the next step depends only on where you are now**, not on how you got there.

Snakes and Ladders works exactly like this. If you are on square 30, your next move depends only on square 30 and the die. It does not matter which squares you visited before.

Each number on the die has a 1 in 6 chance, so we can work out the chance of being on each square after 1 roll, 2 rolls, 3 rolls, and so on. Adding up those chances over all the rolls before the game ends gives the average length of a game: **about 40 rolls**.

In the simulation, press **Play** to watch the chances spread across the board, one roll at a time.

## Credits

- **Book:** Robert P. Dobrow, *Introduction to Stochastic Processes with R* (Wiley, 2016), Section 3.8, Example 3.28, as suggested by Professor Vuletic.
- **Design, evaluation, and understanding:** my own (Rami Huu Nguyen).
- **Code only:** [Claude](https://claude.ai) (Anthropic).
- **Font:** IBM Plex Sans Condensed, under the SIL Open Font License.
