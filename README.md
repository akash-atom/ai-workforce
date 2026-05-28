# @aw-webflow/ai-workforce

Custom JavaScript for the AI Workforce Webflow page.

## Usage via jsDelivr CDN

Add this `<script>` tag to the Webflow page (Site Settings → Custom Code, or page-level Custom Code):

```html
<script src="https://cdn.jsdelivr.net/npm/@aw-webflow/ai-workforce@1.0.0/script.min.js"></script>
```

Replace `1.0.0` with the latest published version.

## Deployment Workflow

1. Push changes to GitHub.
2. Bump the `version` in `package.json`.
3. Run `npm publish --access public`.
4. Update the version number in the Webflow `<script>` tag.

## Local Development

```
npm install
npm start
```

`npm start` runs Parcel against `script.js`.
