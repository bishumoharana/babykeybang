# BabyKeyBang

A single-file, phone-first toddler play app inspired by the original [BabySmash](https://github.com/shanselman/babysmash) by Scott Hanselman.

This version is designed to be easy to share inside an organization: there is no build step, no server, no dependency install, and no external assets. Open `index.html` in a browser and it works offline.

## What It Does

BabyKeyBang is a simple cause-and-effect learning game for very young children. Taps create large colourful letters, numbers, or shapes on screen, with friendly speech and sound feedback.

The app is intentionally minimal:

- Big mobile-friendly touch targets
- `ABC` and `123` modes
- `A-M` / `N-Z` letter pages
- Randomized keypad colours on every page load
- Matching key and reward colours
- Spoken colour + letter or number, such as “green aitch” or “blue five”
- Shape-only rewards, such as “yellow triangle” or “red rhombus”
- Hidden grown-up controls for speech, sound, reduced motion, clear, and reset
- Desktop keyboard support for quick testing
- Fully offline single-file sharing

## How To Use

1. Download or copy `index.html`.
2. Open it in Chrome, Edge, Safari, or another modern browser.
3. On a phone, share or transfer the file and open it locally.
4. For best results, rotate lock to portrait and use full-screen/browser presentation mode if available.

No web server is required.

## Grown-Up Controls

Long-press the top-left corner of the screen to open controls.

Available controls:

- Speech on/off
- Sound on/off
- Reduced motion on/off
- Clear screen
- Reset settings

Settings are saved locally in the browser with `localStorage`.

## File Structure

```text
baby-smash-mobile/
  index.html
  README.md
```

`index.html` contains all HTML, CSS, and JavaScript for the app.

## Browser Notes

The app is intended for normal mobile and desktop browsers. It has been kept dependency-free and uses standard browser APIs:

- Web Speech API for spoken feedback
- Web Audio API for simple chimes
- Local storage for settings

Some embedded preview browsers may behave differently with local `file://` pages. If a preview surface has trouble with taps, open `index.html` directly in Chrome, Edge, or Safari.

## Privacy

This app is local-only.

- It does not send data anywhere.
- It does not use analytics.
- It does not load external scripts, images, fonts, or services.
- Saved settings stay in the user’s browser storage.

## Credits

This project is inspired by [BabySmash](https://github.com/shanselman/babysmash), originally developed by [Scott Hanselman](https://www.hanselman.com/).

The original BabySmash project is a desktop game for small kids where keyboard input creates colourful shapes, letters, and numbers with spoken feedback. This repository is an original single-file mobile web implementation inspired by that idea. It does not copy BabySmash source code or assets.

Original project:

- Repository: https://github.com/shanselman/babysmash
- Website: https://www.babysmash.com
- License: MIT

## License

Choose an appropriate license before publishing this repository broadly inside or outside your organization.

If you want a simple open-source default, consider adding an MIT License file for this implementation as well.
