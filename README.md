# WebGL2 Water

Heightfield ripples, differential-area caustics, and a Fresnel surface — a self-contained
[WebGL2](https://developer.mozilla.org/en-US/docs/Web/API/WebGL2RenderingContext) demo in a single HTML file, no build step and no dependencies.

![status: single-file demo](https://img.shields.io/badge/build-none-brightgreen) ![deps: zero](https://img.shields.io/badge/deps-0-blue)

## What it does

- **Heightfield ripples** — a 2D wave equation solved on the GPU with ping-pong float textures.
- **Caustics** — cast on the floor by the differential-area method (how much a light bundle spreads or focuses after refracting through the surface).
- **Fresnel surface** — blends refraction and reflection using Schlick's approximation.

Click/drag to poke the water; toggle rain from the toolbar.

## Run it

It's one file with no dependencies, but browsers block WebGL/`fetch` on `file://`, so serve it over HTTP:

```bash
# any static server works — pick one
python3 -m http.server 8000
# then open http://localhost:8000/
```

or

```bash
npx serve .
```

## How it works

The surface is a heightfield `h(x, y)` advanced by the discrete wave equation with damping, stored in a
floating-point texture and updated by ping-ponging between two framebuffers each step. Normals come from the
height gradient. The floor caustics use the differential-area method: neighbouring surface samples are
refracted, and the ratio of the original patch area to the refracted patch area gives the local light
concentration. The surface shading mixes a refracted floor colour with a reflected sky colour by Schlick's
Fresnel term.

Single file, so everything (GLSL shaders included) lives in `index.html`.

## Credits

This is an independent, from-scratch **WebGL2 reimplementation of a classic technique**. The approach follows
the well-known interactive-water demos by **[Evan Wallace](https://madebyevan.com/webgl-water/)** and
**[jeantimex](https://github.com/jeantimex)**; the algorithms (GPU wave equation, differential-area caustics,
Fresnel surface) are theirs — this code is a clean-room WebGL2 rewrite, not a copy of the original source.

Built as a spin-off from the SweK Engine.

## License

[MIT](./LICENSE) © 2026 Keith Swerling
