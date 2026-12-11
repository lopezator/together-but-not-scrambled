<p align="center">
  <img src="icon.png" alt="together-but-not-scrambled icon" width="350" height="350">
</p>

# Together, but not scrambled

Puts an end to alphabetical order bias in your stand-up queue.

Shuffle your Assignee list once per day so the same person isn't stuck starting or ending the meeting every single day. The order is seeded by the browser's current local date, so it stays stable throughout the day and resets the next day.

**Fairness, powered by chaos.**

## Browser packages

This repository includes a dedicated extension package for each browser:

- `chrome/` — Chrome and Chromium-based browsers
- `firefox/` — Firefox

## Chrome

1. Open `chrome://extensions`
2. Enable "Developer mode"
3. Click "Load unpacked"
4. Select the `chrome/` folder

## Firefox

1. Open `about:debugging#/runtime/this-firefox`
2. Click "Load Temporary Add-on..."
3. Select `firefox/manifest.json`

Temporary add-ons are removed when Firefox closes. A permanent installation requires a Mozilla-signed add-on.

## Notes

The extension targets GitHub Project boards at:

- `https://github.com/orgs/*/projects/*`
- `https://github.com/users/*/projects/*`

The logic is identical in both browser bundles so the behavior stays consistent across Chrome and Firefox.
