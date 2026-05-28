# @aw-webflow/ai-workforce

## Project Overview

Custom JavaScript for a Webflow page. The code in `script.js` is published to npm as the scoped package `@aw-webflow/ai-workforce` and consumed in Webflow via the jsDelivr CDN.

## Code Style

All code must use `var` and ES5 syntax for browser compatibility. No `let`, `const`, arrow functions, template literals, or other ES6+ features — Webflow needs to run this in a wide range of browsers without a build step.

## Deployment

1. Push changes to GitHub.
2. Bump the version in `package.json`.
3. Run `npm publish --access public`.
4. jsDelivr automatically serves the new version. Update the `<script>` tag in Webflow to the new version number.

## Local Development

```
npm install
npm start
```

`npm start` runs Parcel against `script.js` for local testing.
