# Portfolio build spec — superquadric parameter space

## Who this is for
I'm a PhD student in AI / computer vision. My research: generative AI,
multi-view pedestrian detection, object representation with superquadrics,
and occupancy map prediction with superquadrics for vehicles. Personal:
motorcycles, baking, weightlifting.

Audience for this site, in priority order:
1. Faculty and lab PIs skimming ~40 applications
2. Research recruiters at AV / perception companies
3. Researchers who found a paper and want the code

They have 90 seconds. The interactive layer must never block them.

## Core concept
Superquadrics are a family of parametric shapes controlled by two exponents.
Move through (ε1, ε2) space and one shape morphs continuously from box to
ellipsoid to cylinder to octahedron. That parameter space IS the site
navigation. Every object on the site — research subjects and personal
interests alike — is built from the same primitive family.

The thesis, stated once on the page: complex objects decompose into simple
parametric primitives. Then demonstrated, not explained.

## Stack
- Next.js (App Router) + TypeScript, static export where possible
- Three.js for WebGL, react-three-fiber optional (raw is fine, your call —
  justify whichever you pick in a comment at the top of the renderer)
- Tailwind for chrome only, never for the canvas
- KaTeX for the live equation readout
- No graph libraries, no animation libraries, no UI kits

## PHASE 0 — Scaffold
Set up the project, tokens, and a static, complete, accessible HTML version
of the entire site with zero WebGL. Header with name/role, publications list,
project pages, about page, contact. Real routes, real content, server
rendered. This is the baseline and it must remain fully usable forever.

Do not start Phase 1 until this baseline is complete and I've reviewed it.

## PHASE 1 — Superquadric renderer
Implement the parametric superquadric in a vertex shader.

Parametric form, η ∈ [-π/2, π/2], ω ∈ [-π, π]:
  x = a1 · sgn(cos η)|cos η|^ε1 · sgn(cos ω)|cos ω|^ε2
  y = a2 · sgn(cos η)|cos η|^ε1 · sgn(sin ω)|sin ω|^ε2
  z = a3 · sgn(sin η)|sin η|^ε1

Implicit form (for the on-screen readout, rendered with KaTeX):
  ((x/a1)^(2/ε2) + (y/a2)^(2/ε2))^(ε2/ε1) + (z/a3)^(2/ε1) = 1

Requirements:
- ε1, ε2, a1, a2, a3 are uniforms. Morphing must NOT rebuild geometry.
  Build a fixed (η, ω) parameter grid once as attributes; deform in GLSL.
- Signed power helper: `sign(x) * pow(abs(x), e)` with abs clamped to a small
  epsilon so ε→0 never produces NaN. Clamp ε to [0.1, 2.0].
- Compute analytic normals in the shader, not by finite differences.
- Three render modes, switchable at runtime with no reload:
  point cloud (gl.POINTS with size attenuation), wireframe, shaded mesh.
- Point cloud colored by view-space depth through a turbo or viridis colormap
  implemented as a polynomial fit in the fragment shader. No texture lookup.

Correctness matters more than looks here. My audience will check the ε values
against the rendered shape. Landmark table, verify each one visually:
  (1.0, 1.0)  ellipsoid / sphere
  (0.1, 0.1)  box
  (0.1, 1.0)  cylinder — flat top/bottom, circular cross-section
  (1.0, 0.1)  square cross-section, rounded vertical profile
  (0.5, 0.5)  rounded box
  (2.0, 2.0)  octahedron
  (2.0, 1.0)  bi-cone / spindle

Add a dev-only route at /debug/shapes rendering all seven side by side with
labels so I can eyeball correctness in one screen.

Cite Barr, "Superquadrics and Angle-Preserving Transformations", IEEE CG&A
1981, in a tooltip next to the equation readout.

## PHASE 2 — Shape pad and morph
- A 2D control pad, ε1 on one axis, ε2 on the other, log-ish scaled so the
  interesting region near 0.1–1.0 gets most of the space.
- Named landmark markers on the pad, one per site section.
- Dragging the pad drives the uniforms directly at 60fps.
- Scrolling the page also drives the uniforms, easing between landmarks.
  Scroll and drag must share one state source, never fight each other.
- Live readout in the corner: ε1, ε2, a1, a2, a3 as monospace numerals plus
  the KaTeX implicit form. Numbers update every frame; do not re-render
  React on every frame — write to the DOM node directly or use a ref.

## PHASE 3 — Composite objects
Assemble multi-primitive objects using instanced rendering — all parts of one
object in a single draw call, per-instance ε, scale, position, quaternion.

