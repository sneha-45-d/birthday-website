# Bipasha Birthday Experience

An interactive, friendship-focused birthday website for Bipasha, designed as a cute Gen-Z scrapbook experience.

## Features

- Passcode-protected entry
- Passcode: `0432`
- Interactive cake and candle-lighting flow
- Candle extinguishing animation with smoke and confetti
- Letter-by-letter `HAPPY BIRTHDAY BIPASHA!` reveal
- Four interactive 3D birthday cards
- Friendship-focused messages and editable placeholders
- Scrapbook-style memory section
- Animated gift box and typewriter-style final letter
- Pastel pink, lavender, cream, and baby-blue design
- Responsive mobile layout
- Reduced-motion accessibility support
- No music, audio, or autoplay sound

## Experience Flow

1. Enter the passcode.
2. Light the candles.
3. Blow out the candles.
4. Watch the birthday reveal.
5. Open all four friendship cards.
6. View the memory placeholders.
7. Open the final gift.
8. Read the final birthday letter.

## Run Locally

This is a static HTML, CSS, and JavaScript project. No build step is required.

Open `index.html` directly in a browser, or run a local server:

```bash
npx serve .
```

Then open the local URL shown in the terminal.

## Main Files

- `index.html` — passcode screen and base scrapbook layout
- `script.js` — passcode validation and interactive experience state flow
- `style.css` — base styling
- `creative.css` — premium gradients, glass effects, grain, and animations
- `pages.css` — scrapbook page and memory-card styling
- `birthday-stickers.png` — local birthday sticker artwork

## Customization

### Change the passcode

In `script.js`, update:

```js
code.value === '0432'
```

### Change Bipasha's messages

The birthday copy is inside the `render()` function in `script.js`. Update the card messages, memory captions, and final letter there.

### Add real memories

Replace the emoji placeholders in the memories section with real image URLs or local image paths. Do not use personal photos unless you have permission to include them.

### Change the birthday girl image

Update the `girl` image URL at the top of `script.js`.

## Notes

- The project intentionally avoids music and audio.
- The interactions are click-based for reliable mobile behavior.
- The four cards must all be opened before the memories step unlocks.
- The final letter is typed one character at a time after opening the gift.
