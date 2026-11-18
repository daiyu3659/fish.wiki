[中文](技术架构与渲染管线) | [English](Architecture-and-Rendering)

# Architecture and Rendering

There is no build step: index.html is the source, the styles, the game logic and the dependency all at once. three.js r160 and the post-processing modules are inlined, and the page makes no external asset requests.

## Single-file layout

| Lines (main) | Contents |
| --- | --- |
| 1–50 | head: charset, viewport, title and description, Open Graph / Twitter, JSON-LD, icons |
| 51–526 | All CSS: HUD, fight panel, float-cam, modals, mobile and English typography |
| 528–637 | body: canvas, loading layer, HUD, start screen, result and catch panels |
| 639–2225 | Inlined three.js r160 plus EffectComposer, RenderPass, UnrealBloomPass, OutputPass, ShaderPass, FXAAShader |
| 2227–2242 | Boot fallback script that writes errors into the loading layer |
| 2244–6678 | Game IIFE: CONFIG, scene, gameplay, UI, main loop |

Boot order: inline libs attach to window.__LIBS → the game reads THREE and the post modules → builds the scene → hides the loading layer after the first frame and sets window.__booted = true. Synchronous errors and unhandled rejections before the first frame are shown by window.__fatal in the loading layer, including a hint to enable hardware acceleration when WebGL is unavailable. This is the fallback for the WeChat in-app browser, so players never see a permanent "loading" screen.

## Renderer and scene basics

| Setting | Value |
| --- | --- |
| WebGLRenderer | antialias: true, powerPreference: 'high-performance' |
| Output colour space | SRGBColorSpace |
| Tone mapping | ACESFilmicToneMapping, exposure 0.82 |
| Pixel ratio | min(devicePixelRatio, 1.5); capped at 1.25 when the short viewport edge is below 820 px |
| Shadows | On, PCFSoftShadowMap; autoUpdate = false, updated manually once per frame |
| Fog | 0xc3d3d9, near 90 m, far 620 m |
| Main camera | 52° perspective, near 0.1, far 2200 |
| Float-cam camera | 20° perspective, near 0.08, far 1400 |

The shadow map is 2048×2048 with a ±26 m orthographic shadow camera, bias -0.0004, normalBias 0.03, radius 2.2. Disabling auto-update lets the main view and the float-cam share one shadow render instead of rendering twice.

## Environment and scene layers

### Sky

- A radius-900 sphere with BackSide and a custom shader: horizon-to-zenith gradient, a warm horizon band, drifting FBM clouds tinted by the sun, and a three-term sun glow.
- The shader ends with three.js tone-mapping and colour-space chunks so it matches the rest of the frame.
- The sky sphere is rendered into PMREMGenerator for PBR environment lighting. There is no HDR file and no environment image.
- Before post-processing is set up, every material's envMapIntensity is clamped to 0.6 to avoid a washed-out, overly bright look.

### Lights

| Light | Parameters |
| --- | --- |
| Directional (sun) | 0xfff2d8, intensity 2.9, direction (-0.40, 0.34, -0.85), casts shadows |
| Hemisphere | sky 0xbcd8e6 / ground 0x4c5a3c, intensity 0.62 |
| Ambient | 0xa8c0c8, intensity 0.16 |
| Rim fill | 0xa9c8d8, intensity 0.35, from behind the camera to lift the angler silhouette |

### Water

- A 900×700 plane with 280×220 segments at z = -120, using a custom ShaderMaterial.
- The vertex shader sums four sine waves. The CPU-side waveHeight() uses exactly the same formula so the float, line and jumping fish sit on the surface.
- The fragment shader derives slope from three scrolling FBM layers plus screen-space derivatives and a very-low-frequency sine to break up regularity. There are no normal maps.
- Shading: shallow-to-deep colour blend, Schlick Fresnel (water colour at normal incidence, sky colour at grazing angles), analytic sky reflection, sun specular plus fine glints, green transmission near the bank.
- Shore foam uses distance to the shoreline, a lapping cycle and noise for a soft edge, fading out between 55 m and 125 m to hide far-mesh aliasing.
- A separate "shore wash" film and foam layer follows the sand; the water shader is not modified.
- The shader ends with fog, tone mapping and colour space like the rest of the scene.

### Terrain and props

- shoreZ(x) / farShoreZ(x) define the banks analytically; terrainHeight(x, z) combines smooth steps and noise, with water at height 0.
- Terrain, trees, reeds, rocks, the angler, the float and the line are all generated in code. There are no external models, textures or base64 assets.
- Splashes, ripples, dust, jumping fish and birds are procedural geometry or Points:
  - 150 dust points, with a radial-gradient sprite painted to a canvas at runtime;
  - at most 6 jumping fish via InstancedMesh, purely ambient and unrelated to bites or species;
  - at most 24 birds across three InstancedMesh sharing geometry;
  - splashes and ripples reuse fixed particle pools with existing materials.
- Audio is synthesized with Web Audio: master gain 0.55, a pre-generated 2 s white-noise buffer, and oscillators plus filtered noise for cast, bite, reel, snap and success cues.

## Post-processing chain

