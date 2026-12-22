# Basepath DocSend

A standalone static document portal that uses Dropbox file requests and shared folder links. No backend, model deployment, or API credentials are required.

## Preview
Extract this ZIP and open index.html in a web browser.

## Configure Dropbox
1. Create a file request in Dropbox (https://www.dropbox.com/requests) and copy its link.
2. Copy an appropriate shared folder link from Dropbox.
3. Open Dropbox settings in DocSend, paste the links and save.

The page opens Dropbox in a new tab. Files are not uploaded through the page itself. Dropbox enforces its own access permissions. Browser settings are local to the current device. For a preconfigured deployment, edit the defaults object in index.html with links explicitly approved for all visitors. Do not put API tokens or confidential links in static source files.

## Add to your existing Azure Static Web App
Copy index.html into a new docsend directory within the folder your existing site's build publishes, so the published output contains docsend/index.html. For a framework-based app, place it in the public/static assets directory that is copied to the build output. Ensure any existing route fallback does not intercept the file. Redeploy using your existing workflow and open /docsend/index.html. Add a navigation link from your main Basepath if desired.

## Standalone Azure hosting
Use the extracted folder as the source of a new static web app. The index.html file is the entry point; no frontend build step is needed.

## Files
- index.html: complete responsive HTML, CSS and JavaScript.
- README.md: these instructions.

This is the Basepath DocSend landing page prototype; no live Dropbox destinations have been supplied.
