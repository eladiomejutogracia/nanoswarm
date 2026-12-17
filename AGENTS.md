# AGENTS.md

Guidance for AI coding agents (Claude Code, GitHub Copilot, and others) and for humans who like a short brief.
To **create shapes** with NanoSwarm (rather than change NanoSwarm itself), use the skill in
`.claude/skills/nanoswarm/`.

## What this is

NanoSwarm is one HTML element, `<nano-swarm>`: its text is a formula, its attributes are settings.
`src/` is the library, `web/` the playground, `examples/` the built-in creations.

## Layers (dependencies only point down)

```
web/            playground: edits a real <nano-swarm>; renders everything from that element
src/index.ts    the npm entry; element/standalone.ts and element/register.ts are the other two ways in
src/ai/         the text of the AI skill and llms.txt, written from the same vocabulary
src/element/    the element; markup.ts = the attribute vocabulary as plain data; check.ts = validator
src/swarm.ts    the engine behind the element (scene, loop, backends, audio)
src/runtime/    what the loop needs around it: camera moves, pointer, auto quality, shader errors
src/backends/   GPU (GPGPU) and CPU backends — same physics, same look
src/sources/    formulas → targets, motion calibration (flow.ts), 3D models
src/formula/    parser + JS/GLSL code generation — pure
src/audio/      Web Audio input, bands, spectrum
src/looks.ts    what a swarm can look like (colors, sizes, defaults) as plain data
```

`formula/`, `looks.ts`, `sources/flow.ts`, `sources/params.ts`, `element/markup.ts` and `element/check.ts`
are pure — no DOM, no three.js — and fully unit-tested. Keep them that way. (`sources/model.ts` and
`sources/animation.ts` load and play 3D models, so they do use three.js.)

`sonar-architecture.yml` is this same list, with the three ways in as separate layers and `version.ts`
added, as SonarQube Cloud checks it: the dependencies between layers that exist today. A new one has to
point down, and its line goes there in the same pull request.

## Rules

These come from real mistakes; please keep them.

- **KISS, and one way to do each thing.** A new option must work for every shape (formulas, motions,
  models). No per-shape special cases, no hidden rules (e.g. "solid implies gradient").
- **The library has no presets.** Built-in creations are files in `examples/<group>/` — plain
  `<nano-swarm>` elements. Adding one needs no code.
- **One vocabulary.** Attributes are defined once in `src/element/markup.ts` (`ATTRIBUTES`,
  `NUMBER_RANGES`); the element, playground, validator and AI docs all read from there.
- **Formulas never reach `new Function` or a shader as raw text** — only code generated from the
  validated AST. Don't weaken the parser's whitelist.
- **CPU and GPU must match.** Physics lives in `backends/physics.ts` as a JS function and its GLSL twin;
  change both. `noise()` uses integer hashing so both draw the same pattern.
- **Tests for every behaviour**, and look at visual changes in a real browser (GPU and CPU).

## Generated files — don't edit by hand

| File | Regenerate with |
|---|---|
| `.claude/skills/nanoswarm/SKILL.md`, `web/public/llms.txt` | `npx vitest -u` (built from `src/ai/reference.ts`) |
| `.claude/skills/nanoswarm/check.mjs` | `npm run build:check` (built from `src/element/cli.ts`) |

CI fails if they are out of date.

## Commands

```bash
npm run dev          # playground
npm test             # vitest (all pure logic, examples, generated docs)
npm run typecheck
npm run build        # dist/ + the skill's check.mjs
npm run check -- examples   # validate <nano-swarm> files
```

Line endings are LF (`.gitattributes`); on Windows, write files with LF.