Objects, with approximate part counts:
- Pedestrian, ~10 parts (head, torso, upper/lower arms, thighs, calves).
  Tapered superquadrics. This is the direct ancestor of part-based body
  models in vision — get the proportions plausible.
- Vehicle, ~6 parts (body, cabin, four wheels as flattened cylinders)
- Motorcycle, ~8 parts (two wheels, fuel tank, seat, engine block, forks,
  headlight)
- Dumbbell, 3 parts (two flattened cylinders, one thin cylinder bar)
- Bread loaf, 1–2 parts (rounded box, ε≈0.5, scaled wide and short)

Transitions between single primitive and composite must be animated —
parts split out from the parent shape and travel to their positions.
Store each object as a JSON file of part parameters so I can tune them
without touching code.

## PHASE 4 — Navigation, both halves drawn from my research
**BEV panel (top left).** A bird's-eye-view occupancy grid acting as the
site map. Cells filled by section. Current position marked with a heading
indicator. Use the actual camera position projected to the ground plane —
not a hand-placed dot. Click a cell to travel there.

**Camera strip (bottom).** Four small viewports, each a different camera pose
on the same scene, rendered live and synchronized. Each view is partially
occluded, so no single view shows the whole object. Click one and the main
viewport interpolates to that pose over ~600ms. Hover one and draw its
frustum into the main viewport as thin lines.

Render the four strip views efficiently — scissor test on a single canvas or
render targets, not four separate WebGL contexts.

## PHASE 5 — Content
Placeholders to replace — ask me for these before writing copy, don't invent:
  Name, institution, advisor, one-line positioning statement
  Publication list with venues, years, links, BibTeX
  Project descriptions and repo links
  Contact and CV PDF

Section-to-landmark mapping:
  Publications → box (0.1, 0.1)
  Multi-view pedestrian detection → composite pedestrian
  Occupancy prediction → composite vehicle + BEV grid
  Generative AI → octahedron (2.0, 2.0)
  Motorcycles → composite motorcycle
  Baking → bread loaf
  Lifting → dumbbell

## PHASE 6 — Hardening
- Sticky utility bar, always visible: CV (PDF), Google Scholar, GitHub,
  email. Never occluded by canvas, never behind an interaction.
- `?text=1` renders the Phase 0 static version.
- Full keyboard navigation. Tab through landmarks, Enter to select, arrow
  keys nudge the shape pad. Visible focus rings.
- `prefers-reduced-motion`: freeze the morph, keep the pad functional,
  disable all camera easing.
- No WebGL2 → automatic fallback to the static version, with a note.
- Mobile: canvas at reduced resolution, camera strip collapses to a swipe
  carousel, shape pad becomes two sliders. Touch targets ≥44px. The word
  "click" must not appear in any UI string.
- Per-page OG tags with a static preview image per publication.

## Design tokens — deliberately NOT the dark-neon default
  --paper:  #F6F4EF   page background
  --ink:    #14130F   primary text
  --ink-2:  #5A574E   secondary text
  --rule:   #D9D5CB   hairlines, 0.5px
  --accent: #B4402A   single accent, used sparingly
Point clouds carry all other color via the depth colormap. No other palette.

Type: one geometric sans for headings, one mono (JetBrains Mono or similar)
for parameters, code, and equations only. Body text is the sans. Nothing
above 32px. Generous line height. This should read like a well-set paper,
not a creative agency site.

Hard bans: dark space backgrounds, starfields, glow, bloom, neon, particle
effects, "explore →" pills, blurred nodes, gradient text. If a decision
would make this look like an average WebGL portfolio, take the other option.

## Performance budget
- 60fps morphing on integrated graphics
- Single primitive: one draw call. Composite: one instanced draw call.
- Total JS under 250KB gzipped excluding Three.js
- LCP under 2.5s on a cold 4G load — the static content must paint before
  WebGL initializes, always

## Acceptance criteria
1. JS disabled → the full site is readable and navigable
2. `curl` the homepage → my name, role, and publication titles appear in HTML
3. /debug/shapes → all seven landmarks match the table above
4. Keyboard only → every section reachable, focus always visible
5. Chrome throttled to 6x CPU slowdown → morph stays above 30fps
6. A CV researcher can find my Google Scholar in under 5 seconds

## Working agreement
- One phase per session. Stop at the end of each phase and show me the result.
- Ask before inventing any content about me.
- If a spec item conflicts with a performance budget, tell me — don't silently
  pick one.
- Write the shader by hand. Do not pull in a superquadric npm package.