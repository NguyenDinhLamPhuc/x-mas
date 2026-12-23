# Repository Guidelines

## Project Structure

This is a small browser-based Three.js Christmas tree app with a local Node.js server. `index.html` contains the page, styles, rendering, animation, and MediaPipe hand gesture logic. `server.js` serves the app and implements the settings and media APIs. `config.json` stores user-facing settings. Put photos in `assets/photos/`, music in `assets/music/`, and fixed 3D/image resources in `assets/` (such as `.glb` and `.png`). There is no separate source or test directory.

## Run and Verify Locally

- `npm start` starts the local server at `http://localhost:3000` and opens the browser.
- `node server.js` runs the same server directly.
- `NO_OPEN=1 npm start` suppresses automatic browser opening; set `PORT` to choose a starting port.

There is no build step or automated test script. For changes, launch the app and check the affected behavior in a browser. For visual or gesture changes, verify tree rotation, open-hand scatter/reassembly, photo focus, and the festive/ending sequence as relevant. Settings changes should be checked through the in-page Settings panel and resulting files in `config.json` or `assets/`.

## Code Style and Naming

Use two spaces for indentation, semicolons, and double quotes, following the existing JavaScript and HTML. Keep browser code in the existing ES module script in `index.html` unless a change clearly benefits from a separate module. Use `camelCase` for variables and functions, `PascalCase` for classes, and uppercase names for shared constants (for example, `STATE` and `CONFIG`). Keep API paths and accepted file extensions consistent between `server.js` and the UI.

## Assets and Configuration

Avoid committing private photos, personal data, or large media files unless they are intentional project samples. Preserve user settings and existing asset paths when changing defaults. The page loads Three.js and MediaPipe from CDNs, so those features need network access in the browser.

## Commits and Pull Requests

Recent commits use short English summaries, usually imperative (for example, `Add sample photos`). Follow that style and keep each commit focused. A pull request should describe the user-visible change, list manual checks performed, and include screenshots for visual changes. Call out config or asset changes so reviewers can assess their effect.
