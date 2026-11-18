[中文](操作与界面) | [English](Controls-and-UI)

# Controls and UI

Desktop and mobile share one interface with different inputs. The left/right hand setting only mirrors the tension bar inside the fight panel; it does not move the panel itself.

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Cast | Hold left mouse button, release | Long-press the screen, release |
| Strike | Click when the float dips, or press Space | Tap when the float dips |
| Fight | Hold to reel, release to ease | Hold to reel, release to ease |
| Retrieve | Click, Space or R while waiting | Tap while waiting |
| Camera | Drag to orbit; WASD or arrow keys for fine adjustment | One-finger drag to orbit |
| Rod hand | "Right / Left" chip in the top bar | Same |
| Catch log / dex | "Catch N" chip | Same |
| Sound | "Sound on / off" chip | Same |
| Language | "EN / 中" chip | Same |

Keyboard details: Space charges and casts when idle, works as "hold to reel" during a fight and as "strike" during a bite. R only works while waiting or biting. Dragging is clamped to 0.04–1.15 rad of pitch so the camera cannot go underground or over the top.

## Rod hand

- Default is right hand. The button shows the current hand; switching writes lakeside.hand to localStorage and persists across reloads.
- **Desktop**: the fight panel is always pinned to the right. layoutFightPanel() computes its position from the viewport and avoids the float-cam window, independent of hand. The hand setting only adds a hand-left class that flips .fightBody with flex-direction: row-reverse, moving the tension bar from the left edge of the panel to the right edge.
- **Mobile**: below 760 px the panel uses 12 px side margins, sits 74 px above the bottom and is nearly full width. Switching hand still only mirrors the bar.
- The layout is recalculated in the same frame as the switch, without waiting for the next fight.
- Narrow-window fallback: if the panel does not fit on the right and cannot avoid the float-cam, it tries lifting above the window, shifting sideways, then the bottom-left; if none fit it returns to the right and is clamped inside the top-bar safe area.

![Mobile fight layout](https://daiyu3659.github.io/fish/docs/screenshots/13_mobile_en_fight.png)

## HUD layout

| Element | Position and behaviour |
| --- | --- |
| Top bar | 22 px from the top and sides (safe-area aware); brand on the left, four pill chips on the right: hand, catch count, sound, language |
| Merit badge | Top right, 64 px below the top bar; the number pulses after a release |
| Hint pill | Bottom centre; turns gold for danger states, briefly locks the message, then restores |
| Power bar | 92 px above the hint, width min(340px, 54vw); fill goes green to yellow to red with "power N%" underneath |
| Fight panel | Desktop: right side, 100 px from the bottom, width min(300px, 74vw); mobile: full width, 74 px from the bottom; only visible during a fight |
| Float-cam | Bottom-left on desktop, top-left on mobile; fixed position, does not follow hand or mode |

## Fight panel

Three parts, top to bottom and left to right:

1. **Header line**: always at the top, never crowded by the bar or the readouts. Text follows the state, e.g. "hold to reel, release to ease, keep the pointer in green", "almost at the top — release now", "line is slack, reel in", "the fish is surging — let the pointer fall". A forced surge switches to one of two more urgent messages.
2. **Vertical tension bar**: 34×162 px on desktop, 30×132 px on mobile. From bottom to top: yellow 15%, green 60%, red 25%. "Snap" is labelled at the top and "throw hook" at the bottom. The pointer is a 3 px white line placed at the current tension percentage. The active band highlights, and the pointer shakes above 92%.
3. **Readouts**:
   - landing progress bar and percentage;
   - line tension percentage (orange in red, teal in yellow, gold in green);
   - fish-to-bank distance in metres, — m before a cast;
   - reel status: "reeling" while held in green, "ready" when released, "ease off N s" countdown in yellow, "tension too high" in red.

The panel appears when a fight starts; hand switches and viewport changes recompute the avoidance layout.

## Float-cam window

- A separate camera (20° FOV) looks at the float from behind and above, renders to an offscreen buffer, and is composited as a screen-space quad. The shader cuts rounded corners with an SDF; the DOM only draws the gold border, label and status text.
- Desktop size is 24% of the viewport width, clamped to 260–340 px, height 0.66× width, bottom-left, 118 px above the bottom.
- Below 760 px wide it becomes 42% of the viewport width, clamped to 150–200 px, top-left.
- Visible only during cast entry, wait, bite and fight. Status text is "splash", "watching", "bite", "fighting"; during a bite the border turns orange and an exclamation mark appears.

## Modals and panels

- **Start screen**: title, one-line subtitle, four how-to items (cast / strike / fight / camera) and a "start fishing" button.
- **Result panel**: species name and Latin name, procedural fish silhouette, length / weight / time cells, species tip; an extra line for a new species or new record; buttons "keep" and "release +N merit"; on a lost fish the release button is hidden and the primary button becomes "cast again".
- **Catch panel**: "Catch" and "Dex" tabs; catches newest first, dex in three columns; scrollable, closes via the backdrop or the close button.

## Language and sound

- First visit follows the browser language: en-prefixed goes English, everything else Chinese. After that the saved choice wins.
- Switching language refreshes all static copy, fish names and tips, and adds lang-en to body to tighten letter spacing in the top bar and dex.
- All audio is synthesized live with Web Audio (oscillators and white noise); there are no audio files. The sound toggle affects the current session only — **the repository does not persist it**.

## Known discrepancies

- The README's mobile section already notes that the mobile how-to copy still says "hold the mouse" and "WASD / arrow keys", which does not match touch controls; desktop and mobile share the same copy.
- A CSS comment in index.html says "right hand by default (bar on the left edge), mirrored to the right for the left hand". That is stale: the real behaviour is a right-pinned panel with only the bar mirrored, per layoutFightPanel() in JS.
- There is no runtime quality menu; the only UI toggles are hand, catch log, sound and language.

See also: [[Gameplay and Fish]], [[Architecture and Rendering]]
