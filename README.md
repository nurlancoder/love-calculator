# Love Calculator

A playful name-matching game styled as a carnival "high striker" machine. Type two names, drop the hammer, and the tower lights up to your score. High scores ring the bell and launch confetti.

The interface is in Azerbaijani. It is built with plain HTML, CSS and JavaScript, with no framework and no build step.

## Features

- Animated tower, bell, confetti and a result ticket
- Copy the result with one click
- Works on desktop and mobile
- Messages for empty or invalid names, announced to screen readers
- Respects the `prefers-reduced-motion` setting

## How the score works

The score comes from the letters of the two names, not from a random number, so the same two names always give the same result, in either order.

1. Both names are lowercased and everything except letters is removed. Azerbaijani letters are supported.
2. Letters that appear in both names cancel each other out, one for one.
3. The number of letters left in each name is written side by side, larger number first. For example, 3 and 4 become 43.
4. If that gives more than two digits, neighbouring digits are added, keeping only the last digit of each sum, until two remain.

If every letter cancels out, the score is 100%.

## Run it

Open `index.html` in a browser. An internet connection is only needed for the Google Fonts.

## Files

| File | Contents |
|---|---|
| `index.html` | Page structure |
| `style.css` | Layout, colours and animations |
| `script.js` | Scoring, tower animation, confetti and form handling |

This is just for fun and has no scientific basis.
