# Higher Lower Game (Celebrity Followers Edition)

A console-based "Higher or Lower" guessing game inspired by the **100 Days of Code: The Complete Python Pro Bootcamp** by Angela Yu.

Instead of comparing follower counts of generic accounts, this version compares a small set of celebrities. The player is shown two celebrities (A and B) and must guess which one has more followers. Guess correctly to keep your streak going — guess wrong and the game ends with your final score.

## How to Play

1. Run the script:
   ```bash
   python higher_lower_game.py
   ```
2. You'll see two celebrities, A and B, along with B's name/country (A's follower count is revealed to help you compare).
3. Type `A` or `B` to guess who has more followers.
4. If you're correct, your score goes up and a new celebrity (B) is brought in to challenge the winner.
5. If you're wrong, the game ends and your final score is printed.

## Example

```
A: ronaldo from Portugal - 42 followers
B: messi from Argentina
Who has more followers? 'A' or 'B': a
Correct! messi had 32 followers. Score: 1
A: messi from Argentina - 32 followers
B: shakira from Colombia
Who has more followers? 'A' or 'B': b
Wrong! Final score: 1
```

## Features / Fixes Made

This version cleans up a few common bugs from the original draft:

- **No infinite loop** — the game now properly ends when you guess wrong.
- **Accurate scoring** — fixed a bug where correct "B" guesses awarded double points.
- **No duplicate/tied matchups** — a helper function (`pick_new`) ensures the two celebrities being compared are never the same person or tied in follower count.
- **Input validation** — typing anything other than `A`/`B` just asks again instead of silently counting as a loss.
- **Cross-version compatible f-strings** — avoided nested identical quotes inside f-strings, which only work on Python 3.12+.

## Requirements

- Python 3.6 or higher

## Possible Extensions

- Track and display a running **high score**.
- Add more celebrities / categories (athletes, musicians, actors).
- Add a difficulty mode (e.g. only show follower counts as ranges, not exact numbers).
- Build a GUI version using `tkinter` or a web version using Flask.

## Credits

Built while following the *100 Days of Code: The Complete Python Pro Bootcamp* by Angela Yu, with custom modifications and bug fixes.
