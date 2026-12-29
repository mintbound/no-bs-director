# Camera & Lens Physics

## Contents
1. Distance, then lens
2. Focal lengths
3. Shot size and height
4. Aperture and depth of field
5. Sensor and format
6. Shutter and frame rate
7. Camera support and movement
8. Weight and inertia
9. Lens imperfections
10. Code mode recipes

## 1. Distance, then lens

Perspective comes from **where the camera stands**. Focal length decides how much of that view you keep. Choose distance for the emotion, then the lens for the frame.

## 2. Focal lengths (full-frame equivalents)

| Lens | Feels like | Use for | Watch out |
|---|---|---|---|
| 16–20mm | Inside the room, deep | Tight interiors, POV, scale | Stretched faces and edges |
| 24mm | Present, environmental | Establishing, walk-alongs | Close faces distort |
| 35mm | Documentary eye | People in places, handheld | Needs a readable background |
| 50mm | Neutral observer | Medium shots, honest product | Plain, which is often right |
| 85mm | Intimacy from a distance | Close-ups, isolation | Needs space; thin focus |
| 100mm macro | Touch | Product detail, eyes, texture | Focus plane in millimeters; shake shows |
| 135–200mm | Surveillance, compression | Crowds, heat shimmer | Needs a long sightline |

## 3. Shot size and height

- **ECU:** one texture or one eye. A question.
- **CU / MCU:** feeling and reaction.
- **MS:** hands and behavior.
- **WS / EWS:** where we are and how small the subject is.
- Eye level treats the subject as an equal. Low gives power. High exposes. Hip height reads as observed, not staged.

## 4. Aperture and depth of field

| Stop | Result | Use |
|---|---|---|
| f/1.4–2 | Very thin plane; near eye sharp, ears soft in a close-up | Night, intimacy |
| f/2.8–4 | Subject solid, background soft but readable | Default |
| f/5.6–8 | The environment matters | Day exteriors, groups |
| f/11+ | Deep focus | Landscape, deliberate staging |

Depth of field also shrinks as focal length and sensor size grow, and as the subject gets closer. Blurring everything behind everyone is an AI tell. Let the background carry information.

## 5. Sensor and format

- **Full-frame digital:** clean, shallow, modern.
- **Super 35:** the classic cinema field of view, slightly deeper focus.
- **16mm film:** coarser grain, softer edges, nervous energy.
- **Anamorphic, 2.39:1:** oval bokeh, horizontal flares, soft corners. Only when the story needs width.
- **Phone:** deep focus, rolling-shutter skew, exposure hunting. Right for UGC-style ads.

## 6. Shutter and frame rate

- 24 fps with a 180° shutter (1/48 s): natural film motion blur.
- 45–90° shutter: staccato, crisp debris, urgency.
- Long shutter: smeared light and movement.
- Rain reads as streaks at 1/48 s and as hanging beads at a fast shutter.
- Slow motion (48–120 fps) is earned by one action worth studying. It is never the default.

## 7. Camera support and movement

| Support | Signature | Use |
|---|---|---|
| Locked tripod | Dead still; only the world moves | Tension, product, comedy |
| Dolly / slider | Eased start, steady travel, eased stop; foreground parallax | Reveal, push into a realization |
| Shoulder rig | Slow sway with breathing, small footfall bumps | Presence |
| Handheld | Micro-jitter, mostly rotational; reframes a beat late | Urgency, documentary, UGC |
| Gimbal / Steadicam | Smooth with a slight float | Long follows |
| Crane / jib | Weighted arc with settle | One deliberate reveal |
| Drone | Flight path, fixed altitude, wind corrections | Geography only |

- Every move answers one of three questions: are we **following**, **revealing**, or **changing distance**? If none, lock off.
- State travel and time: "the camera creeps half a step closer over four seconds."
- A dolly changes parallax. A zoom only magnifies. Don't confuse them.

## 8. Weight and inertia

- **Anticipation:** knees bend before a jump; eyes move before the head.
- **Follow-through:** hem, hair and bag strap settle after the body stops.
- **Walking:** heel strike, weight transfer, slight head bob, contact shadow pinned to the sole.
- **Heavy objects:** grip adjusts, elbows drop, the table answers with a thud.
- **Liquid:** sloshes past level, then settles.
- **Vehicles:** nose dips on braking, body rolls in a turn.
- Nothing starts or stops instantly.

## 9. Lens imperfections (pick one, with a reason)

- Focus breathing during a rack focus
- Focus arriving a beat late on a moving face
- Slight handheld roll
- Gentle vignetting wide open
- Faint color fringing on hard backlit edges
- Flare from a source in or just outside frame
- Red halation around bright practicals on film stock

## 10. Code mode recipes

### Deterministic handheld

```js
// Same time in, same offset out: safe to scrub and to render in parallel.
export const handheld = (seconds, seed = 0) => {
  const wave = (hz, phase) => Math.sin(2 * Math.PI * hz * seconds + phase);
  return 0.6 * wave(0.4, seed)          // breathing sway
       + 0.3 * wave(1.3, seed * 2.1)    // arm correction
       + 0.1 * wave(7.0, seed * 3.7);   // muscle tremor
};
```

### Three.js lens and rotation-led shake

```js
camera.filmGauge = 36;        // full-frame width, mm
camera.setFocalLength(50);

camera.lookAt(target);        // aim first, then disturb
camera.rotateX(handheld(t, 1) * 0.004);   // radians
camera.rotateY(handheld(t, 2) * 0.005);
camera.rotateZ(handheld(t, 3) * 0.002);
```

### Remotion dolly with mass

```tsx
const frame = useCurrentFrame();
const {fps} = useVideoConfig();

const push = spring({
  frame,
  fps,
  config: {damping: 200},          // settles without bounce
  durationInFrames: 4 * fps,
});
const distance = interpolate(push, [0, 1], [2.4, 2.0]);   // meters
```

With `@remotion/three`, derive every transform from `useCurrentFrame()`, not from `useFrame()`.
