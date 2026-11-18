[中文](Home) | [English](Home-English)

# Time on the Water

Time on the Water is a 3D fishing game that runs in the browser: cast, wait for the bite, fight the fish, and land it. The whole project is a single index.html with three.js and the post-processing stack inlined; there is no CDN, no npm, and no backend, so it also runs by opening the file directly.

- Play (GitHub Pages): <https://daiyu3659.github.io/fish/>
- Backup (Netlify): <https://effervescent-valkyrie-652067.netlify.app>
- Repository: <https://github.com/daiyu3659/fish>
- License: AGPL-3.0. The inlined three.js, post-processing modules and FXAA shader keep their own licenses; see THIRD-PARTY-NOTICES.md in the repository.

![Time on the Water desktop start screen](https://daiyu3659.github.io/fish/docs/screenshots/02_desktop_en_start.png)

## Wiki navigation

| Page | What it covers |
| --- | --- |
| [[Gameplay and Fish]] | Full loop, casting and fighting numbers, all 15 species, dex and save rules |
| [[Controls and UI]] | Desktop and mobile controls, left/right hand, fight panel and tension bar, PiP window |
| [[Architecture and Rendering]] | Single-file layout, scene layers, water and sky shaders, post chain, fallbacks |
| [[Local Run and Deploy]] | Local server, GitHub Pages workflow, Netlify, caching and update latency |

## Three steps

1. **Cast**: hold the left mouse button or touch the screen to charge, release to cast. Longer charge means a longer cast, from 7 m to 46 m.
2. **Strike**: click the moment the float goes under (Space also works on desktop). The strike window depends on the species and can be as short as 0.6 s.
3. **Fight**: hold to reel, release to ease off, and keep the pointer in the green band of the vertical tension bar until the landing progress fills.

The top-right chips switch the rod hand, open the catch log, toggle sound, and switch between Chinese and English. Catches, merit, the fish dex, language and rod hand are stored locally in the browser.

## Repository at a glance

| Item | Notes |
| --- | --- |
| index.html | The entire game: 6,680 lines / 927,570 bytes, with three.js r160, post modules, UI and logic inlined |
| favicon.svg | Vector icon |
| README.md / README.en.md | Chinese / English readme |
| THIRD-PARTY-NOTICES.md | Third-party components, versions, licenses and copyright lines |
| LICENSE | Full AGPL-3.0 text |
| docs/screenshots/ | Chinese/English, desktop/mobile screenshots |
| .github/workflows/pages.yml | Deploys GitHub Pages on pushes to main |

## About this wiki

- Everything here follows the repository main branch (last commit 2026-11-13). Where the code and the README summary disagree, the code wins and the page says so.
- The local development folder contains stage1–6 rendering experiments (SSAO, planar reflection, auto exposure). They were **not merged**, so the wiki does not present them as shipped features; they are only mentioned in the "Local experiments not merged" section of [[Architecture and Rendering]].
- "Not provided by the repository" means the current build has no such implementation, or there is not enough evidence to confirm it.
