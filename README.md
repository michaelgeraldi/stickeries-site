# Stickeries website

Support page and privacy policy for the Stickeries iPhone app. Plain HTML and CSS, with no build step.

- `index.html`: support page (App Store Connect's Support URL)
- `privacy.html`: privacy policy (App Store Connect's Privacy Policy URL)

Preview with `python3 -m http.server` in this folder, then open http://localhost:8000.

To publish on GitHub Pages, push to a repository, then in Settings › Pages deploy from the `main` branch, `/ (root)` folder.

When the app's data handling changes, update `privacy.html`, its effective date, and the app's own Privacy screen.
