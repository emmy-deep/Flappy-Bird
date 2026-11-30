# Flappy Bird Web Game

## Run locally
1. Extract the ZIP.
2. Open the `flappy-bird-web` folder.
3. Double-click `index.html` to run in Chrome or Edge.

No Node.js, database, server, or external library is required.

## Controls
- Space / Up Arrow / W: flap
- Mouse click / touch: flap
- Start / Play again button: start or restart

The game is endless: pipes keep generating until the bird hits a pipe, ceiling, or ground. Best score is saved in the browser using localStorage.

## Test checklist
- Start with the button.
- Start with Space and with a screen tap.
- Check that score increases after passing pipes.
- Hit a pipe and confirm Game Over appears.
- Restart and confirm the game starts again.
- Refresh the page and confirm Best score remains.
- Test a narrow/mobile viewport and touch controls.

## Publish as a website
A simple option is GitHub Pages:
1. Create/sign in to GitHub.
2. Create a public repository, e.g. `flappy-bird`.
3. Upload `index.html` to the repository root.
4. Open repository Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select `main` and `/ (root)`, then Save.
7. Wait for the published URL shown in the Pages section.

## Publish on Google Play
Google Play does not publish a raw website as an Android app. The web game must be packaged as an Android app (for example, with Capacitor), tested as an Android App Bundle (AAB), and submitted through a Google Play Console developer account. Store listing, privacy/data-safety declarations, target API requirements, signing, and review are separate steps. We can do that after the browser version is tested.
