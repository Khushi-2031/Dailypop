# Daily Edition – app prototype

A clickable prototype of the Daily Edition teen news app. It is a static website: one HTML page plus an icon and a manifest. There is no server, database or build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (stories, games, leagues, map, settings) |
| `favicon.svg` | App icon for the browser tab and the phone home screen |
| `manifest.webmanifest` | Lets phones "Add to Home Screen" so it opens like an app |
| `vercel.json` | Optional settings for Vercel |

## Deploy in 2 minutes (pick one)

**Vercel (drag and drop)**
1. Go to vercel.com and sign in.
2. Add New → Project → drag this whole folder onto the page (or import it from a GitHub repo).
3. Framework preset: **Other**. No build command. Output directory: leave empty.
4. Deploy. You get a link like `daily-edition.vercel.app`.

**Netlify Drop**
1. Go to app.netlify.com/drop.
2. Drag this folder onto the page. You get a live link straight away.

**GitHub Pages**
1. Create a new repo and upload these files to it.
2. Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
3. The site appears at `https://<username>.github.io/<repo>/` within a minute or two.

## Good to know
- Progress, streaks and settings are saved in each viewer's own browser (local storage). Nothing is sent anywhere, and each phone starts fresh.
- Other schools, classmates, poll results and earlier history are sample data, labelled in the app.
- The parent-consent email and Teen reporter submissions are not actually sent in this prototype.
- To reset the demo on a device: Me → Reset app.
- Fonts load from Google Fonts; everything else is inside `index.html`.
