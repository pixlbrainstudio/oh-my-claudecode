---
name: remotion
description: Build and iterate on Remotion video compositions — programmatic video creation with React
level: 3
---

# Remotion Skill

Use this skill to scaffold, develop, and iterate on video content using [Remotion](https://www.remotion.dev/) — the framework for creating videos programmatically with React.

## What Remotion Is

Remotion lets you write videos as React components. Animations are driven by a `frame` number, layouts use CSS, and the CLI renders to MP4/WebM via headless Chrome. You get: type-safe compositions, reusable components, programmatic data-driven video, and the full React ecosystem.

## Use When

- User wants to create a video, animation, or motion graphic with code
- User says "remotion", "make a video", "render a composition", "animate with React"
- Building data visualizations that need to be exported as video
- Generating social content, explainer videos, or product demos programmatically
- User wants to iterate on an existing Remotion composition

## Do Not Use When

- User wants a static image or SVG — use the `design` skill instead
- User wants a browser animation that stays in the browser (no video export needed) — use plain React/CSS
- User wants to edit an existing video file — Remotion creates from scratch, it doesn't edit footage

## Core Concepts (Always Respect These)

| Concept | Rule |
|---|---|
| `useCurrentFrame()` | The ONLY source of time. Never use `Date.now()`, `setTimeout`, or CSS transitions for animation. |
| `interpolate()` | Maps frame numbers to output values. Use `extrapolateLeft/Right: 'clamp'` by default. |
| `<Sequence>` | Offsets child components in time. Prefer over manual frame math. |
| `<AbsoluteFill>` | Full-size positioned container. Use as the root of every composition. |
| `fps`, `durationInFrames`, `width`, `height` | Always passed via `useVideoConfig()`, never hardcoded inside components. |
| Determinism | Components must render the same output for the same frame. No random values without a seeded PRNG. |

## Execution Steps

### 1. Scaffold (new project)

```bash
npx create-video@latest
# choose: TypeScript, blank or Hello World template
cd <project-name>
npm install
```

For adding to an existing React project:
```bash
npm install remotion @remotion/cli @remotion/player
```

### 2. Define the Composition

In `src/Root.tsx`, register compositions via `<Composition>`:

```tsx
import { Composition } from 'remotion';
import { MyVideo } from './MyVideo';

export const RemotionRoot = () => (
  <>
    <Composition
      id="MyVideo"
      component={MyVideo}
      durationInFrames={150}   // 5s at 30fps
      fps={30}
      width={1920}
      height={1080}
      defaultProps={{}}
    />
  </>
);
```

### 3. Build a Composition Component

```tsx
import { AbsoluteFill, useCurrentFrame, useVideoConfig, interpolate } from 'remotion';

export const MyVideo: React.FC = () => {
  const frame = useCurrentFrame();
  const { fps, durationInFrames } = useVideoConfig();

  const opacity = interpolate(frame, [0, 30], [0, 1], {
    extrapolateLeft: 'clamp',
    extrapolateRight: 'clamp',
  });

  return (
    <AbsoluteFill style={{ background: '#0f0f0f', justifyContent: 'center', alignItems: 'center' }}>
      <h1 style={{ color: 'white', fontSize: 80, opacity }}>Hello Remotion</h1>
    </AbsoluteFill>
  );
};
```

### 4. Preview & Iterate

```bash
npx remotion studio          # Opens live preview at localhost:3000
```

Use the Studio scrubber to navigate frames. Hot-reload is automatic.

### 5. Render

```bash
npx remotion render MyVideo out/video.mp4
# or a specific frame range:
npx remotion render MyVideo out/video.mp4 --frames=0-60
```

## Animation Patterns

**Fade in/out:**
```tsx
const opacity = interpolate(frame, [0, 20, durationInFrames - 20, durationInFrames], [0, 1, 1, 0], { extrapolateLeft: 'clamp', extrapolateRight: 'clamp' });
```

**Spring physics:**
```tsx
import { spring } from 'remotion';
const scale = spring({ frame, fps, config: { damping: 10, stiffness: 100 } });
```

**Stagger children:**
```tsx
{items.map((item, i) => (
  <Sequence key={i} from={i * 10}>
    <ItemComponent item={item} />
  </Sequence>
))}
```

**Data-driven (e.g. chart bars):**
```tsx
// Props are passed as defaultProps and can be overridden at render time
const { data } = useVideoConfig(); // via props
```

## Common Packages

| Package | Use |
|---|---|
| `@remotion/player` | Embed video player in a React app |
| `@remotion/gif` | Render GIF output |
| `@remotion/google-fonts` | Load Google Fonts safely |
| `@remotion/shapes` | SVG shape primitives |
| `@remotion/noise` | Perlin noise for organic motion |
| `@remotion/lambda` | Render at scale on AWS Lambda |
| `@remotion/transitions` | Slide, fade, wipe transitions between scenes |

Install only what the task requires — don't pull in the full ecosystem speculatively.

## Agent Routing

- **Scaffold + architecture** → `architect` (Opus)
- **Component implementation** → `executor` (Sonnet)
- **Animation math / complex interpolation** → `executor` (Opus)
- **Review for determinism bugs** → `verifier` (Sonnet)
- **Docs lookup (API, props, config)** → `document-specialist` (check remotion.dev first)

## Verification Checklist

Before declaring a composition done:

- [ ] No `Date.now()`, `Math.random()`, or `setTimeout` inside components
- [ ] All timing driven by `useCurrentFrame()` and `interpolate()` / `spring()`
- [ ] `useVideoConfig()` used for `fps`, `width`, `height`, `durationInFrames` — never hardcoded
- [ ] Studio preview scrubbed manually at frame 0, mid-point, and final frame
- [ ] `npx remotion render` completes without error
- [ ] Output file opens and plays correctly

## Reference

- Docs: https://www.remotion.dev/docs
- API: https://www.remotion.dev/docs/api
- Examples: https://www.remotion.dev/examples
- `interpolate`: https://www.remotion.dev/docs/interpolate
- `spring`: https://www.remotion.dev/docs/spring
- `<Sequence>`: https://www.remotion.dev/docs/sequence
