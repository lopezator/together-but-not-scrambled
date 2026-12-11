<p align="center">
  <img src="icon.png" alt="together-but-not-scrambled icon" width="350" height="350">
</p>

# Together, but not scrambled

Puts an end to alphabetical order bias in your stand-up queue.

Shuffle your Assignee list once per day so the same person isn't stuck starting or ending the meeting every single day. The order is seeded by the browser's current local date, so it stays stable throughout the day and resets the next day.

**Fairness, powered by chaos.**

## Browser packages

This repository includes extension bundles for Chrome/Chromium and Firefox. Safari can use the Chrome bundle after conversion with Apple's Safari Web Extension Converter.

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

## Safari

Safari uses Apple's app-based Web Extension format. On a Mac with Xcode and its command-line tools installed, convert the Chrome bundle:

```sh
xcrun safari-web-extension-converter chrome --project-location ./safari-project
```

Open the generated Xcode project, run its app target, then enable the extension in Safari's Settings under Extensions. To distribute it to others, package and sign the containing app using Apple's distribution process.

## Notes

The extension targets GitHub Project boards at:

- `https://github.com/orgs/*/projects/*`
- `https://github.com/users/*/projects/*`

The extension only uses content-script DOM APIs, so it does not depend on browser-specific extension APIs. Its browser-side code is the same in both checked-in bundles; Safari conversion starts from the Chrome bundle.
