# AS Adventurer Overlay — OBS Browser Source Interface Spec

> **Source analyzed (read-only):** [darvids0n/angelssword-adventurers-overlay](https://github.com/darvids0n/angelssword-adventurers-overlay) @ `1d312a4`  
> **Clone location used:** `/tmp/angelssword-adventurers-overlay`  
> **Purpose:** Contract for what the OBS browser source consumes, so the creator pipeline can export compatible assets and integrations.

---

## 1. Architecture overview

```
┌─────────────────────┐     UDP (face tracking)      ┌──────────────────────────┐
│ iPhone / Webcam     │ ───────────────────────────► │ Node server (server.js) │
│ VTS / iFacial / MP  │                              │ Express + WebSocket     │
└─────────────────────┘                              │ + UDP sockets           │
                                                     └────────────┬─────────────┘
                                                                  │
                    ┌─────────────────────────────────────────────┼────────────────────────┐
                    │                                             │                        │
                    ▼                                             ▼                        ▼
         ┌──────────────────┐                          ┌──────────────────┐     static files
         │ Control Panel    │  WS ?type=control        │ OBS Overlay      │     /assets/...
         │ index.html       │ ◄──────────────────────► │ overlay.html     │ ◄──────────────
         │ control.js       │  HTTP /api/*             │ overlay.js/css   │
         │                  │                          │ WS ?type=overlay │
         │ • mic / typing   │                          │                  │
         │ • thresholds     │                          │ Renders only     │
         │ • emote buttons  │                          │ character layers │
         │ • model select   │                          └──────────────────┘
         │ • webcam MP      │
         └──────────────────┘
```

| Role | Entry | Responsibility |
|:-----|:------|:---------------|
| **OBS Browser Source** | `http://localhost:3000/overlay.html` | Load assets, connect WS as `overlay`, swap expression/emote layers. Transparent bg. No mic, no tracking UI. |
| **Control Panel** | `http://localhost:3000/` (`index.html`) | Connect trackers, mic/typing, thresholds, emotes, model switch, manual state override. Must stay open for mic. |
| **Server** | `server.js` | Static files, asset scan APIs, UDP ingest → expression detection → WS broadcast, emote/model HTTP APIs. |

**Critical split:** OBS cannot use `getUserMedia`. Mic and typing are detected in the control panel and forwarded as `{type:'speaking'}`. Face tracking from VTS/iFacial is server-side UDP; webcam MediaPipe runs in the control panel and is sent as `{type:'webcam_tracking'}`.

---

## 2. Exact files involved in OBS rendering

| File | Role |
|:-----|:-----|
| `public/overlay.html` | OBS entry HTML — layer DOM + debug panel |
| `public/overlay.js` | All client logic for expressions, emotes, WS, asset load |
| `public/overlay.css` | Transparent bg, layer opacity, blur-pop / crossfade |
| `public/assets/**` | Character media (scanned by server, URLs returned to overlay) |
| `server.js` | `/api/assets`, model/emote APIs, WS hub, expression detection |

**Not needed by OBS (control-panel only):** `index.html`, `control.js`, `control.css`, MediaPipe webcam code, mic analyser, threshold UI, emote button grid (triggers go through HTTP → WS to overlay).

---

## 3. How to run locally

From the overlay repo:

```bash
npm install
npm start          # node server.js
# optional: PORT=8080 npm start
npm run placeholders   # node generate-placeholders.js
```

| URL | Purpose |
|:----|:--------|
| `http://localhost:3000` | Control panel |
| `http://localhost:3000/overlay.html` | OBS browser source |
| `http://localhost:3000/overlay.html?debug=1` | Overlay + debug HUD |

**Ports**

| Port | Protocol | Purpose |
|:-----|:---------|:--------|
| **3000** (preferred; tries 3000–3009; override `PORT=`) | HTTP + WebSocket | App server; bind `127.0.0.1` |
| **21412** | UDP | VTube Studio send / also listen |
| **11125** | UDP | VTube Studio receive |
| **49983** | UDP | iFacialMocap |

`package.json`: `"name": "as-adventurer"`, `"version": "0.1.0"`, deps `express`, `ws`, Node `>=18`.

---

## 4. OBS visual / DOM contract

### HTML structure (`overlay.html`)

```html
<div id="overlay-container">
  <div class="asset-layer" id="layer-neutral_idle"></div>
  <div class="asset-layer" id="layer-neutral_speaking"></div>
  <div class="asset-layer" id="layer-happy_idle"></div>
  <div class="asset-layer" id="layer-happy_speaking"></div>
  <div class="asset-layer" id="layer-sad_idle"></div>
  <div class="asset-layer" id="layer-sad_speaking"></div>
  <div class="asset-layer" id="layer-surprised_idle"></div>
  <div class="asset-layer" id="layer-surprised_speaking"></div>
  <div class="asset-layer" id="layer-typing"></div>
  <div class="asset-layer" id="layer-eyes_closed"></div>
  <div class="asset-layer" id="layer-emote"></div>
</div>
<div id="debug-panel">...</div>
```

### CSS expectations

- `html, body`: `background: transparent`; full viewport; `overflow: hidden`
- Layers: absolutely stacked, bottom-centered flex; default `opacity: 0`; `.active` → `opacity: 1`
- Media: `img`/`video` → `height: 100%`, `width: auto` (character scales to OBS source height)
- Emote layer when active: `z-index: 10`
- Default transition: **blur-pop** (`animation: swap-effect`) — OBS-safe (avoids double-character ghosting)
- Optional: `#overlay-container.crossfade-mode` — opacity crossfade (warned as ghosting on transparent OBS)

### Media element rules (overlay.js)

| Format | Element | Loop (expression) | Loop (emote one-shot) |
|:-------|:--------|:------------------|:----------------------|
| `.webm`, `.mp4` | `<video muted playsInline autoplay preload=auto>` | yes | no (listen `ended`) |
| `.webp`, `.gif`, `.png` | `<img loading=eager>` | n/a | GIF one-shot cleared after `emote.duration \|\| 3000` ms |

Hidden expression videos are **paused** to save CPU; re-`play()` when layer activates.

### Query params (OBS URL)

| Param | Effect |
|:------|:-------|
| `?debug=1` | Show `#debug-panel` (state key, expression, voice) |
| `?eyes_delay=<ms>` | Override eyes-closed hold delay (default 1500) |

WebSocket URL is always `ws://${location.host}?type=overlay` (port follows whatever HTTP port the page was loaded from).

---

## 5. HTTP endpoints the overlay hits

| Method | Path | Used by overlay? | Response |
|:-------|:-----|:-----------------|:---------|
| `GET` | `/api/assets` | **Yes** (init) | `{ "<state>": "/assets/<file>", ... }` |
| `GET` | `/api/assets?model=<name>` | **Yes** (model switch) | same, scoped to model folder |
| — | `/assets/...` static | **Yes** (media URLs) | files |
| `GET` | `/api/models` | Control only | `{ models:[{name,assetCount}], active }` |
| `POST` | `/api/models/select` | Control → broadcasts WS | `{ success, active }` |
| `GET` | `/api/emotes` | Control only | emote descriptor array |
| `POST` | `/api/emote/trigger` | Control → WS broadcast | `{ success, emote }` |
| `POST` | `/api/emote/release` | Control → WS | `{ success }` |
| `POST` | `/api/emote/sub` | Control → WS | `{ success, sub }` |
| `POST` | `/api/connect-vts` | Control only | VTS UDP handshake |
| `POST` | `/api/connect-ifacial` | Control only | iFacial handshake |
| `POST` | `/api/thresholds` | Control only | server-side detection tunables |

Overlay **does not** call emote/model HTTP APIs directly; it reacts to WebSocket messages produced by those APIs / the control panel.

---

## 6. Full WebSocket message schema

### Connection

- Overlay: `ws://localhost:<PORT>/?type=overlay`
- Control: `ws://localhost:<PORT>/?type=control`
- Max 50 clients; origin must be localhost (or empty); rate limit 120 msg/s/client; heartbeat ping 30s
- Server forwards from control → overlays for: `expression`, `speaking`, `config`, `emote`, `state_override`
- UDP/webcam detection broadcasts via `broadcastAll` (both client types get `expression`)
- Emote HTTP APIs use `broadcastAll`

---

### Inbound to overlay (server → overlay)

#### `expression` — face tracking result

```json
{
  "type": "expression",
  "expression": "neutral",
  "confidence": 100,
  "smile": 12.5,
  "frown": 3.0,
  "surprised": 5.0,
  "eyesClosed": 10.0,
  "source": "vtube_studio"
}
```

| Field | Type | Notes |
|:------|:-----|:------|
| `expression` | string | `neutral` \| `happy` \| `sad` \| `surprised` \| `eyes_closed` |
| `confidence` | number | Score of winning expression (or 100 for neutral) |
| `smile` / `frown` / `surprised` / `eyesClosed` | number | 0–100 composite scores |
| `source` | string | `vtube_studio` \| `ifacialmocap` \| `webcam` |

**Overlay behavior:** Ignored entirely while `stateOverride` is set. For `eyes_closed`, client waits `eyesClosedDelayMs` (default 1500) before committing; other expressions clear that timer and apply immediately.

**Server hysteresis (before broadcast):** ~30 fps throttle; enter hold `HYSTERESIS_MS` (default 300); exit to neutral uses `EXIT_HYSTERESIS_MS` (150); exit bias `EXIT_BIAS` (0.4). Priority: eyes_closed > surprised > happy > sad > neutral.

---

#### `speaking` — mic + typing (from control panel)

```json
{
  "type": "speaking",
  "speaking": true,
  "typing": false
}
```

Sent only on **change** of speaking/typing flags. Overlay sets `isSpeaking` / `isTyping` and may swap Type-2 emote idle↔speaking assets if both exist.

---

#### `config` — runtime tunables

```json
{
  "type": "config",
  "eyesClosedDelayMs": 1500,
  "sfxVolume": 1,
  "swapDuration": 200,
  "crossfadeMode": false
}
```

| Field | Applied by overlay? | Effect |
|:------|:--------------------|:-------|
| `eyesClosedDelayMs` | Yes | Eyes-closed confirm delay |
| `sfxVolume` | Yes | 0–1; updates looping Web Audio gains |
| `swapDuration` | Yes | Sets `--swap-duration` CSS var + JS timing |
| `crossfadeMode` | Yes | Toggles `.crossfade-mode` on container |
| `micThreshold` | **No** (sent by control; ignored by overlay) | Mic is control-side only |

---

#### `model_change`

```json
{ "type": "model_change", "model": "MyCharacter" }
```

Overlay: `clearLayers()` → `GET /api/assets?model=...` → rebuild media in layers → `updateDisplay()`.

---

#### `state_override` — manual force from control

```json
{ "type": "state_override", "override": "happy" }
```

| `override` | Effect |
|:-----------|:-------|
| `null` | Auto (camera) |
| `typing` | Force typing; expression → neutral |
| `eyes_closed` | Force eyes closed |
| `neutral` / `happy` / `sad` / `surprised` | Force that expression; clear typing |

While override is non-null, inbound `expression` messages are ignored.

---

#### `emote`

**Trigger (Type 1 or 2):**

```json
{
  "type": "emote",
  "action": "trigger",
  "name": "sword_draw",
  "emote": {
    "name": "sword_draw",
    "emoteType": 2,
    "files": {
      "intro": "/assets/MyChar/emotes/sword_draw/intro.webm",
      "idle": "/assets/MyChar/emotes/sword_draw/idle.webm",
      "speaking": "/assets/MyChar/emotes/sword_draw/speaking.webm",
      "outro": "/assets/MyChar/emotes/sword_draw/outro.webm",
      "intro_variants": [".../intro.webm", ".../intro2.webm"],
      "intro_sound": "/assets/.../intro_sound.mp3",
      "intro_sound_variants": ["..."],
      "outro_sound": "...",
      "animation": "...",
      "animation_sound": "..."
    },
    "subs": [ /* nested sub descriptors */ ]
  }
}
```

**Release:**

```json
{ "type": "emote", "action": "release" }
```

**Sub-animation:**

```json
{
  "type": "emote",
  "action": "sub",
  "sub": {
    "name": "ignition",
    "files": {
      "animation": "...",
      "animation_variants": ["..."],
      "idle": "...",
      "speaking": "...",
      "outro": "...",
      "sound": "...",
      "sound_variants": ["..."],
      "idle_sound": "...",
      "outro_sound": "..."
    },
    "subs": []
  },
  "parentEmote": "sword_draw"
}
```

---

### Outbound from overlay

**None.** Overlay is receive-only (plus HTTP GET for assets). All control traffic originates from the control panel or HTTP APIs.

### Control → server (not overlay, but affects display)

```json
{ "type": "webcam_tracking", "blendShapes": { "EyeBlinkLeft": 12.0, "...": "..." } }
```

Server runs `detectExpression` and broadcasts `expression` with `source: "webcam"`.

---

## 7. Asset contract (CRITICAL — exact filename patterns)

### Location layout

```
public/assets/                          ← "Default" model if files live here
  neutral_idle.webm
  ...
  emotes/
    wave/animation.webm
  MyCharacter/                          ← named model (folder name = model name)
    neutral_idle.webm
    ...
    emotes/
      sword_draw/
        intro.webm
        idle.webm
        speaking.webm
        outro.webm
        intro_sound.mp3
        intro2.webm                     ← variants
        subs/
          ignition/
            intro.webm | animation.webm
            idle.webm
            idle_sound.mp3
            speaking.webm | idle_speaking.webm
            outro.webm
            subs/
              slash/
                animation.webm
                sound.mp3
```

Model name `"Default"` maps to `public/assets/` root. Other names map to `public/assets/<basename>/` (path traversal blocked via `path.basename`).

### Expression state files — **exact basenames** (case-sensitive)

Server `STATE_NAMES` / overlay layer IDs:

| Required basename | Role |
|:------------------|:-----|
| `neutral_idle` | Default resting — **only truly required** |
| `neutral_speaking` | Talking, neutral face |
| `happy_idle` | Smiling idle |
| `happy_speaking` | Smiling + talking |
| `sad_idle` | Frowning idle |
| `sad_speaking` | Frowning + talking |
| `surprised_idle` | Surprised idle |
| `surprised_speaking` | Surprised + talking |
| `typing` | Keyboard activity (no `_idle`/`_speaking` suffix) |
| `eyes_closed` | Eyes shut (no speaking variant) |

### Extension priority (first match wins)

```
.webm → .webp → .gif → .png → .mp4
```

Sound extensions: `.mp3` → `.wav` → `.ogg` → `.m4a`

**Exact pattern:** `{state}{ext}` e.g. `neutral_idle.webm`  
**Not matched:** `Neutral_Idle.webm`, `character_neutral_idle.webm`, `neutral-idle.webm`, `Neutral Idle.webm`

### Emote file basenames

| Basename | Meaning |
|:---------|:--------|
| `animation` | Type 1 one-shot (presence of this → `emoteType: 1`) |
| `intro` | Type 2 intro (played once) |
| `idle` | Type 2 held loop (presence without `animation` → `emoteType: 2`) |
| `speaking` | Type 2 / sub loop while mic speaking |
| `outro` | Release / unwind animation |
| `intro_sound`, `outro_sound`, `animation_sound` | SFX |
| `idle_sound` | Looping SFX (subs; Web Audio crossfade loop) |
| `sound` | Sub intro/one-shot SFX alias |

**Variants:** `intro`, `intro2`, `intro3`, … up to 20 (same for `outro`, `animation`).  
**Sound variants:** both `intro_sound2` and `intro2_sound` accepted.

**Sub speaking alias:** `speaking` **or** `idle_speaking`.  
**Sub animation alias:** `animation` **or** `intro`.

Emote folder name = emote `name` (displayed/triggered by that string). Nested under `emotes/<name>/subs/<subName>/...` (max depth 5).

### Fallback behavior (code reality vs README)

- README claims graceful fallback if a state is missing.
- **Typing:** overlay checks `assets['typing']` before using typing state.
- **Expressions:** overlay builds key `{expression}_{idle|speaking}` and activates that layer **even if empty** (no automatic fallback to `neutral_idle` in `updateDisplay`). Missing assets → blank layer until another state with media wins.
- Emote Type 1 without `files.animation` → immediately cleared.
- Emote Type 2 without intro → goes straight to idle/animation loop.

---

## 8. Expression / emote state machine (as overlay implements)

### Expression display priority (`updateDisplay`)

```
IF emoteState !== 'inactive':
  hide expression layers once #layer-emote has .active
  RETURN

effectiveExpression = stateOverride (if set, except typing) ELSE currentExpression
effectiveTyping     = override==='typing' OR (no override AND isTyping)

IF effectiveExpression === 'eyes_closed' → stateKey = 'eyes_closed'
ELSE IF effectiveTyping AND NOT isSpeaking AND assets.typing → 'typing'
ELSE → `${effectiveExpression}_${isSpeaking ? 'speaking' : 'idle'}`
```

**Priority summary:** Emote ≫ eyes_closed ≫ (typing only if not speaking) ≫ expression×speaking.

### Eyes closed

1. Server may emit `expression: 'eyes_closed'` when blink score > threshold.
2. Overlay starts timer; only after `eyesClosedDelayMs` commits `currentExpression = 'eyes_closed'`.
3. Any non-eyes_closed expression resets timer.

### Emote Type 1 (one-shot)

`inactive` → `active` (play `animation` + optional `animation_sound`) → on `ended` / timeout → `inactive`.

### Emote Type 2 (held)

```
inactive → [intro?] → active (idle loop, or speaking loop if mic on)
                    → outro (unwind sub stack then parent outro) → inactive
```

Subs (only while `emoteState === 'active'`): push stack; play animation/intro; enter sub idle; toggle same sub to pop with outro; nested paths `parent/child`.

Emotes have **absolute priority** over face/mic expression layers.

---

## 9. Config / tunables that change overlay behavior

| Knob | Where set | Where applied | Default |
|:-----|:----------|:--------------|:--------|
| Eyes closed delay | Control slider / `?eyes_delay=` / WS `config` | Overlay | 1500 ms |
| Swap duration | Control → WS `config` | Overlay CSS + JS | 200 ms |
| Crossfade mode | Control → WS `config` | Overlay CSS class | false (blur-pop) |
| SFX volume / mute | Control → WS `config` | Overlay Audio | 1 |
| Smile / frown / surprised / eyesClosed thresholds | Control → `POST /api/thresholds` | **Server** detection | 20 / 25 / 25 / 55 |
| Expression hold (hysteresis) | Control → thresholds API | **Server** | 300 ms |
| Exit bias | Control → thresholds API | **Server** | 0.4 |
| Speaking hold | Control only | Control mic logic | 400 ms |
| Mic threshold | Control (+ unused WS field) | Control analyser | — |
| Typing sensitivity / enable | Control | Control | — |
| Active model | Control → `/api/models/select` | Server + WS | `Default` |
| State override | Control WS | Overlay | null |
| Emotes | Control HTTP | Overlay via WS | — |

UDP ports affect **what expression is broadcast**, not rendering parameters.

---

## 10. Multiple models / switching (overlay view)

1. Control loads `GET /api/models`, user selects model.
2. `POST /api/models/select` sets `activeModel`, broadcasts `{type:'model_change', model}`.
3. Overlay clears all layers (and emote), fetches `/api/assets?model=...`, injects new media.
4. Only the active model's assets are loaded in the browser (performance claim matches code).
5. Emote list is model-scoped (`getModelDir(activeModel)`); control reloads emotes on `model_change`.

A model appears in the list only if `scanModelAssets` finds **at least one** of the 10 state files.

---

## 11. Control panel vs OBS — what OBS actually needs

| Feature | OBS overlay | Control panel |
|:--------|:------------|:--------------|
| Render character layers | ✓ | status dots only |
| WebSocket `type=overlay` | ✓ | `type=control` |
| `GET /api/assets` | ✓ | ✓ (status UI) |
| Mic / typing detection | ✗ (receives WS) | ✓ (must stay open) |
| Face tracking UI / connect | ✗ | ✓ |
| Threshold sliders | receives some via config | ✓ |
| Emote buttons | receives WS | ✓ (HTTP trigger) |
| Model picker | receives WS | ✓ |
| Manual state override | receives WS | ✓ |
| Webcam MediaPipe | ✗ | ✓ |
| Debug HUD | `?debug=1` | N/A |

**Minimum OBS setup:** server running + `overlay.html` as Browser Source (width/height = character size) + assets on disk. For reactive face/voice: also open control panel and connect tracker + enable mic.

---

## 12. Creator-export name mapping (`Neutral_Idle` / `Transition` → overlay)

Creator tool filename presets (from creator `public/index.html`):

| Creator preset button | Typical export basename | Overlay expects | Maps? |
|:----------------------|:------------------------|:----------------|:------|
| Neutral Idle | `{name}_Neutral_Idle` | `neutral_idle` | **No** — wrong case, underscore style, character prefix |
| Neutral Speaking | `{name}_Neutral_Speaking` | `neutral_speaking` | **No** |
| Intro | `{name}_Intro` | emote: `intro` inside `emotes/<folder>/` | **Partial** — basename must be exactly `intro`, not `{name}_Intro`, and must live in an emote folder |
| Outro | `{name}_Outro` | `outro` in emote folder | **Partial** — same |
| Animation | `{name}_Animation` | `animation` in emote folder | **Partial** — same |
| *(no preset)* Happy / Sad / Surprised / Typing / Eyes Closed | — | `happy_idle`, `sad_speaking`, `typing`, `eyes_closed`, … | **Missing** from creator presets |
| **Transition** | *(not a file in overlay)* | CSS blur-pop / crossfade only | **N/A** — there is no `Transition` asset; do not export a transition clip expecting the overlay to play it as a state |

### What works without renaming

Nothing of the form `{Character}_Neutral_Idle.webm` will be picked up by `scanModelAssets`. The scanner looks for **exact** `neutral_idle.{ext}` in the model directory.

### Recommended rename / export map for creator → overlay

| Creator intent | Drop into overlay as |
|:---------------|:---------------------|
| Neutral idle | `neutral_idle.webm` (or .mp4/.png/.gif/.webp) |
| Neutral speaking | `neutral_speaking.<ext>` |
| Happy / Sad / Surprised idle & speaking | `happy_idle`, `happy_speaking`, `sad_*`, `surprised_*` |
| Eyes closed | `eyes_closed.<ext>` |
| Typing | `typing.<ext>` |
| One-shot emote | `emotes/<emoteName>/animation.<ext>` |
| Held emote | `emotes/<emoteName>/intro|idle|speaking|outro.<ext>` |
| Transition between states | *Do not export as asset* — use overlay swap duration / crossfade settings |

Optional packaging: put files in `public/assets/<ModelName>/` matching the character folder name (model switcher uses folder name, not file prefix).

---

## 13. Gaps / undocumented behaviors discovered in code

1. **README “graceful fallback” overstates code** — missing expression assets do not auto-substitute `neutral_idle`.
2. **`micThreshold` WS config** is sent by control but ignored by overlay.
3. **Debug mic bar** (`#debug-mic-bar`) exists in HTML/CSS but overlay.js never updates it.
4. **`.speaking-bounce` CSS** is defined but never applied in JS.
5. **`assets/README.txt`** omits `surprised_*` and `typing` (code supports them).
6. **`generate-placeholders.js`** also omits surprised/typing.
7. **Case-sensitive exact basenames** — Windows may hide mismatches; Linux OBS hosts will not.
8. **Extension order prefers `.webm` over `.mp4`** — if both exist, WebM wins.
9. **`EXIT_HYSTERESIS_MS` (150)** not exposed in thresholds API (only enter hold + exit bias).
10. **Emote GIF duration** defaults to 3000 ms; not configurable from control UI.
11. **HTTP server binds 127.0.0.1** — remote OBS machines cannot load the overlay; must be same host (or tunnel).
12. **Origin check** rejects non-localhost browser origins for WS.
13. **Model `"Default"`** vs folder named `Default` — root assets are Default; a subfolder `Default` would be a second model name collision risk.
14. **No `Transition` state** — creator “Transition” naming has no overlay counterpart.
15. **Control must stay open for mic** — documented in comments; easy to miss for streamers.
16. **Sub `idle_speaking`** accepted by scanner as speaking alias; not documented in README tree.

---

## 14. Quick reference — OBS Browser Source checklist

1. Start overlay server (`npm start` → port 3000 or next free).
2. Place assets with **exact** lowercase state names under `public/assets/` or `public/assets/<Model>/`.
3. OBS → Browser Source → URL `http://localhost:3000/overlay.html`.
4. Set width/height to character canvas (media is height-100%).
5. Leave control panel open; connect tracking + Enable Microphone for speaking/typing.
6. Optional: `?debug=1` while tuning.

---

*Generated from read-only analysis of the overlay repository; no modifications were made to that clone.*
