# Motion v15 API reference

Distilled from the motiondivision/motion source (v15.0.2). Signatures are from the TypeScript types; read the source if in doubt.

## Transitions

```ts
{
  type: "spring" | "tween" | "inertia" | spring,   // keyframes > 2 → tween
  duration, delay, ease,                // ease: "easeOut" | [x1,y1,x2,y2] | fn | array per segment
  repeat, repeatType: "loop"|"reverse"|"mirror", repeatDelay,
  times: number[],                      // keyframe offsets 0–1
  // spring
  visualDuration, bounce,               // bounce −1..1 (negative = overdamped); respects velocity
  stiffness, damping, mass,             // mass: "auto" in layout animations = size-relative
  velocity, restSpeed, restDelta,
  // orchestration (variants)
  delayChildren: number | stagger(…),   // staggerChildren/staggerDirection are deprecated
  when: "beforeChildren" | "afterChildren",
  // newer
  out: boolean | Transition,            // used when leaving this state for a lower-priority one
  path: arc({...}),                     // curved x/y path; also layout: { path: arc() }
  mixer: (from, to) => (p) => value,    // custom interpolation
  inherit: boolean,
  default: Transition, [valueName]: Transition, layout: Transition,
}
```

### `arc(options)`
`strength` (default 0.5, fraction of travel distance), `peak` (0–1, default 0.5), `direction: "cw" | "ccw"` (unset = stable auto side), `rotate: boolean | 0–1` (follow tangent).

### `stagger(interval = 0.1, options)`
`from: "first" | "last" | "center" | "edges" | "random" | index`, `startDelay`, `ease`, `grid: [columns, rows]` (2D distance from `from`).

## Sequences & `Timeline`

`animate(sequence, options)` returns a `Timeline` (also `animate(el, …)` returns controls with `.then`).

Sequence items: `[target, keyframes, options?]`, `[motionValue, to, options?]`, a label `"name"` or `{ name, at }`, or a nested sequence.

`at`: `number` (absolute s) · `"<"` (with previous start) · `"+0.5"` / `"-0.2"` (relative to previous end) · `"label"` · `"label+1"` / `"label-0.5"`.

Supports `repeat`, `repeatType`, `repeatDelay`, `defaultTransition`, `delay`.

`TimelineOptions`: `autoplay` (default true), `scope`, `onUpdate(time)`, `onRepeat`, `onReverseComplete`, `onComplete`.

`Timeline` methods (mutable; changes batch per microtask and preserve playhead):
`add(item, at?)`, `call(cb(direction), at?)`, `addPause(at?, cb?)`, `move(item, at)`, `remove(item)`, `clear()`, `getLabelTime(name)`, `seek(timeOrLabel)`, `playTo(timeOrLabel)`, `reverse()`, `play()`, `pause()`, `stop()`, `cancel()`, `complete()`, `then()`; props `progress`, `time`, `speed`, `duration`, `iterationDuration`, `state`.

## Vanilla gestures (all return a cleanup fn)

### `hover(target, (el, event) => onEnd?)`

### `press(target, onStart, options)`
`onStart(el, event)` returns `onEnd(event, { success })` or handlers `{ onComplete, onActive, onHold(progress), onRepeat(count) }`.
Options: `count` (2 = double press), `countTimeout` (0.3s), `hold` (seconds for long press), `repeat` (seconds between repeats while held), plus `passive`, `once`. Keyboard accessible (Enter) automatically.

