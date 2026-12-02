# Building a federation atlas in the browser

A practical guide to reproducing the hackathon-style view: a dark world map, several 3D stations at real geographic sites, a floating central hub, and coloured particle streams that arc inward (and sometimes back out). The effect reads like a globe even when the geometry is flat.

This document stands alone. You can implement everything below in React, Vue, Svelte, or plain HTML without tying it to any particular backend repository.

---

## What you are building

Two scenes are often paired in a talk deck:

| Scene | Purpose |
|--------|---------|
| **Atlas** | Map + N sites + central coordinator + animated links driven by weights |
| **Hero object** | One detailed 3D model (product, machine, building) with orbit controls on the title slide |

The atlas is the harder piece. The hero scene is a standard Three.js product viewer; only the atlas needs the data contract and stream animation described here.

**Mental model for the atlas:** each site sends updates along typed channels (e.g. three separate “decks” at different heights). A central hub aggregates per channel. Link thickness, particle count, and speed should reflect numeric weights from your app logic—not hand-tuned constants alone.

---

## Stack choices

- **Three.js** (any recent r128+ style API works; keep `OrbitControls` on the same version as the core build).
- **WebGL** required; test on integrated GPUs.
- **Logic off the GPU:** compute weights, participation, and refusal flags in TypeScript or on the server; pass a JSON snapshot into the viewer.
- **CDN or bundled** Three.js—pick one per app; mixing two versions causes painful bugs.

Optional: generate static HTML from Python/Node at build time (template + `JSON.stringify(payload)`), or fetch JSON from an API at runtime.

---

## Step 1 — Scene shell

Create a full-viewport canvas, perspective camera, and renderer with antialiasing.

```javascript
const DEG = 0.45; // scales lon/lat into world units; tune for framing

function project(lon, lat, y = 0) {
  return new THREE.Vector3(lon * DEG, y, -lat * DEG);
}

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x060d17);

const camera = new THREE.PerspectiveCamera(48, width / height, 0.1, 500);
camera.position.set(-25, 45, 22);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;

const controls = new THREE.OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;
controls.target.set(-25, 0, -18);
```

Lighting: one hemisphere + two directional lights. Add a CSS **vignette** overlay (`radial-gradient` on a full-screen `pointer-events: none` div) so the map feels cinematic without touching WebGL.

Run a `requestAnimationFrame` loop: `controls.update()`, update streams, `renderer.render()`, optional `updateLabels()`.

---

## Step 2 — The “globe” (flat map recommended)

A textured `SphereGeometry` earth is optional. The atlas look that reads well in a demo uses a **flat map**:

1. **Ocean** — horizontal `PlaneGeometry`, dark blue, `rotation.x = -π/2`, slightly below y = 0.
2. **Graticule** — `LineSegments` every 30° lon/lat using `project()`.
3. **Land** — simplify coastline GeoJSON to closed rings. For each ring, build a `THREE.Shape` in the xz plane (`x = lon * DEG`, `y shape = lat * DEG`), `ShapeGeometry`, rotate to lie flat, faint coast outline as `Line`.

The globe *feeling* comes from camera height, orbit limits (`maxPolarAngle` ~ 0.48π), and rim light—not from curvature.

**True globe variant:** replace `project()` with spherical conversion `(lon, lat) → (R cos lat cos lon, R sin lat, R cos lat sin lon)` and parent sites to a rotating group. Keep the same hub/deck and stream logic; only placement changes.

---

## Step 3 — Sites and the hub

### Site record

Each node needs at least:

```typescript
type Site = {
  id: string;
  label: string;
  lon: number;
  lat: number;
  offsetLon?: number;  // display-only nudge so neighbours don't overlap
  offsetLat?: number;
  color: string;
  scale: number;         // compress size ratios so small and large both read
  isTarget?: boolean;
  channels: ChannelLink[]; // per logical channel to the hub
};

type ChannelLink = {
  key: string;           // e.g. "thermal" | "particle" | "current"
  color: string;
  weight: number;        // 0..1 after normalization
  admissible: boolean;   // false → draw "refused", not a thin active link
  excluded?: boolean;    // sender off or not in buffer
};
```