| Order | Pass | Parameters |
| --- | --- | --- |
| 1 | RenderPass | Scene and main camera |
| 2 | UnrealBloomPass | strength 0.30, radius 0.55, threshold 0.92 |
| 3 | OutputPass | Applies the renderer's ACES tone mapping and sRGB output |
| 4 | FXAA | Resolution uniform tracks the pixel ratio |
| 5 | GradeShader | Saturation 1.08, contrast 1.04, vignette 0.42, grain 0.028 |

GradeShader is a custom ShaderPass: saturation blend and a slight contrast stretch, then a distance-from-centre vignette, then time-varying fine grain.

Per-frame render order:

1. Set shadowMap.needsUpdate;
2. Render through the composer when present, otherwise renderer.render(scene, camera);
3. When the float-cam is visible, render the same scene with pipCam into an offscreen buffer and composite a rounded quad in screen space;
4. Hide the loading layer after the first frame.

The float-cam corners are not CSS clipping. The offscreen buffer is scaled by the pixel ratio, the quad is placed in NDC to match the DOM border rectangle, and the shader cuts the corners with an SDF so the border and glow stay inside the rounding.

## Layer toggles and fallbacks

The repository **has no runtime quality menu** and exposes no quality configuration. These are the real enable conditions and degradation paths in code.

| Layer | Enable condition / switch | When unavailable |
| --- | --- | --- |
| Whole post chain | renderer.capabilities.isWebGL2 is true, all six post modules exist, and new EffectComposer() does not throw | composer = null; renders directly with renderer.render(scene, camera), no Bloom / FXAA / grading |
| Bloom | Added once the chain is built | Disappears with the whole chain |
| FXAA | Same; resolution recomputed as 1 / (width × pixel ratio) on resize | Same |
| Vignette and grain | Same; GradeShader is the last pass | Same |
| Pixel-ratio cap | At startup, 1.25 when min(viewport width, viewport height) < 820, otherwise 1.5 | No lower tier; no dynamic resolution |
| Shadows | renderer.shadowMap.enabled = true, manual update each frame | Scene still renders, but without cast shadows |
| Float-cam | Only in FLY / WAITING / BITE / FIGHT | No offscreen render while hidden; DOM frame fades out |
| Advanced effects | This version only has the passes above; no SSAO, planar reflection, auto exposure, volumetric fog or light shafts | These effects do not exist here; they are not switched off |

Notes:

- WebGL1 runtimes (some Android X5, older iOS) are kept out of the post chain by CAN_POST; a failed EffectComposer construction (no half-float render target) also falls back to direct rendering.
- The post chain only syncs size and FXAA resolution on resize; the pixel ratio itself is not recomputed at runtime.
- To disable a single layer you must edit code (for example, not adding that pass to the composer). That is a modification, not an existing feature.

## State machine and main modules

States: IDLE → CHARGING → FLY → WAITING → BITE → FIGHT → LANDING → RESULT → RETRIEVE → IDLE. A lost fish skips the record and goes straight to RETRIEVE.

| Module | Location | Responsibility |
| --- | --- | --- |
| CONFIG | Top of the game script | World, cast, bite, fight, float-cam and all 15 species parameters |
| Sound | Utilities | Web Audio cues; on mutes |
| G | Game state | Mode, charge, cast direction, bite timer, fight data, catches, dex, keys |
| Cast flow | beginCharge / releaseCharge | Charge, direction spread, flight time and arc |
| System updates | updateFight / updateCamera / updatePipCamera | Tension, progress, cameras, float-cam follow |
| UI | updateUI, catch panel, i18n | HUD, result, dex and static copy |
| Save | saveProgress / loadProgress | Validated localStorage read/write |

## Saves and i18n

- lakeside.save.v1 stores merit, language, dex and the latest 120 catches.
- lakeside.hand stores the rod hand separately.
- Reads are validated field by field: non-objects become an empty save; catches with a missing name or invalid weight are dropped; unknown species or non-positive numbers in the dex are dropped; older saves without a dex rebuild it from catches.
- Write failures (private mode, quota, storage disabled) are ignored silently and do not affect play.
- Language uses LANG, T(zh, en), spName() and spTip(); applyLang() refreshes static copy, document.title and body.lang-en. First visit uses navigator.languages, with en-prefixed going English.

## Developer hooks

Debug objects are attached at the end of the file for console inspection; they do not affect normal play:

- window.__game: G, CONFIG, camera, showResult, hookFish, landFish, reelIn, saveProgress, and more;
- window.__forceSpecies / window.__forceWeight: force the next species or weight;
- window.__spawnBirds(), window.__spawnJump(), window.__birdInfo(), window.__jumpInfo();
- window.__pipInfo(): float-cam camera, float projection and DOM rectangle.

These are debug hooks, not a stable public API.

## Local experiments not merged

The local development folder contains rendering snapshots (stage1–6): GPU material baking, planar water reflection, half-resolution SSAO with volumetric fog, auto exposure and dynamic resolution, dusk grading, and contact shadows. They exist only in local experiment files and were **not merged into main**, so they are not shipped capabilities and have no wiki instructions.

See also: [[Controls and UI]], [[Local Run and Deploy]]
