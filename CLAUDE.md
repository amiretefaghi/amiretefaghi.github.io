# CLAUDE.md

Personal research portfolio. Superquadric parameter space as navigation.
Full build spec: see SPEC.md. Read the relevant phase before starting work.

## Current phase
Phase 0 — static baseline. Do not begin Phase 1 until I say so.
(Update this line as we progress.)

## Non-negotiables
1. The static, no-JS version of the site is the product. WebGL is an
   enhancement layered on top and must never gate access to content.
   If a change would break the site with JS disabled, stop and tell me.
2. The sticky bar — CV, Google Scholar, GitHub, email — is visible on every
   screen, always above the canvas, never hidden behind an interaction.
3. Shader math must be correct. My audience is computer vision researchers
   and they will check ε values against rendered shapes. Verify against the
   landmark table in SPEC.md at /debug/shapes after any shader change.
4. Never invent content about me — publications, dates, affiliations,
   project descriptions. Ask, or leave a clearly marked TODO.

## Design rules
Palette (the whole palette):
  --paper #F6F4EF · --ink #14130F · --ink-2 #5A574E
  --rule #D9D5CB · --accent #B4402A
All other color comes from the depth colormap on point clouds.

Light background. Thin 0.5px rules. One geometric sans, one mono. Mono is
for parameters, code, and equations only. Nothing above 32px.

Banned outright: dark/space backgrounds, starfields, glow, bloom, neon,
particle effects, blurred nodes, gradient text, "explore →" pills, emoji,
glassmorphism, card shadows. If a choice would make this resemble an average
WebGL portfolio, take the other option.

The word "click" must not appear in any user-facing string.

## Code rules
- TypeScript strict. No `any`.
- Write the superquadric shader by hand. No superquadric npm packages,
  no animation libraries, no UI kits.
- Never re-render React on animation frames. Drive uniforms and DOM readouts
  through refs.
- Morphing changes uniforms only — never rebuild geometry.
- Object part definitions live in JSON under /data, not in code.
- Tailwind for chrome only. Never for canvas or shader-adjacent code.

## Working agreement
- One phase per session. Stop at the phase boundary and show me the result.
- Before writing code for a phase, restate the acceptance criteria you're
  targeting and flag anything ambiguous.
- If a spec item conflicts with the performance budget, or with a
  non-negotiable above, say so — do not silently resolve it.
- Prefer editing existing files to creating new ones.

## Commands
dev:    npm run dev
build:  npm run build
check:  npm run typecheck && npm run lint
shapes: npm run dev → /debug/shapes