Place the **true pin** at `project(lon, lat, 0.1)` (sphere marker + ring on the ground). Place the **3D station model** at `project(lon + offsetLon, lat + offsetLat, BASE_Y)` with `BASE_Y` around 5. Draw a faint line pin → model.

### Hub

Put the hub at a neutral map point (e.g. high latitude, empty ocean) so it reads as “coordination layer,” not a real office. Elevate it: `hub.position = project(hubLon, hubLat, 10)`.

**Separate channels vertically** so arcs do not stack ambiguously:

```javascript
const DECK = { thermal: 3.0, particle: 0.0, current: -3.0 };
```

For each channel key, add a **torus ring** at `hub.position.y + DECK[key]`. Do **not** connect rings to each other if your story is “typed channels never mix.”

### Station geometry (lightweight)

You do not need CAD for the map view. A readable station is:

- Elongated torus or extruded D-profile for a “core” silhouette
- 12–16 instanced coil segments around it, tinted by channel colour
- Small boxes on the outboard side = agents; wireframe box = disabled agent
- Thin lines from boxes toward local origin = team bus (flat hierarchy)

Scale machines with something like `scale ∝ R^0.45` if your real size ratios would make small nodes invisible.

---

## Step 4 — JSON payload and precomputed clicks

Ship one object the viewer assigns to `const DATA = …`:

```javascript
{
  devices: [ /* Site + coils + agents */ ],
  deviceOrder: ["a", "b", "c", "d"],
  clusters: [
    { key: "thermal", label: "Thermal", color: "#ff7b3d", payloadBytes: 776 },
    // ...
  ],
  server: { lon: -42, lat: 72 },
  target: "site-id",
  bandwidth: 0.42,
  rule: "geomedian",
  useSimilarity: true,
  sending: ["a", "c"],           // initial selection
  participation: {
    "1010": { /* full link state for mask 1010 */ },
    "1111": { /* ... */ }
  }
}
```

**Participation masks:** for `N` toggleable senders there are `2^N` subsets. Precompute `participation[mask]` at build time so a click only does:

```javascript
const mask = deviceOrder.map(id => sending.has(id) ? "1" : "0").join("");
applyState(DATA.participation[mask]);
```

For `N = 4`, that is 16 entries—trivial to bake. For larger N, compute on the server per click or cache LRU.

Your backend (or build script) should run the **same aggregation rules** you use in production and write `weight`, `admissible`, and `effectivePeers` into each mask. The visualization stays honest when weights change.

---

## Step 5 — Links: curves, tubes, particles

Implement `rebuildLinks()` whenever participation or DATA changes. Dispose old geometries and materials each time.

### Arc

For each active channel from site `S` to hub `H`:

```javascript
const start = siteGroup.position.clone();
start.y += DECK[channel] * 0.35;
const end = hub.position.clone();
end.y += DECK[channel];
const mid = start.clone().lerp(end, 0.5);
mid.y += 6; // lift arc above the map
const curve = new THREE.QuadraticBezierCurve3(start, mid, end);
```

### Beam envelope

`TubeGeometry(curve, 64, 0.06 + 0.07 * weight, 6)` with additive, low-opacity `MeshBasicMaterial` tinted to the channel colour.

### Particle streams (the converging dots)

1. Draw a 64×64 canvas radial gradient (white core → transparent edge). Use it as `PointsMaterial.map`.
2. Allocate `bunches × tailSize` vertices per stream (e.g. 7–31 bunches, 26 tail points).
3. Each frame, advance `phase += speed * dt` (mod 1). For each bunch, sample `curve.getPoint(u)` and `getTangent(u)`; offset tail indices along the curve with a small spiral (`cross(tangent, up)`) so trails feel volumetric.
4. Material: `vertexColors`, `additiveBlending`, `depthWrite: false`, `transparent: true`.
5. Scale `bunches` and `speed` with `weight`. Hide clouds when the user toggles “animation off.”

