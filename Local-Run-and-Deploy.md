[中文](本地运行与部署) | [English](Local-Run-and-Deploy)

# Local Run and Deploy

The project is a purely static single-file page: no dependency install, no build command and no backend.

## Requirements

- A modern browser with WebGL (Chrome / Edge / Safari / Firefox from the last two years) and hardware acceleration enabled.
- Python 3 is recommended for the local static server; it ships with macOS and most Linux distributions. Node.js and npm are not required.

## Run locally

    cd fish
    python3 -m http.server 8123

Then open http://127.0.0.1:8123/index.html .

You can also double-click index.html and use file://. Differences:

- file:// works because there are no external requests, but some browsers restrict localStorage on file://, so catches and merit may not persist. Write failures are ignored silently and never surface as errors.
- The local server is closer to production and makes it easier to test from a phone on the same network.

## Directory layout

    fish/
    ├── index.html                  # The game: UI, styles, inlined three.js and all logic
    ├── favicon.svg                 # Vector icon
    ├── docs/screenshots/           # Chinese/English desktop and mobile screenshots
    ├── README.md                   # Chinese readme
    ├── README.en.md                # English readme
    ├── THIRD-PARTY-NOTICES.md      # Third-party components and licenses
    ├── LICENSE                     # AGPL-3.0
    ├── .github/workflows/pages.yml # GitHub Pages workflow
    └── .gitignore

index.html is currently 6,680 lines / 927,570 bytes, mostly inlined three.js and post-processing code. All tunable parameters live in the CONFIG object, so feel changes only touch that object.

## GitHub Pages (primary)

- URL: https://daiyu3659.github.io/fish/
- Published content: the repository root
- Triggers: push to main, or run Deploy to GitHub Pages manually from the Actions tab (workflow_dispatch)
- First-time setup: repository Settings → Pages → Source: **GitHub Actions**

Key parts of .github/workflows/pages.yml:

    on:
      push:
        branches: [main]
      workflow_dispatch:

    permissions:
      contents: read
      pages: write
      id-token: write

The steps are actions/checkout → actions/configure-pages → actions/upload-pages-artifact (path: .) → actions/deploy-pages. There is no build command and no separate output directory.

## Netlify (backup)

The README lists https://effervescent-valkyrie-652067.netlify.app as the backup (reachable on 2026-11-18). Per the README, the Netlify build command is empty and the publish directory is the repository root; you can also drag the project folder into Netlify Drop.

## Caching and update latency

This is a single-file site with no hashed asset filenames and no Service Worker, so how quickly an update appears depends entirely on HTML caching.

Headers observed on 2026-11-18:

    cache-control: max-age=600
    etag: "6af72911-e2752"
    last-modified: Fri, 13 Nov 2026 15:13:21 GMT
    content-length: 927570

This means:

- The HTML may be cached for **600 seconds (10 minutes)**. During that window the browser or CDN may keep serving the old page.
- After expiry the browser revalidates with ETag / Last-Modified and reuses the cached copy if nothing changed.
- The repository adds no version string or query parameter to index.html and has no auto-refresh mechanism.

Suggested verification order after a push:

1. Wait for the Actions deployment to succeed;
2. Allow up to 10 minutes for max-age to expire;
3. If you still see the old build, hard-refresh (macOS Cmd + Shift + R, Windows Ctrl + F5) or use a private window;
4. For self-testing, add a query parameter (e.g. ?v=timestamp) to bypass the local cache;
5. Compare with curl -sI https://daiyu3659.github.io/fish/index.html and check content-length against the repository file size to see whether the CDN has the new build.

The Netlify backup has its own caching policy and does not follow the GitHub Pages max-age; when checking "is production on the new build", verify both sites separately.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Stuck on the loading text | Check whether WebGL / hardware acceleration is disabled; startup errors are written into the loading layer |
| "WebGL unavailable" message | Enable hardware acceleration or use a current Chrome / Edge / Safari |
| Long-press opens the system menu on mobile | The canvas already blocks contextmenu and gesturestart; if it still happens, make sure the page itself is being used, not a wrapper WebView |
| Catches or merit disappear after reload | Private mode, cleared site storage, or file:// with restricted local storage |
| Nothing changes after a push | Confirm the Actions run succeeded, then follow the cache steps above |

## Relationship to this wiki

The wiki lives in a separate fish.wiki.git repository and its pages are Markdown files. Maintaining the wiki does not require touching index.html, the README or any main-branch code.

See also: [[Architecture and Rendering]], [[Controls and UI]]
