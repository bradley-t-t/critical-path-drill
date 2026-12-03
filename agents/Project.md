# Critical Path Drill

A ten-lesson desktop course on working out a project schedule by hand, built with Electron for Mac and Windows.

## Where things are

- `app/index.html` is the whole course: its CSS and JS are inline, with no build step. It also opens in a plain browser.
- `app/main.js` only opens the window and sends any outside link to the browser.
- `app/__tests__/main.test.js` walks the whole course in a real window. package.json's `build.files` leaves it out of the app, and does not list `agents/`.

## Commands

```bash
npm install
npm start          # run the app from source
npm run verify     # walk the whole course in a real window and check every answer and hint
npm run dist       # one build, for this computer, into dist/
npm run dist:all   # both Mac builds, Apple silicon and Intel, as the release does
npm run icon       # redraw build/icon.png
```

## Building and releasing

- Pushes to `main` and every pull request run verify and build on a Mac and a Windows runner (`.github/workflows/build.yml`).
- To release, push a `v*` tag: build.yml attaches the installers to a GitHub release. Nothing reaches players any other way.
- The Mac build is unsigned (`identity: null` in package.json).
