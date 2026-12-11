---
name: paper-shaders
description: Animated WebGL backgrounds and textures with Paper Shaders (github.com/paper-design/shaders) — mesh gradients, grain, halftone, dithering, liquid metal, god rays, fluted glass, paper texture, noise, metaballs, water and more. Use when a web page, slide, Remotion or HyperFrames video needs an animated background, gradient, grain, halftone or shader effect.
---

# Paper Shaders

Zero-dependency WebGL shaders. Docs and live parameter playground: https://shaders.paper.design/

## Install (pin the exact version: 0.0.x ships breaking changes)

- React (incl. Remotion): `npm i -E @paper-design/shaders-react`
- Vanilla JS / plain HTML (incl. HyperFrames): `npm i -E @paper-design/shaders`

## Components (React names; vanilla exports matching shader definitions)

MeshGradient, StaticMeshGradient, StaticRadialGradient, GrainGradient, PaperTexture, HalftoneDots, HalftoneCmyk, Dithering, ImageDithering, LiquidMetal, GemSmoke, GodRays, FlutedGlass, LensDistortion, Water, Waves, Warp, Swirl, Spiral, SmokeRing, Metaballs, Voronoi, PerlinNoise, SimplexNoise, NeuroNoise, DotGrid, DotOrbit, ColorPanels, PulsingBorder, Heatmap, ShaderMount (custom fragment shader).

```jsx
import { MeshGradient, GrainGradient } from '@paper-design/shaders-react';

<MeshGradient
  colors={['#5100ff', '#00ff80', '#ffcc00', '#ea00ff']}
  distortion={1} swirl={0.8} speed={0.2}
  style={{ width: '100%', height: '100%' }}
/>
```

Check each component's exact props in `node_modules/@paper-design/shaders-react/dist/*.d.ts` before using them; do not guess.

## In video renderers (deterministic frames)

Shaders animate on wall-clock time by default, which breaks frame-accurate rendering.
- **Remotion:** set `speed={0}` and drive `frame` from `useCurrentFrame()`: `frame={(useCurrentFrame() / fps) * 1000 * desiredSpeed}` (`frame` is milliseconds of shader time).
- **HyperFrames:** same idea — speed 0 and set the frame from the composition timeline.
- Headless rendering needs WebGL: in Chromium without GPU use the renderer's GL flag (Remotion: `--gl=swangle` or `--gl=angle`).
