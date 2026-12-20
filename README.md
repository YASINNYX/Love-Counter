<div align="center">

# Me ♡ You — Love Counter

**WebGL Aurora Counter & Studio**<br />
**GLSL Shaders & Jalali Engine**

*A self-contained Progressive Web Application engineered across 11,900+ lines of vanilla code around a 4-curtain custom GLSL WebGL aurora shader, calibrated 3D gyroscope glassmorphism, millisecond-aligned timekeeping, and 33-year Persian astronomical leap-year math.*

<br />

[![Launch App](https://img.shields.io/badge/LAUNCH-LIVE_COUNTER-FF1744?style=for-the-badge)](https://yasinnyx.github.io/Love-Counter/)
[![Launch Studio](https://img.shields.io/badge/LAUNCH-LIVE_STUDIO-FACC15?style=for-the-badge)](https://yasinnyx.github.io/Love-Counter/studio.html)

![WebGL](https://img.shields.io/badge/GLSL-4_Curtain_Aurora-990000?style=flat-square&logo=webgl&logoColor=white)
![Themes](https://img.shields.io/badge/Themes-10_Dynamic-F59E0B?style=flat-square)
![Codebase](https://img.shields.io/badge/Vanilla-11.9K%2B_LOC-0F172A?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-Offline_First-10B981?style=flat-square&logo=pwa&logoColor=white)

</div>

---

> [!IMPORTANT]
> **Engineering Brief:** Me ♡ You pairs a real-time OLED-dithered GLSL aurora renderer (`index.html`) with a 10-orb interactive WebGL showcase studio (`studio.html`) using zero external libraries — uniting fault-tolerant GPU rendering, native Jalali leap-year algorithms, and namespace-isolated PWA caching.

---

## Runtime Telemetry Matrix

| Metric | Production Specification |
| :--- | :--- |
| **Codebase** | `4,851` LOC Live Counter + `6,969` LOC Live Studio (`0` npm dependencies) |
| **Graphics** | 4-curtain GLSL fragment shader (`5` uniforms) + OLED dithering + 2D fallback |
| **Sensors** | Calibrated mobile `deviceorientation` gyroscope + desktop pointer 3D tilt |
| **Calendar** | 33-year Persian astronomical leap-year solver anchored to `+03:30` epoch |
| **PWA Cache** | Isolated `love-counter-pwa-v4` shell & `love-counter-fonts-v1` namespaces |

---

## System Architecture

```mermaid
flowchart TB
    Epoch["Tehran Epoch<br/>1ms Tick Sync"] --> Core["App Core<br/>10 Themes"]
    Core --> GPU["GLSL Aurora<br/>4-Curtain + 2D"]
    Core --> Cal["Jalali Math<br/>33-Yr Cycle"]
    GPU --> UI["3D Glass UI<br/>Offline PWA"]
    Cal --> UI
```

---

## Core Engineering Subsystems

| Subsystem | Architecture & Capabilities |
| :--- | :--- |
| **GLSL Core** | Custom 4-curtain WebGL fragment shader (`evalCurtain`) with cosine rainbow spectrum, OLED anti-banding noise dithering, and automatic `webglcontextlost` fallback.<br /><kbd>WebGL</kbd> <kbd>GLSL</kbd> <kbd>Canvas 2D</kbd> |
| **Time Sync** | Millisecond-aligned live counter anchored to `2025-12-21T00:00:00+03:30` (Tehran time) with auto-scaling digits and a synchronized heartbeat estimator (`1.2/s`).<br /><kbd>Vanilla JS</kbd> <kbd>1ms Sync</kbd> <kbd>Typography</kbd> |
| **Jalali** | Native Jalali monthiversary and anniversary engine implementing the 33-year Persian leap-year cycle, live neon progress bar, and 8-wave celebration FX.<br /><kbd>33-Yr Math</kbd> <kbd>Milestones</kbd> <kbd>Canvas FX</kbd> |
| **Themes** | Real-time synchronized switching across 10 palettes (Love, Yalda, Rainbow, Orange, Yellow, Green, Light Blue, Dark Blue, Purple, Pink) persisted in `me_you_love_theme`.<br /><kbd>CSS Vars</kbd> <kbd>10 Palettes</kbd> <kbd>Local Storage</kbd> |
| **Touch FX** | Calibrated mobile gyroscope and pointer 3D glass card, specular glare tracking, tap heart ripples, 750ms long-press surge burst, sparkle trail, and double-tap clean capture.<br /><kbd>Gyroscope</kbd> <kbd>3D Glass</kbd> <kbd>Touch API</kbd> |
| **Studio** | Dedicated `studio.html` interactive showcase featuring a live preview card, 10 real-time WebGL theme orbs, interactive touch lab, and aurora focus mode.<br /><kbd>Live Studio</kbd> <kbd>10 WebGL Orbs</kbd> <kbd>Showcase</kbd> |
| **Offline** | Installable Home Screen PWA with scoped cache versioning, custom `beforeinstallprompt` flow, and offline Vazirmatn font caching.<br /><kbd>Service Worker</kbd> <kbd>Manifest</kbd> <kbd>PWA</kbd> |

---

## Technical Deep Dives

<details>
<summary><strong>1. Shader & Calendar Equations</strong></summary>

The GLSL fragment shader synthesizes smooth multi-phase rainbow transitions using an Inigo-style cosine palette (`rainbowSpectrum`), while `isJalaliLeapYear` enforces the exact 33-year Persian astronomical cycle:

$$ec{C}(p) = 0.5 + 0.5\cos\!ig(2\pi(p + [0,\,0.33,\,0.67])ig)$$

$$y_{	ext{jalali}} 	ext{ is leap} \iff (y mod 33) \in \{1, 5, 9, 13, 17, 22, 26, 30\}$$

Elapsed heartbeats are synchronized continuously against Tehran epoch delta $\Delta t$ via $H(t) = \lfloor 1.2\,\Delta t floor$.

</details>

<details>
<summary><strong>2. GLSL Fragment Shader Contract</strong></summary>

Five uniforms drive the entire 4-curtain GPU aurora and live theme transitions without re-compiling shaders on palette switches:

```glsl
precision highp float;
varying vec2 vUv;
uniform float uTime, uRainbow;
uniform vec3  uBg, uGlow, uSoft;

vec3 rainbowSpectrum(float p) {
  return 0.5 + 0.5 * cos(6.2831853 *
    (p + vec3(0.0, 0.33, 0.67)));
}
```

</details>

<details>
<summary><strong>3. Service Worker Routing Matrix</strong></summary>

| Traffic Class | Policy & Namespace |
| :--- | :--- |
| **App Shell** | Network-First with `love-counter-pwa-v4` offline fallback (`index.html`, `studio.html`, `manifest.webmanifest`) |
| **4K Icons** | Cache-First instant local delivery (`icon.svg` and all PNG/maskable assets) |
| **Webfonts** | Stale-While-Revalidate Vazirmatn caching isolated inside `love-counter-fonts-v1` |

</details>

<details>
<summary><strong>4. Fault Tolerance & Ergonomics</strong></summary>

- **GPU Context Loss:** Automatically catches `webglcontextlost` events and falls back to a synchronized 2D Canvas aurora without interrupting timekeeping.
- **Sensor Calibration:** Smooths `deviceorientation` pitch/roll offsets and respects `prefers-reduced-motion` for comfortable viewing.
- **Clean Capture Mode:** Double-tapping the title strips transient HUD controls for unobstructed high-resolution mobile screenshots.

</details>

---

## Repository Manifest

<details open>
<summary><strong>Core Runtime Files (5 Files)</strong></summary>

- `index.html` — Me ♡ You Live Counter standalone web runtime (`4,851` LOC)
- `studio.html` — Interactive Live Studio & 10-orb WebGL showcase (`6,969` LOC)
- `manifest.webmanifest` — PWA manifest with Love Counter & Live Studio shortcuts
- `sw.js` — Scoped Service Worker (`love-counter-pwa-v4`) with font caching
- `README.md` — System architecture & engineering specification

</details>

<details>
<summary><strong>4K & Maskable Icons (6 Files)</strong></summary>

- `icon.svg` — Scalable vector master icon
- `apple-touch-icon.png` — 180×180 iOS Home Screen icon
- `icon-192.png` — 192×192 standard PWA launcher icon
- `icon-512.png` — 512×512 high-resolution PWA splash icon
- `icon-maskable-192.png` — 192×192 adaptive Android icon (80% safe zone)
- `icon-maskable-512.png` — 512×512 adaptive Android icon (80% safe zone)

</details>

---

## Deployment & Verification

- **Live Application:** [Open Me ♡ You Counter](https://yasinnyx.github.io/Love-Counter/)
- **Interactive Studio:** [Open Live Studio](https://yasinnyx.github.io/Love-Counter/studio.html)

**Production Readiness Checklist**
- [x] Zero external runtime frameworks, bundlers, or build pipelines
- [x] Custom 4-curtain OLED-dithered GLSL WebGL shader with Canvas 2D fallback
- [x] Exact 33-year Persian leap-year math & millisecond-aligned Tehran epoch sync
- [x] Namespace-isolated Service Worker with offline Vazirmatn font caching

> [!NOTE]
> **Clean Capture Gesture:** Double-tap the card title inside the live app to toggle distraction-free screenshot mode with zero HUD clutter.

> [!TIP]
> **Install on Mobile:** Open the live app in Chrome or Safari and tap the in-app install prompt — or choose **Install app** / **Add to Home Screen** from your browser menu.

---

<div align="center">

<sub>Engineered by **Mohammad Yasin Fallah (Yasin NYX)**<br />NYX Zero-Dependency Web Systems</sub>

</div>
