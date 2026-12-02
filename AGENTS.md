# Workout Timer

Read and follow the shared rules in [../../dotfiles/AGENTS.md](../../dotfiles/AGENTS.md) first (git, builds, version numbers, Android and web-app conventions). This file only has what is specific to this project.

A small static web app (plain HTML/CSS/JS, no build step) with timed workouts:
Plank Timer, Ab Workout, Kegel Timer (which asks: quick ~70 s or long 5 min),
Stretch Timer, and Set Timer (a stopwatch plus a set counter).

Set Timer is built to be as low power as a web page can be: it is always pure
black with dim gray text, whatever the theme; it has no ticking interval (the
time is worked out from a start time saved in `localStorage`, so it survives
closing the app); it redraws once a second only while visible and running; and
it keeps the screen on only while running. Keep it that way.

- `index.html`: the screens (home, chooser, timer, set timer, coming soon)
- `app.js`: the stick-figure drawings, the workout definitions (`WORKOUTS`), the timer, the set timer and the routing
- `styles.css`: styles, with light and dark themes
- `sounds/`: the wood-block tick and the bell
- `manifest.webmanifest`, `sw.js`, `icons/`: make it an installable, offline
  web app (PWA). The service worker is network-first, so pushed changes show
  up on the next load; the app has no version number. The service worker's
  file list is `FILES` in `sw.js`.
  `icons/*.png` are rendered from `icons/icon.svg` and `icons/icon-maskable.svg`.

## Mobile first

This app is meant to be used on a phone. It's fine if it also works on desktop,
but phones come first.

- **Every screen should fit on a phone screen without scrolling.** That includes
  the home screen and the timer screen for every workout, mid-workout, with
  descriptions, captions and controls all showing. Aim for a small phone
  (about 375 x 600 visible in the browser) as well as larger ones.
- Size things with the viewport in mind (`dvh`/`vw` with `clamp()`), not just
  fixed pixels, and check new content (longer names, descriptions, extra
  elements) against that limit.
- Keep tap targets big. The user is usually on the floor, glancing at the
  phone from a distance, so the important things (the countdown, the
  exercise vs. rest state) must be readable at a glance.

## Hosting

The app is hosted on GitHub Pages at
https://mhenry1384.github.io/Rove-WorkoutTimer/ and redeploys automatically
(about a minute) on every push to `main`. The user installs it from there as
an app on their phone, and the installed app picks up pushed changes the next
time it's opened online.

## Testing

Add `?test` to the URL (for example `index.html?test#/abs`) to make every
segment, and Get Ready, last at most 5 seconds.
