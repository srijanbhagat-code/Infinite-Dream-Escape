# Infinite Dreamscape

An interactive 3D fantasy universe rendered in real-time WebGL using **Three.js**, **custom GLSL shaders**, **TypeScript**, **GSAP**, and **Vite**. Explore a living floating island ecosystem and travel continuously inward through dimensional portals across four interconnected worlds in a seamless infinite loop.

---

## The Four Interconnected Worlds

1. **World I — The Floating Kingdom**
   A sculpted emerald floating island suspended above drifting cloud valleys, featuring twin alpine peaks, wind-reactive pine and broadleaf forests, a central spring lagoon, three multi-layered cliffside waterfalls dissolving into rising mist, orbiting satellite islands, circling sky birds, and the **Aether Sanctuary Portal**.

2. **World II — The Crystal Valley**
   An arcane twilight canyon illuminated by high-altitude aurora ribbons and starlight, surrounded by towering faceted quartz, sapphire, and amethyst crystal clusters, a glowing mirror river, prismatic waterfalls, hovering ley-line shards, and translucent crystal-ferns framing **The Resonance Prism Portal**.

3. **World III — The Ethereal Ocean**
   An endless moonlit ocean animated with multi-directional Gerstner-inspired waves and bioluminescent crests that ripple in response to cursor movement, dotted with floating sea-islets pouring brine waterfalls into glowing sea mist, spiral coral monoliths, drifting sea-lantern medusas, and **The Astral Maelstrom Portal**.

4. **World IV — The Golden Sky Realm**
   A warm perpetual-sunset sky realm of gilded mesas, floating marble sanctuaries, liquid-gold sunfalls spilling into rose-tinted clouds, wind-swept cypress groves, and rotating celestial astrolabe rings encircling **The Genesis Horizon Portal**—which returns you seamlessly into **The Floating Kingdom** (`World 1 → World 2 → World 3 → World 4 → World 1`).

---

## Controls & Interaction

| Action | Desktop | Touch / Mobile |
| --- | --- | --- |
| **Gaze & Parallax** | Move mouse cursor smoothly around viewport | Single-finger drag |
| **Zoom Inward / Enter Portal** | Scroll wheel forward, click the glowing portal, or press `ArrowRight` / `Enter` | Pinch outward or tap the portal / next arrow |
| **Return to Previous World** | Scroll wheel backward at rest, click left arrow, or press `ArrowLeft` | Pinch inward or tap previous arrow |
| **Select Specific Realm** | Click any node in the bottom realm constellation | Tap any node in the bottom bar |
| **Reset View** | Click **Reset** or press `R` | Tap **Reset** |
| **Calm / Reduced Motion** | Click **Motion** toggle (also honors OS `prefers-reduced-motion`) | Tap motion icon |

---

## Technical Architecture

- **`src/engine/DreamscapeEngine.ts`** — Orchestrates the Three.js WebGL renderer (`ACESFilmicToneMapping`, `PCFSoftShadowMap`), `EffectComposer` post-processing (`UnrealBloomPass` + custom `DreamWarpShader`), adaptive pixel-ratio performance scaling, damped cursor/touch physics, raycast portal hover anticipation, and the dual-world scale/camera/atmosphere interpolation driving the continuous infinite zoom loop.
- **`src/shaders/`** — Custom GLSL vertex & fragment shaders:
  - `sky.vert` / `sky.frag`: Interpolatable atmospheric sky dome with solar/lunar scattering halo, aurora curtains, and twinkling starfields.
  - `waterfall.vert` / `waterfall.frag`: Accelerating multi-octave FBM water sheets with crest whitewater foam, Fresnel glints, and soft mist dissipation.
  - `waterSurface.vert` / `waterSurface.frag`: Animated wave swells, dual moving ripple normals, bioluminescent depth glow, cursor wake ripples, and atmospheric fog matching.
  - `portal.vert` / `portal.frag`: Swirling dimensional vortex previewing the destination realm's palette and responding to cursor approach and inward zoom.
  - `dreamWarpShader.ts`: Post-processing radial lensing and atmospheric transition veil.
- **`src/utils/`** — Deterministic procedural FBM/ridged noise (`noise.ts`), watertight double-sided floating island & crystal geometry sculptors (`geometry.ts`), procedural shared textures (`textures.ts`), and reusable environmental assemblies (`environments.ts`) including `applyWindSway` shader injection, `VolumetricCloudBank`, `MistPlumeSystem`, `WaterfallAssembly`, `AmbientParticleSystem`, and `SkyBirdsSystem`.
- **`src/worlds/`** — Self-contained procedural world builders (`FloatingKingdomWorld.ts`, `CrystalValleyWorld.ts`, `EtherealOceanWorld.ts`, `GoldenSkyWorld.ts`) with automatic resource cleanup.

---

## Local Setup & Commands

### Prerequisites
- [Node.js](https://nodejs.org/) (LTS 18+ recommended) and `npm`.

### Installation & Development
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (by default `http://127.0.0.1:5173`).

### Production Build & Preview
```bash
npm run build
npm run preview
```
`npm run build` runs TypeScript type checking (`tsc --noEmit`) followed by `vite build` into `dist/`.
