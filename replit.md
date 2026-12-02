# Running and publishing

This is a static HTML redirect page. `index.html` sends visitors to
`https://www.google.com#` followed by their incoming URL fragment.
No packages, secrets, or external services are required.

Use the **Preview site** workflow to copy `index.html` to `dist/` and serve
that directory on port 5000 with Python's development HTTP server.

Publishing uses Static hosting. Its build command copies only `index.html`
to `dist/`, and only that directory is published. Click **Publish** in Replit
to make it live. The Python preview server is not used in production.

Google may refuse to display inside the embedded preview after the redirect;
open the preview in a separate browser tab to use the redirect normally.
