# Who Stole the Ladoo?

One ladoo is missing. Six relatives. Five tell the truth.

**Play it: https://shineyrbl-byte.github.io/ladoo-chor/**

![Who Stole the Ladoo?](screenshot.png)

## How to play

Tap a box to ask one person about one time. They say where they were and who was with them. Five people always tell the truth. The thief lies about one moment only, when they were alone in the kitchen. Look for two stories that cannot both be true, then name the thief. You have a limited number of questions.

## How it works

Every case is made by the computer. It invents where everybody was, hides one lie, and then checks all six people to make sure that only one of them can be guilty. The clue on the plate is always true. On the easy level, stories that do not fit turn red.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
