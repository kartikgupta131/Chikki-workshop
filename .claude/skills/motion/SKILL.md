---
name: motion
description: Write animations with the Motion library (npm `motion`, formerly Framer Motion), v15, for React (`motion/react`) and vanilla JS (`motion`). Use whenever code animates UI on the web with Motion: `motion.div`, `animate()`, `AnimatePresence`, layout and shared-element animations, gestures (hover, press, drag, pinch), scroll-linked effects, springs, stagger, timelines, view transitions, or when a project imports `motion`, `motion/react` or `framer-motion`. Covers the v12.40–v15 APIs that older training data lacks (animateView, animateLayout, scopeMotion, pinch, press count/hold/repeat, arc paths, mutable timelines, transition.out).
metadata:
  source: https://github.com/motiondivision/motion (v15.0.2, Dec 2026)
---

# Motion (v15)

Motion is one library with two front doors over the same engine:

| Import | Use for |
|---|---|
| `motion/react` | React components and hooks (`motion.div`, `AnimatePresence`, `useScroll`…) |
| `motion` | Vanilla JS: `animate`, `scroll`, `inView`, `hover`, `press`, `drag`, `pinch`, `animateLayout`, `animateView`, `scopeMotion` |
| `motion/react-m` + `LazyMotion` | Smallest React bundle: `m.div` with features loaded explicitly |
| `motion/react-sync` | `motion` components with every feature bundled (single-file builds that can't lazy-load) |
| `motion/mini`, `motion/react-mini` | Tiny WAAPI-only `animate` / `useAnimate` |
| `motion/three`, `motion/vgpu` | `threeEffect`, `vgpuEffect` for animating Three.js / VGPU scenes |

Install with `npm install motion`. **Never** import from `framer-motion` in new code; it still works but `motion/react` is the public entry. In Next.js App Router, files using `motion.*` need `"use client"` (or import from `motion/react-client`).

## Core rules

1. **Animate transforms and opacity.** `x`, `y`, `scale`, `rotate`, `opacity`, `filter`, `clipPath` are hardware accelerated (independent transforms too, since v14.2). Avoid animating `width`/`height`/`top`/`left`; use `layout` instead.
2. **Prefer springs for interactive things.** Use `{ type: "spring", visualDuration: 0.4, bounce: 0.2 }`: `visualDuration` is the perceived duration, so springs are easy to time alongside tweens. Negative `bounce` (0 to -1) makes an overdamped spring.
3. **Durations are in seconds**, not ms.
4. **Exit animations need `AnimatePresence`** wrapping a conditional, with a stable `key` on each direct child.
5. **Respect reduced motion**: `<MotionConfig reducedMotion="user">` at the app root (disables transform/layout animation, keeps opacity), or branch on `useReducedMotion()`.
6. **Don't re-render per frame.** Drive continuous effects with motion values (`useMotionValue`, `useTransform`, `useScroll`, `useSpring`) passed to `style`, never with `useState`.
7. **Clean up vanilla code.** Every vanilla API returns a stop/cleanup function or controls; in frameworks, wrap setup in `scopeMotion` / `useScopeMotion` and everything stops (and can restore styles) together.

## React essentials

```jsx
import { motion, AnimatePresence, MotionConfig } from "motion/react"

<motion.div
  initial={{ opacity: 0, y: 12 }}          // false to skip mount animation
  animate={{ opacity: 1, y: 0 }}
  exit={{ opacity: 0, y: -12 }}            // only inside AnimatePresence
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
  whileInView={{ opacity: 1 }} viewport={{ once: true, amount: 0.5 }}
  transition={{ type: "spring", visualDuration: 0.35, bounce: 0.2 }}
/>

<AnimatePresence mode="popLayout" initial={false}>
  {open && <motion.div key="panel" exit={{ opacity: 0 }} />}
</AnimatePresence>
```

- **Variants** propagate through the tree: parent sets `animate="visible"`, children define `variants={{ hidden, visible }}` without their own `animate`. Orchestrate with `transition: { delayChildren: stagger(0.05), when: "beforeChildren" }`.
- **Per-value transitions**: `transition={{ default: {...}, opacity: { duration: 0.2 } }}`.
- **`transition.out`** (new): the transition used when *leaving* a state, e.g. `whileHover={{ scale: 1.1, transition: { out: true, duration: 0.2 } }}` reuses it on hover end.
- **Layout**: `layout` animates any size/position change; `layoutId="x"` morphs between two components sharing the id; wrap independent groups in `<LayoutGroup>`; set `layoutScroll` on scroll containers and `layoutRoot` on fixed containers. `layoutAnchor={{ x: 0.5, y: 0.5 }}` stops drift in centered parents. Layout springs accept `mass: "auto"` (size-relative).
- **AnimatePresence `mode`**: `"sync"` (default), `"wait"` (one at a time; slideshows), `"popLayout"` (exiting element popped out of flow so siblings reflow immediately; pair with `layout` on siblings). Exiting elements get `inert` automatically. Read state with `useIsPresent()`, pass data to exiting children via `custom` + `usePresenceData()`.
- **Gestures as props**: `drag`, `drag="x"`, `dragConstraints={ref | {left,…}}`, `dragElastic`, `dragSnapToOrigin`, `dragControls`; `pinch` / `whilePinch` (two-finger scale+rotate); `tap={{ count: 2 }}` or `tap={{ hold: 0.5 }}` configures `onTap`; `propagate={{ tap: false }}` stops parents also firing.
- **Imperative React**: `const [scope, animate] = useAnimate()` for sequences on children of `scope`; `useScopeMotion(ref, setup, { deps })` to run vanilla APIs scoped to a ref with automatic cleanup on unmount.
- **View transitions in React 19.3+**: `<AnimateView enter={{…}} exit={{…}} share={{…}} update={{…}}>` built on React's `ViewTransition`.

## Vanilla essentials

```js
import { animate, stagger, scroll, inView, hover, press, drag, scopeMotion, spring } from "motion"

animate(".box", { x: 100, rotate: 45 }, { type: spring, visualDuration: 0.4, bounce: 0.25 })
animate("li", { opacity: [0, 1] }, { delay: stagger(0.05, { from: "center" }) })

const tl = animate([                 // sequence → mutable Timeline
  [".a", { x: 100 }],
  "middle",                          // label
  [".b", { opacity: 1 }, { at: "<" }],      // with previous
  [".c", { scale: 1.2 }, { at: "middle+0.2" }],
])
tl.add([".d", { y: 50 }], "-0.1")    // edit while playing; also move/remove/call/addPause/playTo/seek

scroll(animate(".bar", { scaleX: [0, 1] }))          // scroll-linked
inView(".card", (el) => { animate(el, { opacity: 1 }); return () => animate(el, { opacity: 0 }) })
press(".btn", (el) => ({ onComplete: (e, { success }) => {} }), { count: 2 })
drag(".handle", { axis: "x", constraints: { left: 0, right: 200 } })
```

## Pick the right tool

| Want | Use |
|---|---|
| Fade/slide on mount/unmount | `initial`/`animate`/`exit` + `AnimatePresence` |
| Element changes size/position/order | `layout` (React) / `animateLayout` + `data-layout` (vanilla) |
| Thumbnail → modal morph | `layoutId` (React) / `animateView().add(card, ".modal")` |
| Page/route transitions | `animateView(update)` or `<AnimateView>` (view transitions); `AnimatePresence mode="wait"` otherwise |
| Choreographed multi-step | sequences / `useAnimate` / mutable `Timeline` |
| Scroll progress bar / parallax | `useScroll` + `useTransform` (+ `useSpring` to smooth) / `scroll()` |
| Reveal on enter viewport | `whileInView` / `inView` |
| Number counter, follow cursor smoothly | `useSpring` / `useFollowValue` / `animate(motionValue, to)` |
| Sortable list | `Reorder.Group` + `Reorder.Item` (keyboard + multi-axis support built in) |
| Curved motion path | `transition={{ path: arc({ strength: 0.5 }) }}` (also `layout: { path: arc() }`) |
| Long-press / double-tap / hold-to-repeat | `press(el, start, { hold, count, repeat })` or `tap` prop |
| Responsive/conditional animation setup | `scopeMotion(root, setup, { matchMedia: { desktop: ">=800" } })` |

## Performance & bundle

- `motion` components lazy-load `layout`/`drag` code on first use (~30% smaller initial bundle). Call `preloadFeatures()` ahead of a known need to avoid the fetch delay.
- For minimal bundles: `LazyMotion features={domAnimation}` (or `domMax` for layout+drag, or `() => import("./features").then(m => m.default)`) with `m.div`. Add `strict` to catch accidental `motion.*` use.
- Animating `boxShadow`/`borderRadius` during layout is scale-corrected automatically; set them in `style` to enable correction.
- `useWillChange()` / `style={{ willChange }}` hints are applied automatically for many cases; don't sprinkle `will-change` manually.
- Tests/screenshots: `<MotionConfig skipAnimations>`; or `MotionGlobalConfig.skipAnimations = true`. With `MotionGlobalConfig.useManualTiming = true`, `processFrame(ms)` drives the frameloop deterministically (also for WebXR loops).

## Common mistakes

- Missing or index-based `key` in `AnimatePresence` → exit never runs or wrong element exits.
- Conditional placed *outside* `AnimatePresence` → it unmounts too, no exit.
- `layout` on an element whose parent is `transform`ed by other code → wrong measurements; put `layout` on the parent too or use `layoutRoot`.
- Animating `height: "auto"` works, but for lists prefer `layout` on items + `AnimatePresence mode="popLayout"`.
- Mixing CSS `transition` on the same properties → jank. Remove CSS transitions from Motion-animated properties.
- Using `framer-motion` and `motion` packages together → duplicate React contexts; pick `motion`.
- Wrapping a custom component with `motion.create(Component)` that doesn't forward its `ref` to a DOM element → Motion throws; forward the ref (React 19 `ref` prop is fine).

See `references/api.md` for full option lists: new v13–v15 APIs (`animateView`, `animateLayout`, `scopeMotion`, `pinch`, `press`, `drag`, Timeline, `arc`, `stagger` grid), hooks, `MotionConfig`, and the effects system.
