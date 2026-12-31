# Globe Custom Layers

**Draw your own effects on a 3D globe: glowing points, flight arcs, satellite rings and thousands of moving tracks.**

These are working examples for Mapbox and MapLibre that you can read, copy and change. Each one runs on its own.

### [▶ Try the demo](https://mini-globe-layers-demo.itsmigu.com/)

You don't need a Mapbox token to look around.

**English** · [繁體中文](README.zh-TW.md) · [All examples](examples/README.md) · [Contributing](CONTRIBUTING.md) · [Report a problem](https://github.com/ianlkl11234s/globe-custom-layers/issues)

[![The demo site, showing airports as points on a globe](site/screenshots/atlas-en-light.png)](https://mini-globe-layers-demo.itsmigu.com/)

## The problem it solves

You add a Three.js layer to a web map. It looks right, until you zoom out and the map becomes a globe. Then your points and lines stay on a flat plane beside the planet, or disappear.

- **Mapbox GL JS** says that its globe [does not yet support custom layers](https://docs.mapbox.com/mapbox-gl-js/guides/globe/). It can still be done, with values that Mapbox passes but does not document.
- **MapLibre GL JS** [supports this officially](https://maplibre.org/maplibre-gl-js/docs/examples/add-a-simple-custom-layer-on-a-globe/), but in a different way.

This repository shows how to do both, and what goes wrong along the way. Most examples use Mapbox. The demo site also has MapLibre versions.

## What you can build

| Element | Demo | How it is drawn |
|---|---|---|
| Points | 1,174 airports around the world | Built-in map layer |
| Lines | Submarine cables in the North Atlantic | Built-in map layer |
| Areas | Europe, colored by 2023 GDP | Built-in map layer |
| Glow | Airports as sparks of light | Three.js |
| Arcs | Made-up routes | Three.js |
| Moving tracks | Thousands of made-up tracks at once | Three.js |
| Satellite rings | Three simplified orbits | Three.js |
| Walls | Taiwan's air defense zone, simplified | Three.js |

**Check the built-in layers first.** They are simpler and handle clicks for you. The [decision tree](docs/00-start-here/decision-tree.md) helps you choose.

## Run an example

You need [Node.js](https://nodejs.org) 22 or later and your own public [Mapbox token](https://account.mapbox.com/access-tokens/).

```bash
git clone --depth 1 https://github.com/ianlkl11234s/globe-custom-layers.git
cd globe-custom-layers/examples/01-points-on-globe
npm ci
cp .env.example .env      # add your Mapbox token
npm run dev
```

There is no package to install. Copy the example folder into your project, keep its `LICENSE` file, and change what you need. The [examples list](examples/README.md) explains what each one teaches.

## Use it with an AI agent

Give your agent access to this repository, then start with a prompt like this:

```text
Read AGENTS.md and docs/agent-guide.md, then use examples/manifest.json
siteScenes to choose an example and preserve its inputContract.
I want [component] in [target repo/map entrypoint] for [data shape/count],
updated [frequency], with [interaction/playback].
Check whether native Mapbox layers already satisfy the requirement.
Copy every manifest requiredFile into my project and retain its LICENSE.
Keep fixture-specific data separate from the reusable rendering component.
Explain the recipe status and which data is synthetic. Pin dependencies.
Validate coordinates, units, missing/error states and lifecycle cleanup.
Verify tests, typecheck and build separately from real WebGL/browser behavior.
In the browser check globe/transition/Mercator, backside visibility, and
the requested interactions. Report anything you could not verify.
```

The demo site has a ready-made prompt for each element. Always test the result in a real browser: passing tests does not prove that a new interaction works.

## Recipes

Each recipe explains one problem in depth.

### 1. Hugging the globe

Getting your own geometry to sit on the sphere instead of floating beside it.

| | |
|---|---|
| [1.1 Mapbox GL JS](docs/01-hugging-the-globe/mapbox.md) | The undocumented render arguments, the ECEF math, and why every material needs `depthTest: false` |
| [1.2 MapLibre GL JS](docs/01-hugging-the-globe/maplibre.md) | `mainMatrix`, `clippingPlane`, `projectionTransition`, and the shader prelude |
| [1.3 Porting between the two](docs/01-hugging-the-globe/porting.md) | A field-tested difference table. Read this before you port anything — the transition coefficient runs in **opposite directions** in the two libraries |

### 2. Effects

| | |
|---|---|
| [2.1 Spark points](docs/02-effects/spark-points.md) | The glow shader behind the airport sparks |

### 3. Scaling up

From one object to tens of thousands, without dropping frames.

| | |
|---|---|
| [3.1 Batched trails](docs/03-scaling-up/batched-trails.md) | Thousands of moving polylines in a single draw call |
| [3.2 Instanced tracks](docs/03-scaling-up/instanced-tracks.md) | `InstancedMesh` with per-instance attributes the built-in materials don't expose |
| [3.3 Vector field particles](docs/03-scaling-up/vector-field-particles.md) | Ocean currents and wind, advected on the CPU and drawn as instanced fat lines |
| [3.4 Finding the actual bottleneck](docs/03-scaling-up/debugging-performance.md) | A case study in being wrong three times before measuring |

### 4. Discipline

The rules that stop working code from breaking a week later.

| | |
|---|---|
| [4.1 Zoom-adaptive sizing](docs/04-discipline/zoom-adaptive-sizing.md) | Screen-space sizes are decoupled from zoom, so glow eats the viewport when you fly out |
| [4.2 Depth and blending](docs/04-discipline/depth-and-blending.md) | Additive blending, render order, and the depth buffer the basemap already owns |
| [4.3 Sharing a WebGL context](docs/04-discipline/shared-gl-context.md) | State save/restore, disposal, and why two renderers on one context go black |
| [4.4 GLSL gotchas](docs/04-discipline/glsl-gotchas.md) | Silent failures that cost hours |

## Related projects

| Project | Use it for | What this cookbook adds |
|---|---|---|
| [Mapbox Agent Skills](https://github.com/mapbox/mapbox-agent-skills) | Broader Mapbox application guidance and Agent workflows | Focused custom globe rendering recipes and independent effect examples |
| [globe.gl](https://github.com/vasturiano/globe.gl) | A Three.js globe visualization component with linked demos and source | Rendering within an existing Mapbox map and its projection transition |
| [MapLibre custom globe examples](https://maplibre.org/maplibre-gl-js/docs/examples/add-a-simple-custom-layer-on-a-globe/) | Official globe projection and clipping APIs | MapLibre 5.24 custom scenes 01/02/05/09/10 reproduced locally; direct ECEF/mainMatrix and terrain/depth remain unverified |
| [deck.gl map integration](https://deck.gl/docs/api-reference/mapbox/overview) | GPU data layers with documented engine/projection compatibility | Hand-authored shaders and arbitrary Three.js scene behavior |

Check the linked project's current compatibility notes before choosing an engine. Supporting a standalone globe view is not the same as supporting Mapbox globe integration.

## Prerequisites and licensing

**Mapbox examples need your own public token.** None is included here. The website's bundled MapLibre preview runs without a token; it is a separate implementation with explicitly narrower verification claims.

- **Mapbox GL JS is not open source.** Since v2.0.0 it ships under a [proprietary Mapbox license](https://raw.githubusercontent.com/mapbox/mapbox-gl-js/main/LICENSE.txt) and requires a Mapbox account. It is a normal npm dependency of the examples that use it, but nothing in this repo redistributes its source, and its terms are yours to comply with.
- **MapLibre GL JS is BSD-3-Clause** and needs no account — though you still need a tile source.
- **Everything in this repo is MIT** (see [LICENSE](LICENSE)).
- **Sample data keeps its own licence.** Airport positions from [OurAirports](https://ourairports.com/data/) and Natural Earth boundaries are public domain; the cable extract is © OpenStreetMap contributors under ODbL 1.0; World Bank GDP is CC BY 4.0. Trajectories are synthesised at runtime. See [bundled data sources](docs/data-sources.md).

## Tested versions

Example dependencies are pinned to Mapbox **3.30.0** and Three.js **0.172.0**. Earlier production investigations used Mapbox 3.18.1 and MapLibre 5.24.0; those versions remain attached to their historical recipe evidence. See the [implementation plan](docs/demo-implementation-plan.md) for the new baseline's validation record.

## Verification status

Recipes are marked with how thoroughly each has been confirmed, because "it worked in my app" and "it works" are different claims.

| Mark | Meaning |
|---|---|
| ✅ **Verified** | Running in production, and reproduced in this repo's example |
| 🔬 **Reproduced** | Reproduced in this repo's example |
| 📋 **Reported** | Working in production elsewhere, not yet reproduced here |
| ⚠️ **Unverified** | Reasoned from source or typings, not yet run |

Nothing here is marked higher than it has earned. If you hit something that contradicts a page, that page is wrong — please open an issue.

## Provenance

These recipes were extracted from two production visualisation projects: a global flight-trajectory explorer rendering tens of thousands of arcs on a globe, and a multi-modal live map of Taiwan running several dozen data layers. Each page's **Source** section names the files it came from.

The bugs were expensive the first time. They should be cheap for you.

---

A personal project by Migu, based on work for [Flight Arc](https://github.com/ianlkl11234s/flight-arc-graph) and [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse). Say hello on [Threads](https://www.threads.com/@ianlkl1314).
