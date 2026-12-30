# Kyma v3.2.1

**Kyma** (κῦμα, Greek for "wave") is a progressive WebGL1 raymarcher for Kali's **Amazing Surf** fractal family. It includes all nine of Mandelbulber's surf formulas, path tracing, volumetric glow and environment lighting. It has no dependencies and no build step. It was formerly *Amazing Surf*; old project files, discovery strings (`SURF2:`) and saved panel layouts still load.

Kyma is the Amazing Surf formula module (`formula/`) running on [**Organon**](https://github.com/snicker02/Organon), the engine it shares with [Eidos](https://github.com/snicker02/Eidos). Organon is included as a git submodule at `core/`.

## Run

Clone with the engine. ES modules also need a local server, because `file://` blocks module imports:

```
git clone --recurse-submodules https://github.com/snicker02/Kyma.git
cd Kyma
python3 -m http.server 8000
# open http://localhost:8000
```

If you already cloned without `--recurse-submodules`, run `git submodule update --init`. To move Kyma to a newer engine, run `git submodule update --remote core` on a branch, test, and commit the bump.

## Photo

Press **Photo** under the picture. It moves in on part of the fractal, lights it from the side, focuses, sets the exposure and puts a soft backdrop behind it in colors that suit the gradient. The picture clears up while you hold still; the heaviest formulas take longest.

- **Double-click** (double-tap on a phone) what should be sharp. The focus stays on it as you turn.
- Photo stays on when you pick another preset, Evolve or press Surprise me. Press it again to put your earlier view and look back.
- **Full → Render Mode → Photo Look** has the settings: light through thin parts and how deep it reaches, fine surface grain, wet sheen, background lights and colors, and film grain. Lens blur is *Color & Lens → Depth Focus*, and brightness is *Exposure*.
- Photo turns off materials, the ground, the environment image, Deep Zoom and Lights 2 and 3. With materials or a ground turned back on, light no longer passes through thin parts and the surface grain and sheen are skipped.

## Layout

**Simple**, **My setup** and **Full** are at the top. It opens in Simple: presets as pictures, *More like this* (pick from eight variations), *Evolve*, *Surprise me*, undo and a one-press Save. My setup shows only the settings you tick, and Full has everything as before.

The UI is docked in three columns:

| Left dock — **Formula** | Centre | Right dock — **Scene & Output** |
|---|---|---|
| Presets (dropdown) | Viewer | Save image / record video |
| Geometric core | | View & navigation |
| Fold types (A, hybrid B, polar sectors, axis swap) | | Color & lens (gradient, exposure, DOF) |
| Folding & space (limits, Julia, rotations) | | Environment (backdrop / 360° panorama) |
| | | Atmosphere & light |
| Spherical inversion | | Animation sequencer + offline frames |
| Iteration (iterations, ray steps, detail) | | Quality & output |
| *Evolve · Rebirth · Undo · Redo* | | *Discovery string · project · reset* |

The left dock describes what the fractal *is*; the right dock controls how it is seen, animated and exported. `[` and `]` toggle the docks and `H` hides all UI. The viewer always takes the remaining width. Below 900 px every section becomes a tab under the viewer (beside it in landscape), plus *Evolve · Undo* and *Save & Project* tabs for the dock footers.

## Surf variants

**Surf Variant → Formula** selects the per-iteration formula. Besides this app's own engine, it offers the nine formulas in Mandelbulber 2's surf family (Kali's Amazing Surf, with features added by DarkBeam). They are reimplemented here from Mandelbulber's source (`formula/definition/fractal_amazing_surf*.cpp`). The math is ported, not the GPL code.

| Variant | What it adds |
|---|---|
| **Classic (v2 engine)** | This app's engine: 11 fold types + hybrid fold B on all three axes. |
| **Amazing Surf (Mandelbulber)** | The reference ordering: X/Y box fold, combined sphere fold + scale, swapped-c add, c added after rotation. |
| **Mod 1** | Fold stack, pre-sphere offset, Abox sphere fold (r → 1/r²), then a separate Influence-blended scale. |
| **Mod 2** | Fold stack, Z fold, X/Y swap, Mandelbox sphere fold with movable centre and outer radius², additive scale, swizzled C-Mult add *before* folding. |
| **Mod 3** | Mod 2 plus Y/Z sign flips on even iterations; the C-Mult add moves *after* scaling. |
| **Mod 4** | X/Y(+Z) box fold, offsets before and after the sphere fold, combined sphere fold + additive scale, DE offset. Mandelbulber pairs it with sphere inversion. |
| **Multi** | Up to five stacked folds, Z reflect, Abox sphere fold with an optional Mandelbox sphere fold on top. |
| **M3D** | The Mandelbulb3D original: scale 1.5 by default, no Influence, unswapped c, sign flips, DE offset, post offset. |
| **Klein / Klein V2** | Surf iterations for the first N, then a full box fold × scale tail (Kleinian-like). No c is added. V2 adds an N-fold polyfold. |

**Fold stack** (Mod 1/2/3/Multi): five slots applied in order to X/Y. Each slot is one of Box (Tglad), Inverse Fold `f−||z|−f|`, Abs Offset `|z+f|`, Conditional Reflect, DarkBeam Double `f2−||z+f|−f2|−f`, or Clamped Folder. Each Mandelbulber variant offers a subset of these; here every stack variant can use all six.

**Picking a variant loads Mandelbulber's defaults**, converted to this app's units. Ctrl+Z undoes this. **Load Variant Defaults** restores them later. Controls a variant doesn't use are **hidden**, and appear when you select a formula or option that uses them. Hiding cascades: on Klein, for example, Julia Mode disappears (Klein adds no c), and so does the Julia Seed that depends on it.

Things to know:

- **Variants that look alike.** At their defaults, Mod 1–4 and Multi reduce to almost the same surface as the reference Amazing Surf. Mod 2/3/4 differ only in minR, and Klein is identical to Klein V2. That is how Mandelbulber built the family: one core with optional extras. The differences come from each variant's options.
- **Min Radius conversion.** Here Min Radius *r* means the sphere fold switches at r². Mandelbulber's reference and Mod 1 use `√minR05`, so their default 0.5 becomes r ≈ 0.841 here. Klein's `minR0 = 0` becomes r = 0.01, because 0 would divide by zero.
- **Fewer per-transform iteration limits.** Mandelbulber gives most transforms their own start/stop iteration controls. Here they share **Rotations Start at Iteration** and the Klein switch iteration. Rational "soft offset" modes and c rotation/inversion (Mod 2/3) are not ported.
- **Derivative tracking.** Where Mandelbulber's analytic DE uses an approximate factor (e.g. `|m|` when Influence ≠ 1), the true applied factor is used here. The 0.5 DE factor is kept; **Step Factor 2** reproduces Mandelbulber's step lengths.
- **Conditional Reflect is discontinuous** unless Value = 2 × Limit. This is the same as Mandelbulber, and it can cause small DE artefacts.
- **Bailout.** Variants 1–9 use Mandelbulber's bailout of 100. Classic keeps v1's fixed iteration count.

## Fold types

| # | Fold | Character |
|---|---|---|
| 0 | Type 1 (Box) | Classic Mandelbox box fold; Fold Weight adds Tglad smoothing |
| 1 | Type 2 | Inverted box: pillowed cells |
| 2 | Type 3 | Double reflection around ±2: ridged, terraced |
| 3 | Surf XY | Reference Mandelbulber Amazing Surf: X/Y only |
| 4 | Tetrahedral + Box | Sierpinski mirror symmetry |
| 5 | Octahedral + Box | abs + sort (Menger-style), cubic and stepped |
| 6 | Icosahedral + Box | fold into one of the 120 icosahedral mirror cells, then box |
| 7 | Polar Kaleidoscope | N angular sectors around Z, then XY box; rosettes face-on |
| 8 | Smooth Box (tanh) | `2f·tanh(z/f) − z`: box fold with rounded creases |
| 9 | Abs Shift (Kali) | `abs(z) − limit`: kaleidoscopic IFS step |
| 10 | Diagonal Box | Box fold in a frame rotated 45° about Z |
| 11 | Kali Type 2 (XY) | FoldType 2 of Kali's original Amazing Surface: `f − ‖z| − f|` on X/Y only |
| 12 | Kali Type 3 (XY) | FoldType 3 of Kali's original: `|z + f|` on X/Y only; shelves and terraces |

Kali's FoldType 1 is **Surf XY** (3). Kyma's Type 2 and Type 3 (1, 2) are different, 3D folds from earlier versions; they are unchanged.

**Hybrid Fold B** swaps in a second fold on every Nth iteration, the way Mandelbulber hybrids do.

All folds are isometries or 1-Lipschitz, so the distance estimate stays conservative; `tests/run.mjs` checks this numerically. Each A/B combination compiles to its own **specialised shader** that contains only that code. A runtime branch over all folds measured 2.1× slower even for the plain box fold, while the specialised default program is ~30% faster than v2.0. New combinations compile in the background (`KHR_parallel_shader_compile`), and the previous image stays up until the new program is ready.

## Rotations

The fold controls sit under **Folding & Space**:

- **Pre-Fold Rotation (Pre α/β/γ).** Rotates z *before* the fold, which tilts the fold planes themselves. This has the biggest effect on structure.
- **Post-Fold Rotation (α/β/γ).** The original v1 rotation, applied after scale and offset.
- **Iteration Spin (SX/SY/SZ).** Iteration *k* is rotated by spin^k, so the twist compounds with depth: spirals and vortex detail.
- **Rotations Start at Iteration.** Leaves the first N iterations unrotated, so the coarse shape stays intact while the fine detail turns.

All of these are isometries, so the distance estimate stays exact.

## Fine-tune sliders

Rotation sliders (pre/post rotation, spin, roll, orbit, panorama yaw/pitch) have an **F** chip next to **R**. Clicking it cycles through three settings:

- **F (amber).** The slider spans 1/20 of its normal range.
- **F².** The slider spans 1/200.
- **Off.** The normal range is restored.

The window is centred on the current value and re-centres each time you release the slider, so you can keep scrubbing in tiny increments without running out of track. While fine-tuning, the mouse wheel over the slider nudges by 1/100 of the window (Shift = ×10). The number box shows extra decimals.

## Render modes

**Render Mode** is at the top of the right dock. Each mode compiles to its own specialised shader, so the surface mode pays nothing for the others.

### Surface (fast)

Direct lighting, as before. The debug views and Auto-fix Cut-offs work in this mode.

### Path traced (global illumination)

A unidirectional path tracer. At each hit, one shadow ray goes to a random point on the light sphere (next-event estimation). A Fresnel-weighted choice then picks a cosine-weighted diffuse bounce or a roughness-blurred mirror bounce. Russian roulette starts after the second bounce.

- **Light sources.** Rays that escape are lit by the **environment image**, or by a sky color when there is no image, so a panorama becomes the scene's lighting.
- **Controls:** Bounces, Roughness, Metallic, Light Intensity and Size (soft shadows), Sky/Image Light, Sky Color, Trap Emission (the fractal glows where the orbit trap is small) and a Firefly Clamp.
- **Interaction.** It previews with the surface shader while anything moves, then converges once you stop. The PT shader compiles in the background.
- **Output.** Radiance is linear and is shown through the filmic tone curve. Raise **Live Max Samples** and **Export Samples** for clean stills.

### Volumetric glow

The distance field is treated as a density, `density·exp(−DE/thickness)`, and integrated front to back with emission and absorption. Solid shapes become glowing shells, and "dust" settings (where the DE plateaus and rays get stranded) become luminous clouds instead of cut-off surfaces.

- Empty space is skipped by stepping in proportion to the DE.
- **Light Shading** adds cheap self-shadowing toward the light.

## Cut-off surfaces (black gaps where the fractal should be)

A ray that uses every **Max Ray Step** without reaching the surface is drawn as background. With some settings, especially pre-fold inversion on every iteration, the orbit never escapes. The distance estimate then plateaus just above the hit threshold, so rays crawl forward in tiny steps and get stranded.

- **Iteration → Auto-fix Cut-offs** probes your current view on the CPU and lowers **Surface Detail** until rays converge.
- **Debug View → Miss Reason** shows each ray's fate: green = hit, red = ran out of steps, blue = passed Max Distance.
- If you see **red**, lower **Surface Detail** (most effective), raise **Max Ray Steps** (up to 1024), raise **Step Factor** (> 1 risks overshoot), or turn on **Shade Stranded Rays as Surface**.
- If you see **blue** (cut off with distance), raise **Max Distance**.
- **Spherical Inversion → DE Scale Limit** sets how far the inversion's derivative is trusted. Raising it never overshoots, but it marches more slowly near the inversion centre.

## Tone curve

**Color & Lens → Tone Curve** chooses between **Legacy**, the original look, and **Filmic (ACES)**. Path tracing always uses Filmic.

## Amazing IFS (variant 10)

Mandelbulber's *Amazing IFS* (fractal_amazing_ifs.cpp; formula by Kali, features by DarkBeam) is Amazing Surf Mod 4 with three additions. Kyma follows its iteration order exactly:

1. Optional per-axis **Pre-Fold Abs**, then the **Pre-Sphere Offset**, then an optional **Polyfold** (N sectors, Y mirrored).
2. The box fold. X and Y always fold; Z folds with **Fold Z Axis Too**. Mandelbulber's default fold limit is 0.5.
3. The **IFS fold**, per axis: *Mirror + shift* (z = |z| − offset), *Shift only* (z − offset) or *Off*. This is what turns the surf into clustered, symmetric sculptures.
4. The **Post-IFS Offset**, then the sphere fold with additive scale (Scale, Min R, Scale Vary, DE Offset), then rotation.
5. **Add c** is off by default, as in Mandelbulber, so the formula builds one bounded object rather than an endless sheet. Turn it on to add the pixel or Julia seed.

**Smooth DE (min over iterations)** is Mandelbulber's custom DE (`aux.dist`): the smallest |z|/DE seen from **Smooth DE From Iteration** onwards. Starting at 2–4 lets the large early surfaces win, which gives solid, glossy shells instead of fine lace. Starting at 0 gives the plain bounding box.

Its built-in sphere inversion is the **Mandelbulber Inversion** in the Spherical Inversion panel, which now works with every formula (see below). The test suite includes a line-by-line JavaScript port of the Mandelbulber C++ and checks Kyma's distance estimate against it at 480 random points, both linear and smooth DE, to 1e-7. The GPU shader matches the CPU version within 1%.

**Color Source → Fold amounts (continuous)** is Mandelbulber's extended aux colour for the surf family:

- each box-fold reflection adds **Box-Fold Color** × (|z| − 1);
- each sphere-fold pass outside Min R adds **Sphere-Fold Color** × (r² − Min R²)/100.

Because the sum varies smoothly over a surface, a banded gradient (Circus Stripes, Awning Teal …) wraps the shells in stripes. Keep **Color Iterations** low (3–6) so the stripes follow the big shapes.

Presets: **Striped Shells**, **Ribbon Bowl** and **Ring Reliquary** in the *Amazing IFS* section of the dropdown.

## Spherical inversion: two kinds

The *Spherical Inversion* panel has two independent inversions, and both work with every formula:

| | Kyma inversion (**Enable Inversion**) | **Mandelbulber Inversion** |
|---|---|---|
| Maths | z′ = c + (z − c)·R²/\|z − c\|² about centre c | z += O; z *= G/\|z\|²; z += A − O; z *= S: inversion about −O with radius² G, then shift A and scale S |
| When | Every iteration, Pre-Fold or Post-Fold | Iterations From … Until (default only the first) |
| Strength | Amount blends with the original | Always full |
| Derivative | Capped at DE Scale Limit | Exact, like Mandelbulber |

In each iteration the Kyma Pre-Fold inversion runs first, then the axis order and pre-rotation, then the Mandelbulber inversion, then the formula. For Amazing IFS this is exactly where Mandelbulber puts it, so imported files are unchanged.

## Wave Warp (all formulas)

Kyma (κῦμα) is Greek for *wave*, so the formula loop has a wave stage. It is
placed like the Mandelbulber inversion: once per iteration, after the axis
order, pre-rotation, spin and Mandelbulber inversion, and before the formula.
It runs only for iterations [From Iter, Until Iter), and works with every
variant.

| Shape | What it does to z each iteration |
|---|---|
| Ripple | scales z by 1 + A·sin(F·\|z\| + φ): concentric shells |
| Sine Shear | x += A·sin(F·y + φ), y += A·sin(F·z + φ), z += A·sin(F·x + φ) |
| Wave Fold | blends each axis toward sin(F·x + φ)/F, a soft periodic fold (blend = \|A\|·weight) |
| Twist Wave | rotates XY by A·sin(F·z + φ): a twist that sways along Z |
| Gyroid Wave | adds A·sin(F·x + φ)·cos(F·y) (cycled over axes): a gyroid lattice |
| Interference | adds A·sin(F·x + φ)·sin(F·y + φ)·sin(F·z + φ): three standing waves |

- **Phase** shifts the wave. Keyframe it in the sequencer (it interpolates
  linearly, so 0 → 6.283 is one full cycle) to make the waves flow.
- **Phase Shift per Iteration** adds to φ each iteration, so deeper iterations
  are out of step with shallower ones.
- **Axis Weights** scale each axis for Shear, Fold, Gyroid and Interference.
- The distance estimate is kept safe: dr is multiplied by a bound on the
  warp's local stretch, so rays don't overshoot. The tests check this bound
  numerically for every shape, and check GPU against CPU.
- Large amplitudes on early iterations can tear a shape apart. Start around
  A = 0.05–0.2 and Until Iter = 2–3.
- Presets: the **Kyma Waves** group (Gyroid Tide, Rippled Chalice, Liquid
  Shear, Rippled Reliquary, Wave-Striped Shells).

## Extra lights (Light 2, Light 3)

Two optional lights in **Atmosphere & Light**, below the main light. Each has
on/off, position (LX / LY / LZ), **Colour**, **Intensity**, **Casts Shadows**
(needs Soft Shadows on; the ground uses its own Ground Shadows switch) and
**Follows Camera** (position is then an offset from the camera, like the
main light's headlight mode).

They light everything the main light does:
- **Surface mode:** fractal, materials and the ground.
- **Volumetric glow:** the haze around each light takes its colour.
- **Path Traced mode:** each light gets its own shadow ray (next-event
  estimation).
- **Volumetric mode:** the lights tint the glow.

Unlike the main light, whose colour only tints highlights in Surface mode,
the extra lights colour both diffuse and specular light. Use them as warm/cool
rim and fill lights.

The extra-light code is compiled in only when Light 2 or Light 3 is on, so
scenes without them use exactly the classic shader. If a GPU can't build the
extra-light program, Kyma says so and turns them off.

## Click tools

**View › Click Tools › Click on View** sets what a plain click on the image does (a drag still orbits; a click is a press and release that moves 4 px or less):

- **Place Main Light / Light 2 / Light 3:** the light moves to the clicked surface point, lifted off it along the surface normal by **Light Distance from Surface** × the camera's distance to that point (0.3 = close rim/fill light, 1–2 = broad light). Placing Light 2 or 3 also switches it on. If the light **Follows Camera**, the position is stored as the matching camera-relative offset, so it stays put on screen as you orbit.
- **Zoom ×2 into Point:** the orbit target jumps to the clicked point and the distance halves; the camera stays where it is, so the clicked detail moves to the centre. Below distance 0.05 Deep Zoom switches on by itself.

On touch screens a tap is a click. While a light tool is active, small coloured markers show where each light sits on screen. Every placement can be undone with Ctrl+Z.

## Repetition / arrays

The **Repetition / Arrays** panel (right dock) repeats the object:

- **Grid:** copies at ± **NX / NY / NZ** cells (0 = one layer, 2 = 5 copies along that axis) with **SX / SY / SZ** spacing between centres.
- **Ring:** **Copies** around a circle of **Radius** about **Ring Axis**. **Copies Turn with the Ring** rotates each copy to face outward; off keeps them all facing the same way.
- **Per-copy variation:** **Rotation Variation** (random axis, up to ± that many degrees), **Scale Variation**, **Colour Variation** (offsets the gradient per copy) and **Variation Seed**. Mutation and Evolve also vary these.

Each copy is its own exact fractal, cut at the walls of its cell (grid) or sector (ring). Amazing Surf itself is an endless sheet in X/Y, so its copies overlap and you'll see the cut faces. Repetition looks best with compact shapes (most Kyma Originals, IFS, Klein and scenes with a small Fold Limit), or with the spacing set larger than the object. The repeated program is compiled only when repetition is on.

## Deep zoom

With **View › Deep Zoom (pixel-sharp close-ups)** on, the surface threshold, normals and ambient occlusion follow the pixel size instead of fixed world sizes, so detail stays sharp to about ×10⁵. **Add Iterations as You Zoom** adds about one formula iteration for every halving of the distance below 5 (×1 = one per halving, capped at 250), because finer detail needs more iterations to appear. The HUD shows the zoom, the iteration count actually used and a precision tag:

- **precision OK:** float32 resolves the view.
- **near float32 limit:** the pixel size is approaching the float32 spacing at that position, so expect some grain.
- **beyond float32: blocky:** WebGL1 has no double precision. Past roughly distance 1e-5–1e-6 (lower near the origin, higher far from it) the image breaks into blocks. Going deeper would need emulated double precision through every iteration, which would make the shader many times slower.

**Click on View › Zoom ×2 into Point** is the quickest way to dive. Kyma offers Deep Zoom the first time you get closer than 0.02.

## Kyma's own formulas (variants 11–15)

Five formulas that aren't in Mandelbulber. Each keeps the Amazing Surf
skeleton (scale vary → X/Y box fold → sphere fold → C-Mult → rotation → +c,
bailout 100) and changes the sphere fold or what follows it. With its control
at the neutral value, each reduces to Mandelbulber Amazing Surf (tested).

| Formula | What changes | Controls |
|---|---|---|
| **Loxodromic Surf** | Inside the fold, z also turns about X, then Y, then Z, each by its own Twist × ln(1/r²). The inversion becomes a loxodromic (spiral) Möbius map: shells coil like nautilus and ammonite. | Spiral Twist TX / TY / TZ |
| **Torus Surf** | The fold measures and scales the offset from a **ring** instead of a point: ρ' = R + k(ρ − R), height' = k·height. Tubes, handles and rings where Amazing Surf makes bubbles. Rings around X, Y and Z can be on together, each with its own radius. They fold in that order and the last ring that's on carries the Amazing Surf scale, so one ring alone is the single-ring fold and no rings is the plain sphere fold. | Ring X / Y / Z (on), RX / RY / RZ |
| **Ellipsoid Surf** | The fold's radius is measured in stretched space, so its boundaries are ellipsoids. Directional growth: horns, stalactites, wind-blown shapes. | EX, EY, EZ |
| **Vortex Surf** | After each fold, twists about X, then Y, then Z, each by its own Vortex Twist × ln(ρ) + Twist per Height × height, so every level of detail winds into logarithmic spirals. | Vortex Twist TX / TY / TZ, Twist per Height HX / HY / HZ |
| **Gyroid Surf** | After the box fold, space is also reflected across the sheets of a gyroid (±Fold Limit from g = 0), the way the box fold reflects across flat walls. | Gyroid Frequency, Gyroid Fold Limit |

**Distance estimate.** Each iteration's step reports `fac`, a bound on how
much it can stretch space, and the derivative runs as dr = dr·fac + 1. For
these formulas `fac` is the exact largest stretch, not an approximation:

- **Sphere fold, all five:** the largest singular value of k·I + z⊗∇k, in
  closed form. This is also exact when Influence ≠ 1, where Amazing Surf
  itself only approximates.
- **Torus:** per ring, the larger of the meridian stretch and the
  ring-tangent stretch |ρ'|/ρ.
- **Loxodromic and Vortex:** the twists add at most
  1 + 2(|TX| + |TY| + |TZ|) and a factor 1 + |T| + |H|·ρ per axis
  respectively.
- **Torus with several rings:** the ring folds' bounds multiply.
- **Gyroid:** the analytic Jacobian of the sheet reflection, from the
  gyroid's Hessian, with its largest eigenvalue taken in closed form.

The tests sample hundreds of points per formula and setting and find the real
stretch never exceeds `fac` (worst ratio 1.0000). The GPU matches the CPU.
Gyroid reflection stretches space strongly near curved sheets (often 3× or
more), so Gyroid Surf marches more slowly than the others. Raise Fold Limit
or lower the frequency if it gets slow.

**Twist per Height** shears space by |H|·ρ, which grows with distance from
the axis, so it collapses the distance estimate quickly. Keep it small
(≲ 0.3 on one axis, ≲ 0.05 when other axes also twist) or the surface turns
to dust.

Scenes saved with v2.17.0 used a single Axis selector. They convert on load
(projects, keyframes, links and discovery strings) to the matching axis's
controls and render exactly as before (checked against v2.17.0's code).

Only programs for these formulas contain their code. Variants 0–10 compile
to exactly the same shaders as before.

## Kali's original Amazing Surface (Fragmentarium)

Kali's `amazingsurface.frag` (Fragmentarium examples, *Kali's Creations*, in [3Dickulus/FragM](https://github.com/3Dickulus/FragM)) is the formula Kyma's Classic engine grew from. v2.23.0 adds the parts Classic was missing, so his scenes load exactly:

- **Pre-Translation (TX, TY, TZ)** (Folding & Space, Classic only): an offset added after the fold and before the sphere fold.
- **Kali Type 2 (XY)** and **Kali Type 3 (XY)** fold types (above).
- **Distance Estimate** (Fold Type, Classic only): *Kyma* `|z| / 2dr` (default, unchanged), or *Kali* `(|z| − |S−1|)/dr − |S|^(1−N)`, the Mandelbox-style estimate from his file. Kali's is about twice as large, so use it with a Step Factor near 0.5. The `|S|^(1−N)` term assumes |Scale| > 1 and is dropped otherwise.
- **Kali's Amazing Surface (Fragmentarium)** preset group: all 8 presets from his file, converted exactly (fold type, fold values, Pre-Translation, Scale, MinRad², Julia, rotation, iterations, his distance estimate with his FudgeFactor as Step Factor, camera with FOV and up vector, background colour). `tests/run.mjs` checks Kyma's distance estimate against a direct port of Kali's code; they agree to about 1e-12. Colours are Kyma's own, because Fragmentarium's X/Y/Z/R orbit-trap colours don't map onto a gradient.

## Brad's scenes

Saved projects added as presets (**Brad's scenes** in the dropdown). A preset
can name a procedural sky (`env`), loaded with it: **BS 1** (Amazing Surf M3D
variant, Julia, Mandelbulber inversion, Brushed Metal texture with bump,
Sunset sky, tilted stone ground).

## Mutation grid

**▦ Mutation Grid** (footer, under Evolve) fills the viewer with the current
scene as the **parent** (outlined: centre of a 3 × 3, top-left of a 4 × 4)
and its mutated children, each rendering live in its own tile, like
JWildfire's mutation window.

- **Click a child** to make it the parent; a new set of children appears.
  Keep clicking to breed toward something you like.
- **Click the parent** (or **⟳ Re-roll**) for a fresh set of children.
- **↶ Back** returns to the previous parent. Every pick is also on the main
  Undo stack.
- **Strength** sets how far each child strays (Evolve's mutation size).
- **Lock colour** keeps the gradient offset fixed so only the shape changes.
- **✓ Done** or **Esc** closes the grid and keeps the current parent.

Children come from Evolve: 3–5 random changes to parameters that are active
in the current scene. Wave Warp, material key and texture scale join the pool
when they're switched on. Each child is checked on the CPU first, and one
that puts the camera inside the surface or shows no surface is re-drawn (up
to 6 tries). Hover over a tile to see which parameters changed. The main
viewer pauses while the grid is open. Path-traced scenes preview in surface
mode in the tiles.

## Materials & textures

Everything in this panel is off by default. When off, the shading is exactly
the classic one: the material code isn't even compiled in. Turning on
materials, a texture or crease tint builds a separate program (a short
compile the first time). If a GPU can't build that program, Kyma says so,
switches materials, texture and crease off, and keeps rendering.

### Material slots

**Enable Materials** gives the surface up to three material slots (A, B, C).
**Assign Slots By** picks what decides which slot a point gets:

| Key | Slot changes with |
|---|---|
| Single | slot A everywhere |
| Fold Count | the number of box/sphere folds (Amazing Surf's stripes) |
| Orbit Trap | how close the orbit came to the origin |
| Colour Index | position in the gradient, so slots follow the colour bands |
| Crease Depth | crevices vs. ridges |
| Height | world Y |
| Facing Up | surface direction (try "snow" on upward faces) |

The key is multiplied by **Key ×**, shifted by **Key +**, wrapped
into 0–1 if **Repeat Bands** is on, then split at **A | B** and **B | C**
with **Band Softness**.

Each slot has a **Type**, a **Tint** (and **Mix**: 0 = keep the gradient
colour, 1 = tint only), **Rough** and an **Amount (by type)** whose meaning depends on
the type:

| Type | Amount |
|---|---|
| Standard | shine (extra gloss) |
| Metal | metalness: coloured reflections, no diffuse |
| Glass | transparency: refracts (Glass Index of Refraction) and crosses the solid. In Surface mode you see the background / environment through it; Path Traced mode follows the ray into the scene behind |
| Iridescent | film thickness: thin-film interference (soap bubble / oil slick) colours that shift with viewing angle |
| Glow | intensity: light from inside the surface, strongest at grazing angles |

Metal, glass and iridescent show best with an **Environment** image (they
reflect it). Without one, they reflect a soft studio gradient made from the
background and light colours. Glass on a thick solid can't be crossed in a
reasonable number of steps, so it shows the dimmed background straight
through. It looks most like glass on thin shells and ribbons. All types also
work in Path Traced mode, with real refraction and film reflections.
Volumetric mode ignores materials.

### Crease colour

**Crease Tint** colours crevices, with or without materials. It measures how
much the free space a little way off the surface falls short of what the
local DE slope predicts. This cancels the DE's under-estimate, which plain AO
reads as occlusion everywhere. **Radius** sets the crease size. It grows with
distance, so creases read the same near and far.

### Texture

**Texture** = Colour, Bump, or Colour + Bump, with or without materials.

- **Image**: seven tileable procedural textures (Marble, Cells, Rust, Brushed
  Metal, Bark, Lava Cracks, Stone; no files needed) or **Loaded Image**. Load
  any image with **Load Texture Image…**. It's kept for the session but not
  saved in projects or discovery strings.
- **Mapping**:
  - **Surface (seamless triplanar)**: the image is projected along X, Y and
    Z and blended by the surface direction (**Seams**). There is no UV
    seam anywhere, and it's attached to the fractal's own frame, so it moves
    with Object Transform.
  - **Fractalized orbit (Mandelbulber)**: Mandelbulber's "texture
    fractalize". From iteration **From It** on, the first orbit point
    within a cube of half-size **Cube** around the start point becomes
    the texture coordinate (planar: u = −x·scale − offset X,
    v = y·scale − offset Y). The texture repeats with the fractal's
    self-similarity. This is what Jorge's scenes use.
- **Blend**: Multiply (Mandelbulber's rule), Overlay, Replace, Screen;
  **Colour** sets how much.
- **Apply To**: all slots or a single slot.
- **Bump**: perturbs the normal from the texture's brightness, measured over
  about 1.5 pixels, so it reads the same at any zoom.
- **Blur**: picks a coarser mip level.

### Importing Mandelbulber textures

A colour texture in a .fract file (material 1) now comes across:
fractalized or surface mapping, scale (1/scale X), centre, cube size, start
iteration and intensity (Multiply). The image itself lives on the author's
disk, so the import note names the file. Load it with **Load Texture Image…**
to match the render. Until then Marble stands in. The four built-in batjorge
presets stay texture-free.

## Mandelbulber import & batjorge scenes

**Import Mandelbulber Settings…** (Presets panel) loads a Mandelbulber 2 settings file (`.fract`, or the `.txt` that pastebin exports) whose formula is a single **Amazing IFS** (id 239) or **Amazing Surf Mod 1** (id 77).

Imported exactly:
- every formula parameter, including Amazing IFS's built-in sphere inversion and its iteration ranges;
- *don't add c constant*;
- the iteration count (up to 250);
- fractal position / rotation, which become the Object Transform;
- the camera: eye, target, roll and vertical field of view;
- Mandelbulber's 3.0 cap on each ray-march step (**Max Step**) and its DE factor.

The test suite carries a line-by-line JavaScript port of the two Mandelbulber formulas and of its distance loop (`tests/mb_reference.mjs`, written against the C++ and not against Kyma). It checks each bundled file at 150 points to within 1e-13, and checks the camera exactly. On the GPU the imported scenes match the CPU to under 0.001%.

Approximated, with a dialog listing each one after import:
- image-textured materials use the material's colour gradient, as the *Imported (Mandelbulber)* gradient;
- HDR skies become a sky colour;
- the first water or plane primitive becomes the ground plane, with the world rotated so that plane is level and the camera is above it;
- the main light uses its direction only;
- DOF and fog are approximated.

Spheres and other primitives, hybrids and other formulas are not imported.

The dropdown's **batjorge.com · Mandelbulber scenes** section holds four scenes by Jorge (batjorge, https://fractal.batjorge.com), included with his permission: **Voyager**, **Cuentos**, **Amrand** (Amazing IFS) and **Una de Setas** (Amazing Surf Mod 1). His original files are in `presets/batjorge/`. The forms and framing are his; the surfaces differ, because his colours come from photo textures and HDR skies that aren't part of the files.

These scenes run 250 iterations, as in Mandelbulber, so expect them to be slower than the other presets.

## Reset buttons

Every slider, dropdown and colour has a **↺** button beside its value that sets it back to its default (0 for most offsets and rotations). The button is dimmed while the value is already at the default.

## Ground plane

A horizontal plane at **Height** that the fractal stands on (right dock, *Ground Plane*). It is a separate surface in the ray march, not part of the formula, so it changes nothing about the fractal's shape, colour or distance estimate. It receives the fractal's shadows (**Receives Shadows**) and contact darkening (Surface AO).

| Ground | What it is |
|---|---|
| Matte | Plain colour, for a studio floor or shadow catcher |
| Grass | Two-colour patches with blade streaks, on rolling hills (**Terrain**) |
| Sand | Dunes with wind ripples and grain |
| Rock | Lumpy rock with cracks |
| Water | Wave normals (**Waves**), Fresnel reflection of the fractal and sky, sun glint |
| Mirror | Flat reflection, tinted by Color |
| Checker | Studio tiles (**Texture Scale** = tile size) |

- Picking a type in the panel loads its starting colours and terrain (Ctrl+Z undoes it).
- **Place Under Fractal** finds the bottom of the object in view and sets the plane just above it, so the base sits slightly sunk in.
- **Horizon Haze** blends the ground into the sky (or the panorama) with distance, so there's no hard edge where Max Distance ends.
- Fine detail (blades, grain, tiles) fades out with distance to avoid shimmer.
- In **Path Traced** mode the ground is a real material: diffuse for the textures, a rough mirror for Mirror (Reflectivity = metalness, Blur = roughness) and a Fresnel dielectric for Water. It bounces light onto the fractal.
- In **Volumetric** mode the glow stops at the ground, which shows behind it.

**Plane Orientation** tilts the plane (**Tilt X / Tilt Z**, ±45°) about the point under the origin, at **Height**. **Spin** turns the texture and terrain, and **Slide X / Z** moves them across the plane, which is useful for finding a nicer patch of dunes or waves. **Level Plane** zeroes all five.

## Object transform

The *Object Transform* panel (right dock) moves the fractal itself: **Position** X/Y/Z, **Rotation** (pitch, yaw, roll in degrees) and **Object Scale**. The camera, light and ground don't move.

- The formula is evaluated in the object's own frame. Rotating and moving keep the distance estimate exact, and scale multiplies it back out, so the shape, colours and cut-off behaviour are unchanged. The test suite checks DE(pos + s·R·q) = s·DE(q), and the GPU matches the CPU to 0.0001%.
- **Drop onto Ground** moves the object up or down so its base sits just into the ground plane, leaving the plane where it is. **Place Under Fractal** in the Ground panel does the reverse and moves the plane. **Reset Object** returns to the origin.
- Every transform value can be keyframed, so the sequencer can turn an object on a still plane, or hold the object while the plane tilts.

These are procedural textures, not geometry: grass has no individual blades, and water doesn't refract. Pair the ground with an environment panorama for a sky.

## Gradients

The surface colour comes from a gradient indexed by the orbit trap. **Gradient** has 27 built-ins plus **Custom (5 colors)**:

- **Original eight** (Cosmic Neon … Ice & Fire): the v1 cosine palettes, rebuilt exactly (within 1/255), so old projects and discovery strings look the same.
- **Perceptual maps**: Inferno, Magma, Viridis, Twilight.
- **Warm**: Sunset Strip, Lava, Blood Moon, Copper.
- **Cool / natural**: Ocean Depths, Aurora, Emerald, Rust & Teal.
- **Neutral**: Chrome, Bone, Ink Wash.
- **Bright**: Spectrum, Vaporwave, Candy, Pastel Dream.

- **Stripes & ornament** (v2.9): Circus Stripes, Awning Teal, Lime Ribbon, Candy Cane, Orange Sash (hard-edged bands), Gilded Filigree, Moss & Gold, Shell Pink.

**Color Source** chooses what indexes the gradient:

- *Orbit trap* (default): the closest the orbit comes to the origin, which gives smooth colour flow.
- *Fold count (stripes)*: each box-fold that actually reflects a component adds **Box-Fold Color**, and each sphere-fold that rescales adds **Sphere-Fold Color** (half for the middle zone). This is the idea behind Mandelbulber's extended "aux colour". The count is constant over each region, so a banded gradient gives crisp stripes and segments. **Color Iterations** counts only the first N iterations: 2–5 gives broad regions, and more gives finer, busier detail.
- *Trap + folds*: both added together.
- *Fold amounts (continuous)*: how far each fold reflected, not just whether it did (see Amazing IFS). This gives smooth stripes.
- *Exp smoothing* (v2.23.0, from the Organon engine): sums `exp(−1/|r²ₙ − r²ₙ₋₁|)` over the first **Color Iterations** iterations, with r² the value the sphere fold tests (Kali's `KboxExpSmooth.frag`). Iterations where r² barely changes add almost 0 and big jumps add almost 1, so the colour follows how the sheet curls, in soft continuous bands. **Smoothing Colour ×** sets how fast it runs through the gradient. It compiles in only while selected.

Multi-stop gradients are blended in OKLab, so transitions keep even brightness instead of going muddy midway. Controls:

- **Gradient Offset**: slides the colours along the surface (was Color Phase).
- **Gradient Repeat**: how many times the gradient cycles across the same structure.
- **Wrap**: *Repeat* jumps from the last colour back to the first; *Mirror* runs there and back with no seam; *Auto* mirrors gradients that don't loop (Inferno, Lava…) and repeats the ones that do.
- **Reverse**, **Gradient Hue** (a rotation around the grey axis, so brightness holds) and **Gradient Saturation**.
- **Custom**: five colour stops, looping.

**Iris library** (v2.24.0, from the Organon engine): **Iris Library…** opens the shared gradient picker from
[Iris](https://snicker02.github.io/Iris/). It lists the gradients you saved in Iris plus Iris's built-ins and its
6,000+ community gradients (Lea Wiggins, RK, Jane's Jux, C-91, Tatasz, Visions of Chaos and more). **🎲 Random**
picks one at random from the whole library. Choosing *Iris library* in the Gradient menu with nothing picked opens
the picker too. The picked gradient's 256 colours are stored in the scene, so projects, presets, discovery strings
and keyframes keep rendering the same offline, or after the gradient is edited or deleted in Iris. Iris gradients
don't loop, so *Auto* wrap mirrors them; set **Wrap** to *Repeat* for the plain first → last sweep.

The strip under the dropdown shows the actual gradient after every modifier; click it to step to the next one. Offset, Repeat, Hue, Saturation and the custom stops all animate in the sequencer.

## Environment

The **Environment** group sets the background in one of three modes: a **Solid Color**, a **Backdrop** (an image cover-fitted to the view) or a **Panorama** (an equirectangular 360° sky with yaw and pitch).

- **Image-based lighting.** Fresnel reflections and image-tinted ambient light are applied to the surface. Fog can take the image color.
- **Built-in images.** Studio, Sunset, Nebula and Aurora are generated procedurally, with no image files.
- **Your own images.** Use **Load Image…** or drop an image on the viewer. 2:1 images load as panoramas; any other shape loads as a backdrop.
- **Projects.** Saved projects embed uploaded images (JPEG) and remember presets by name. Discovery strings carry the settings but not the image.
- **Blur and tiling.** Images are normalised to a mipmapped power-of-two texture. Blur uses explicit LOD via `EXT_shader_texture_lod` where available, which avoids a mip seam where the panorama wraps.

## Files

```
index.html          docked three-column shell (styles: core/css/style.css)
main.js             entry point: installs the formula, then loads the Organon app shell
formula/            Kyma's formula module (the Organon contract, see core/README.md)
  index.js          the formula object: names, presets menu, hooks
  params.js         left-dock parameter schema (surf variants, folds, inversion, wave warp, iteration)
  glsl.js           formula uniforms, fold bodies, mapLocal(); spec → specialised program
  uniforms.js       formula uniforms + program-spec data from the state
  de.js             CPU port of mapLocal (autofocus, Rebirth, tests)
  presets.js        biomes, Mandelbulber variant defaults / descriptions, Rebirth geometry, legacy migration
  mbimport.js       .fract import of Amazing IFS / Amazing Surf Mod 1 (the scene part is Organon's)
  ui.js             surf-variant description, Load Variant Defaults, fold descriptions
core/               Organon engine (git submodule): renderer, camera, scene params, UI, sequencer,
                    export, video, .fract scene import …  — see core/README.md
presets/batjorge/   Jorge's Mandelbulber settings files (the batjorge.com presets)
tests/run.mjs       node logic tests      (npm test)
tests/browser.mjs   headless-GPU checks   (dev only, needs Playwright)
tests/lib.mjs       the formula on the engine, under the names the tests use
tests/mb_reference.mjs  Mandelbulber formula ports used by the import tests
```

Adding a formula parameter takes three steps:
1. Add one line to `formula/params.js`.
2. Add its uniform in `formula/uniforms.js`.
3. Declare it in `UNIFORMS` (`formula/glsl.js`).

Scene and output parameters (right dock) live in Organon, in `core/engine/params.js`.

To add a fold to the classic engine:
1. Append its GLSL body to `FOLD_GLSL` (`formula/glsl.js`).
2. Add the matching case to `applyFold` in `formula/de.js`.
3. Add its name to `FOLD_NAMES` (`formula/params.js`).

The tests check that the GPU and CPU versions agree and that the fold is 1-Lipschitz.

## Controls

| Input | Action |
|---|---|
| Left drag | Orbit |
| Right drag / wheel / pinch | Dolly |
| Middle drag | Pan |
| WASD, Q/E, Shift | Fly the orbit target (Shift = sprint) |
| Double-click / F | Autofocus depth of field under the cursor / centre |
| Click (no drag) | View › Click on View: place a light or zoom ×2 into the point |
| K / Space / Esc | Add keyframe / play–stop / stop |
| `[` / `]` / H | Toggle left dock / right dock / all UI |
| Ctrl+Z / Ctrl+Shift+Z | Undo / redo |

On touch screens: one-finger drag orbits, pinch dollies, two-finger drag pans and double-tap autofocuses. With a Click on View tool active, a tap is a click (place a light or zoom), and double-tap autofocus is off until Click on View is back on Orbit only.

## Rendering & export

- **Progressive.** It renders one sample per pixel while you interact, then accumulates for anti-aliasing and converged depth of field up to **Live Max Samples**. After that the GPU goes idle.
- **Save Image.** Renders 512² tiles × N samples, with pacing so no single draw can trigger the Windows TDR watchdog. Supports viewport, 1080p, 1440p, 4K and 8K.
- **Video & Frames Export panel** (right dock). These settings drive both Record Video and Render PNG Frames; a summary line shows exactly what the next recording will be.
  - **Record Mode.** *Offline (frame-exact)*, the default, needs 2+ keyframes: every frame is fully rendered (tiled, **Samples / Frame**), then encoded with the browser's WebCodecs encoder and packed into MP4 or WebM by Kyma's own muxer. Timestamps are exact, so the video plays at the right speed however long each frame took — this is the mode for 4K and clean path-traced or volumetric animation. *Real-time* records the viewer as it plays (1 sample per moving frame). With 2+ keyframes it rewinds, records one pass (Once), one cycle (Loop) or there-and-back (Ping-Pong) and stops by itself; with none it records the live view until Stop Rec. Offline without keyframes falls back to real-time.
  - **Resolution.** *As Save Image* (follows the dropdown beside Save Image), Viewer, 720p, 1080p, 1440p or 4K. Sizes are rounded to even numbers for the encoders. Real-time resizes the drawing buffer to the chosen size (letterboxed on screen while recording) and is capped at 1440p — a sustained 4K live capture of this shader is what reset GPU drivers in v1.
  - **Frame Rate** 24 / 30 / 60. **Quality** Draft / Good / High / Maximum = 0.05 / 0.1 / 0.2 / 0.4 bits per pixel per frame (1080p30 High ≈ 12 Mb/s, Maximum ≈ 25 Mb/s). **Format** MP4 (H.264) or WebM (VP9); if the browser can't encode the chosen one at that size, the other is used and you're told.
  - Cancelling an offline render offers to save the frames finished so far as a video.
- **Render PNG Frames.** The same frames as an offline recording, saved losslessly as a zip of PNGs. Assemble it with:
  `ffmpeg -framerate 30 -i frame_%05d.png -c:v libx264 -crf 14 -pix_fmt yuv420p out.mp4`

## Testing

```
npm test                                  # logic: schema, camera, DE, folds, sequencer, codec, zip,
                                          # and glslangValidator over all 132 fold programs
python3 -m http.server 8000 & node tests/browser.mjs
```

`tests/browser.mjs` checks:
- GPU vs CPU distance-estimator parity for every fold and hybrid;
- that the exporter matches the live render;
- dock layout geometry;
- the UI wiring and the downloads.

## Credits

- **Kali** for the Amazing Surf formula (and the original `amazingsurface.frag` presets, from the [Fragmentarium examples](https://github.com/3Dickulus/Fragmentarium_Examples_Folder)), and **DarkBeam** (Luca GN) for the features he added to it.
- **Krzysztof Marczak** and contributors for [Mandelbulber](https://github.com/buddhi1980/mandelbulber2). Kyma's surf-family formulas, Amazing IFS and the `.fract` import are reimplemented from Mandelbulber's source; the maths is ported, not the GPL code.
- **Jorge (batjorge)** for his Mandelbulber parameter files, used as presets with his permission.

## License

MIT — see [LICENSE](LICENSE).

---

Created with help from Claude AI

## Shared image shelf

The **⇄ Shelf** button opens the image shelf shared by all apps on [snicker02.github.io](https://snicker02.github.io/#shelf). It stores images in this browser only (IndexedDB), and every app on the site can read the same shelf.

- **Save current** puts the current view on the shelf.
- **Send to ↗** opens another app in a new tab with the image already loaded.
- **Load here** brings a shelf image into this app as the environment (reflections and background), the same as Load Image. Opening the app with `?shelf=<id>` does the same on start, which is how Send to works.

The shelf code lives in [`snicker02.github.io/shared/bridge.js`](https://github.com/snicker02/snicker02.github.io/blob/main/shared/bridge.js). If it can't load (for example when you're offline), the app works as before and the button is hidden.

## UI themes & export file names

- **Theme picker** (the ◐ button, bottom-left; a tab on the view edge on phones): Default, Dark, Grey, Midnight, Light, Sepia, Contrast. The choice is shared by every snicker02 app, so you only pick it once.
- **Image and video exports** are named `Kyma YYMMDDHHmm.<ext>` (png, jpg, webm, mp4…); a second export in the same minute gets ` 2` added.
- Both come from the shared `snicker-ui.js`.

## Changelog

- **3.2.1** — Credits now also name **Krzysztof Marczak**, the author of [Mandelbulber](https://github.com/buddhi1980/mandelbulber2), in the app and in this README.
- **3.2.0** — New **Photo** button: turns any fractal into a close-up photograph, with real lens blur, light glowing through thin parts and soft lights in the background. Press it again to go back to the normal view. Also new: press **Lights** in the top bar to drag the lights in the view.
- **3.1.0** — Kyma now opens in **Simple**: pick a preset by its picture, then use *More like this*, *Evolve* or *Surprise me* to grow it. **My setup** shows only the settings you tick, and **Full** has everything as before. Evolve no longer drifts out of view.
- **3.0.2** — Fix: the preset list showed white names on a white menu (Organon 1.7.2).
- **3.0.1** — Fix: the viewer was black on desktop (Organon 1.7.1: the stage collapsed to 0 px inside the kit's view). The key-hint strip no longer sits under the palettes.
- **3.0.0** — Desktop runs on snicker-kit, the shared snicker02 control system (Organon 1.7.0): every panel group is a floating palette beside the viewer, with compact fields, starred settings and search, and a standard top bar (Theme, Open project, Export at any size through the tiled multi-sample renderer, Undo / Redo, Random = Rebirth, Reset, Record Video, Shelf, Fullscreen, Help). Phones use the kit's docked view with tabs.
