# Shelf Life website

Static files, no build step. Put this folder on any web host.

- index.html: landing page with Open, Install and Download buttons
- app.html: the app (installable, works offline after first visit)
- shelf-life.html: single-file copy people can download and open from disk
- manifest.webmanifest, sw.js, icon files: what lets phones and computers install it
- shot-desktop.png, shot-phone.png: screenshots used on the landing page

## Publish on GitHub Pages (free)
1. On github.com, create a new public repository, e.g. `shelf-life`.
2. Click "uploading an existing file" and drag in everything in this folder (not the folder itself). Commit.
3. Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After about a minute your site is at `https://<your-username>.github.io/shelf-life/`.

## Or Netlify (free)
Sign in at app.netlify.com, go to Sites, and drag this folder onto "Deploy manually". You get a `*.netlify.app` address you can rename.

## Updating
Replace the files and upload again. Installed copies pick up the new version the next time they open online.

Installing on phones needs HTTPS, which both hosts give you automatically.
Data is saved in each visitor's own browser. Nothing is sent to a server.