### `drag(target, options)`
`axis: "x"|"y"`, `constraints: {top,left,right,bottom} | Element | fn`, `elastic` (0.35), `momentum` (true), `transition` (inertia), `snapToOrigin: boolean|"x"|"y"`, `directionLock`, `propagation`, `x`/`y` MotionValues (headless: drag drives values, element doesn't move), `onStart/onMove/onEnd(event, info)`, `onDirectionLock`, `onTransitionEnd`, `onMeasureConstraints`.

### `pinch(target, onStart?, options)` / React `pinch` prop
Options: `scale: boolean | {min,max}`, `rotate: boolean | {min,max,snap}`, `pan` (true; move with focal point; composes with drag), `origin: "pointer" | {x,y}` (fractions), `elastic`, `snapToOrigin`, `transition` (spring). Info: `{ point, offset, scale, rotate }`. React: `pinch` (or `pinch={{ rotate: { snap: 90 }, onStart, onMove, onEnd }}`), `whilePinch`.

### `inView(target, (el, entry) => onLeave?, { root, margin, amount: "some"|"all"|0–1 })`
### `resize(el?, cb)` · `scroll(animationOrCallback, { source, container, target, axis, offset })` · `scrollInfo`

Scroll `offset` examples: `["start end", "end start"]`, `[[0, 1], [1, 0]]`. Many offsets are hardware-accelerated via `ViewTimeline`.

## `scopeMotion(root?, setup, options)` / `useScopeMotion(ref, setup, { deps, ...options })`
Collects animations, scroll/inView listeners, gestures and resize observers started in `setup` (selectors resolve inside `root`).
Options: `transition` (default for every `animate()` in scope), `matchMedia: string | Record<name, string>`.
Media shorthand: width comparisons `">=800"`, `"<1200px"`, `"> 40em"`; keywords `reducedMotion`, `motion`, `dark`, `light`, `hover`, `touch`, `portrait`, `landscape`; `!` negates; space = AND. Full media queries pass through.
Scope: `state`, `media` (named condition booleans), `run(cb)`, `bind(cb)` (for event handlers), `ignore(cb)`, `stop()` (leave styles), `cancel()` (restore inline styles), `refresh()`. Nested scopes cancel with parent. Setup may return a cleanup.

```js
const scope = scopeMotion(".list", ({ media }) => {
  animate("li", { x: media.desktop ? 100 : 0 })
}, { transition: { duration: 0.5 }, matchMedia: { desktop: ">=800" } })
```

## `animateLayout(scope?, updateDom, options?)`
Vanilla FLIP layout animations for elements with `data-layout` or `data-layout-id` (shared). Change the DOM inside `updateDom`; Motion measures before/after and animates.
```js
animateLayout(() => { el.style.justifyContent = "flex-end" }, { type: "spring", bounce: 0.2 })
```

## `animateView(update, options?)` — View Transitions builder
`update` mutates the DOM (may be async). Chain per-subject config; it's thenable.
- `.add(selectorOrEl, newSelectorOrEl?)` auto-assigns `view-transition-name`; with two args, morphs one element into a different one (shared element).
- `.layout(transition)` the morph timing; on implicit root it opts in the root crossfade.
- `.enter(kf, opts)` / `.exit(kf, opts)` only pure newcomers / leavers. `.new(kf)` / `.old(kf)` animate the new/old layer always (crossfades, slide-throughs).
- `.crop(bool)` (auto only for genuine morphs; `false` for text morphs), `.group(bool)` (`false` lets a layer escape an ancestor's clip), `.class(name)` (CSS hook: `::view-transition-group(.name)`).
- Interrupts wait in a queue by default.

```js
animateView(() => openModal())
  .add(".card", ".modal").layout({ type: "spring", visualDuration: 0.4 })
  .add(".backdrop").enter({ opacity: [0, 1] }).exit({ opacity: 0 })
```

React 19.3+: `<AnimateView name? enter exit share update transition onAnimationStart onAnimationComplete>`; each animation prop may be a function of the transition `types`.

## Motion values

Vanilla: `motionValue(v)`, `springValue(source, opts)`, `followValue(source, transition)` (any transition type), `transformValue(() => …)`, `mapValue(source, input, output)`, `.on("change"|"animationComplete", cb)`, `.get()/.set()/.jump()/.getVelocity()`.

React hooks: `useMotionValue`, `useTransform(value, [in], [out], { clamp, ease })` or `useTransform(() => a.get() * b.get())`, `useSpring(valueOrNumber, springOpts)`, `useFollowValue(source, transition)` (`skipInitialAnimation` option), `useVelocity`, `useMotionTemplate\`...\``, `useTime`, `useScroll({ container, target, offset, axis })` → `scrollX, scrollY, scrollXProgress, scrollYProgress, scrollXLength, scrollYLength`, `useMotionValueEvent(value, "change", cb)`, `useAnimationFrame(cb)`, `useInView(ref, opts)`, `usePageInView()`, `useReducedMotion()`, `useCycle`, `useDragControls`.

## Effects (bind motion values to anything)
`styleEffect(el, { x, opacity })`, `svgEffect`, `attrEffect`, `propEffect(obj, {…})`, `createEffect({ test, read, step, … })`. Register custom subjects with `animate.addEffect(effect)` so `animate()` can target them.
`threeEffect` (`motion/three`): `animate.addEffect(threeEffect)` then `animate(mesh, { x, rotateY, color })`, materials, `ShaderMaterial` uniforms, TSL uniform nodes. `vgpuEffect` (`motion/vgpu`) similarly for VGPU (`"params.time"` bindings, cameras, lights, orbit controls).

## React components & config

- `<MotionConfig transition reducedMotion="user"|"always"|"never" skipAnimations nonce isValidProp>`. `isValidProp` replaces the removed `@emotion/is-prop-valid` auto-dependency (pass it when forwarding motion props to styled components).
- `<LazyMotion features={domAnimation | domMax | domMin | () => import(...)} strict>` with `m.*` from `motion/react-m`. Feature bundles: `domMin`, `domAnimation` (animations+gestures), `domDrag`, `domLayout`, `domMax`, `pinchFeatures`.
- `<LayoutGroup id>` · `<Reorder.Group axis? values onReorder={(newOrder, moved) => …}>` + `<Reorder.Item value>`; auto axis detection, multi-dimensional grids, RTL, keyboard (grab-and-move, Home/End).
- `<AnimatePresence initial custom mode onExitComplete propagate root anchorX anchorY>`.
- `motion.create(Component)` for custom components; `motion.div` etc. for DOM/SVG. SVG: `pathLength`, `pathOffset`, `pathSpacing` for line drawing.
- `useAnimate()` → `[scope, animate]`; `useAnimateMini()` WAAPI-only.
- `useInstantTransition`, `useInstantLayoutTransition`, `useResetProjection` for layout edge cases.

## Version notes (things older docs get wrong)
- v13: `@emotion/is-prop-valid` no longer auto-used → `MotionConfig isValidProp`.
- v14: `animateLayout`, vanilla `drag`, hardware-accelerated independent transforms, `scopeMotion`, `press` count/hold/repeat, `pinch`, mutable timelines, label offsets, `transition.out`, `stagger` grid.
- v15: SVG attrs like `cx`, `r`, `strokeWidth` written as styles where possible; `opacity: 0` rendered as `0.001` on mount; layout/drag load on demand in `motion/react` (`preloadFeatures()`); adaptive acceleration; `AnimatePresence` applies `inert` to exiting elements.