### Return path

If the **target** site receives an aggregate on a channel, spawn a second stream on the **same curve** with `u` reversed and a white tint—hub → target—even when the target is not sending.

### Refused peers

If `!admissible`, skip the tube and particles. Draw **dashed** `LineSegments` (omit a gap in the middle) in grey and a red or grey “refused” label at `curve.getPoint(0.4)`.

---

## Step 6 — Interaction

- **Raycast** invisible cylinders around each station for picking; distinguish click from orbit drag with a movement threshold on pointer down/up.
- **Toggle** `sending` set on click; call `rebuildLinks()` and refresh label styles (e.g. “sending” class on HTML labels).
- **Buttons:** animation on/off, auto-rotate, labels on/off, reset camera. Store `HOME` and `LOOK` vectors for reset.
- **Hover tooltips:** show weight, kernel, staleness, violation rate—whatever your JSON carries.

---

## Step 7 — Labels that stay readable

Use **HTML overlays**, not 3D text, for site names:

1. Absolutely positioned `#labels` layer over the canvas.
2. Each label stores a `THREE.Vector3` anchor (world position).
3. Each frame: `anchor.project(camera)`; if `z` in (-1, 1) and inside the frustum, set `left/top` from NDC; else `display: none`.

Use **canvas sprites** only for secondary annotations (percentages on links) with `depthWrite: false` and `fog: false` so they do not vanish at distance.

---

## Step 8 — Slide deck embedding

For a talk:

- One `<section class="slide">` per slide; only the active slide is visible.
- Atlas slide: full-viewport `<iframe>` with **lazy** `src`—set `iframe.src = data-src` when the slide becomes active so WebGL does not run for the whole deck upfront.
- Arrow keys advance slides; ignore keys when focus is in an input.
- Optional `history.replaceState` with `#slide-id` for deep links.

Hero slide: separate iframe or inline R3F canvas with `#hero` query param to enable auto-rotate, hide chrome, and nudge camera with `setViewOffset` for portrait layouts.

---

## Step 9 — Hero scene (optional second page)

- Load GLTF/STL or procedural meshes; keep origin at machine axis to avoid clipping.
- `OrbitControls`, `autoRotate` optional, layer toggles (mesh / wireframe / subassemblies).
- No federation JSON required.

---

## Checklist before you ship

- [ ] Weights in the scene match a test vector from your aggregation code.
- [ ] All `2^N` participation masks present or server endpoint returns them in &lt;100 ms.
- [ ] `rebuildLinks()` disposes GPU resources; no leak after 50 toggles.
- [ ] Labels readable at default camera; mobile layout hides nonessential panels.
- [ ] Copy on screen states whether data is live, synthetic, or historical.
- [ ] `prefers-reduced-motion`: disable auto-rotate and particle motion.

---

## Performance notes

- Cap `devicePixelRatio` at 2.
- `frustumCulled = false` on particle clouds if you see popping (small cost).
- Precompute participation offline for demos; avoid FedAvg in the hot path on click.
- One HTML file with inlined DATA is the most portable demo artifact.

---

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Mixing Two.js versions | Pin one version for core + examples |
| Using 3D text for city names | HTML projected labels |
| Single hub mesh for all channels | Stacked toruses at `DECK` heights |
| Artistic weights only | Drive thickness/speed from normalized aggregation output |
| Equating animation with measured ML benefit | Label data source in the UI |
| `geometry.center()` on CAD with intentional origin | Align on shared axis instead |

---

## Minimal end-to-end order of work

1. Flat map + camera + orbit.
2. One site + hub + one static Bézier + particles (no interaction).
3. Wire weights into tube radius and particle speed.
4. Three decks + three colours + role-separated hub rings.
5. Participation masks + click toggles.
6. Refused / return streams + legend + status panel.
7. HTML labels + tooltips.
8. Bake static HTML or hook API; embed in slides.

Once step 3 feels good, the rest is mostly data and UX. The memorable part of the demo is almost always the moving tails along lifted arcs—get that loop right first.
