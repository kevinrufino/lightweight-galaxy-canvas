# Lightweight Galaxy Canvas

Live demo: https://kevinrufino.github.io/lightweight-galaxy-canvas/

Public repository: https://github.com/kevinrufino/lightweight-galaxy-canvas

A dependency-free galaxy background built with one HTML file and one `<canvas>`. White dots are arranged like loose spiral-galaxy arms, react to the mouse, and move through an infinite virtual camera controlled by mouse position and scroll momentum.

The whole project is intentionally small:

- no React
- no npm install
- no build step
- no external assets
- no canvas libraries
- one `index.html` file

## Running Locally

Open `index.html` directly in a browser.

If you prefer a local server:

```bash
python3 -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

## Project Structure

```text
.
├── .gitignore
├── README.md
└── index.html
```

`index.html` contains the markup, CSS, and JavaScript. Keeping everything in one file makes the demo easy to copy into another project, inspect, or deploy as static HTML.

## How It Works

The effect is built from a small set of ideas:

1. Render all dots into a single canvas.
2. Generate a star field with galaxy-like spiral arms.
3. Smooth mouse input so motion feels continuous.
4. Use the mouse as both a local force and a camera steering control.
5. Use scroll/wheel input as camera momentum.
6. Wrap dots around the viewport so camera movement can continue forever.

### 1. One Canvas, No DOM Per Dot

The page body contains only:

```html
<canvas id="galaxy" aria-hidden="true"></canvas>
```

Every dot is drawn by the 2D canvas context. This keeps the browser work low because the animation does not create, move, or style hundreds of DOM elements every frame.

The context is created with:

```js
const ctx = canvas.getContext("2d", { alpha: false });
```

`alpha: false` tells the browser the canvas is fully opaque. Since the scene clears to a dark background every frame, the browser does not need to composite transparent canvas pixels with the page behind it.

### 2. Full-Screen Sizing And Retina Support

The resize function syncs the canvas backing buffer with the visible viewport:

```js
dpr = Math.min(devicePixelRatio || 1, 2);
canvas.width = Math.floor(width * dpr);
canvas.height = Math.floor(height * dpr);
ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
```

The important detail is the device pixel ratio cap:

```js
Math.min(devicePixelRatio || 1, 2)
```

High-DPI screens can request very large canvas buffers. Capping DPR at `2` keeps the dots crisp enough without letting 3x or 4x displays multiply the pixel work too aggressively.

### 3. Star Data

Each star is a tiny object:

```js
{
  radius,
  angle,
  size,
  depth,
  speed,
  pulse
}
```

The animation does not store `x` and `y` permanently. Instead, each frame computes position from `radius` and `angle`, then layers camera movement and mouse response on top.

That keeps the model simple:

- `radius`: distance from the galaxy center
- `angle`: angular position in the spiral
- `size`: visual dot radius
- `depth`: parallax multiplier
- `speed`: subtle orbital drift
- `pulse`: twinkle phase offset

### 4. Spiral-Galaxy Distribution

The star generator creates five loose arms:

```js
const arm = index % 5;
const radius = Math.pow(Math.random(), 1.32) * longestSide * 0.48;
const spread =
  (Math.random() - 0.5) * (0.2 + (radius / longestSide) * 0.95);

angle: (arm / 5) * TAU + radius * 0.009 + spread
```

The arm index spaces stars around the circle. The `radius * 0.009` term twists farther stars around the center, which creates the spiral shape. The `spread` term loosens the arms so the result feels natural instead of like five hard mathematical lines.

The star count scales with viewport area but stays capped:

```js
const count = clamp(Math.round((width * height) / 6000), 85, 220);
```

That gives small screens enough dots and prevents large screens from becoming expensive.

### 5. Animation Loop

The animation uses `requestAnimationFrame(draw)`.

Each frame:

1. Smooths the pointer toward the latest mouse target.
2. Clears the canvas.
3. Updates virtual camera velocity and position.
4. Computes each dot position.
5. Applies wrapping, parallax, mouse swirl, and twinkle.
6. Draws the dot.

The frame delta is clamped:

```js
const dt = Math.min(32, time - lastTime || 16) / 16;
```

If the browser tab stalls and resumes later, this prevents one huge frame from launching the camera too far.

### 6. Smooth Mouse Input

Pointer events update only the target position:

```js
pointer.tx = event.clientX;
pointer.ty = event.clientY;
```

The render loop eases the actual pointer toward that target:

```js
pointer.x += (pointer.tx - pointer.x) * 0.075;
pointer.y += (pointer.ty - pointer.y) * 0.075;
```

That smoothing avoids jitter and gives the galaxy a more physical, camera-like feel.

### 7. Mouse Steering

The pointer position relative to the screen center becomes a camera velocity target:

```js
const steerX = (pointer.x - centerX) / Math.max(width * 0.5, 1);
const steerY = (pointer.y - centerY) / Math.max(height * 0.5, 1);
const targetVx = steerX * 2.2;
const targetVy = steerY * 1.8;
```

Moving the mouse away from the center slowly pushes the camera in that direction. Returning the pointer toward the center slows the camera down.

### 8. Scroll Momentum

Wheel input adds velocity directly:

```js
camera.vx += event.deltaX * 0.03;
camera.vy += event.deltaY * 0.03;
```

This makes trackpads and mouse wheels feel like a camera impulse. The camera continues moving after the scroll, then gradually settles.

The motion is damped and capped:

```js
camera.vx *= Math.pow(0.985, dt);
camera.vy *= Math.pow(0.985, dt);
camera.vx = clamp(camera.vx, -10, 10);
camera.vy = clamp(camera.vy, -10, 10);
```

The cap prevents extreme wheel deltas from making the scene unreadable.

### 9. Infinite Camera Movement

The camera is just an offset:

```js
camera.x += camera.vx * dt;
camera.y += camera.vy * dt;
```

Stars subtract that offset when they are drawn:

```js
x = centerX + Math.cos(angle) * star.radius - camera.x * star.depth;
y = centerY + Math.sin(angle) * star.radius * 0.56 - camera.y * star.depth;
```

Because each star has a different `depth`, nearer dots move faster than farther dots. That creates a lightweight parallax effect.

### 10. Viewport Wrapping

Infinite movement comes from wrapping each star around the viewport:

```js
x = wrap(x, -margin, width + margin);
y = wrap(y, -margin, height + margin);
```

When a dot leaves one side, it re-enters from the opposite side. The margin is larger than the mouse interaction radius so dots can wrap offscreen without obvious popping.

The wrap helper is modulo-based and works for negative values:

```js
const wrap = (value, min, max) => {
  const span = max - min;
  return ((((value - min) % span) + span) % span) + min;
};
```

### 11. Local Mouse Swirl

The camera moves the whole field, but nearby stars also react locally to the mouse.

For each star, the code measures distance from the pointer. If it is inside the influence radius, the star gets pushed and rotated:

```js
const force = 1 - distance / range;
const drift = force * force * 58 * star.depth;
const swirl = force * 26 * star.depth;

x += (dx / distance) * drift - (dy / distance) * swirl;
y += (dy / distance) * drift + (dx / distance) * swirl;
```

`drift` pushes the star away from the pointer. `swirl` adds a perpendicular component, which makes nearby dots feel like they are orbiting around the cursor instead of simply repelling from it.

### 12. Twinkle

Twinkle is just a sine wave with a different phase per star:

```js
const alpha = clamp(
  0.34 + Math.sin(time * 0.0012 + star.pulse) * 0.18 + star.depth * 0.35,
  0.18,
  0.92
);
```

The alpha is clamped so stars never disappear completely and never become too bright.

## Performance Notes

The demo is lightweight because:

- only one canvas is animated
- the star count is capped at `220`
- device pixel ratio is capped at `2`
- there are no image assets
- there are no layout reads inside the animation loop
- there are no per-star DOM nodes
- each frame uses simple trigonometry and fills small circles

The most expensive work is drawing the dots. Keeping the dot count modest is the biggest performance win.

## Customizing

Useful constants to tune:

```js
// More or fewer dots
const count = clamp(Math.round((width * height) / 6000), 85, 220);

// Mouse steering speed
const targetVx = steerX * 2.2;
const targetVy = steerY * 1.8;

// Scroll impulse strength
camera.vx += event.deltaX * 0.03;
camera.vy += event.deltaY * 0.03;

// Cursor interaction radius
const range = Math.min(280, Math.max(150, width * 0.22));

// Cursor swirl strength
const drift = force * force * 58 * star.depth;
const swirl = force * 26 * star.depth;
```

For a calmer background, lower the camera steering values and the wheel multiplier. For a denser galaxy, increase the max star cap, but keep an eye on low-end devices.

## Deployment

The site is deployed with GitHub Pages from the repository root.

Because the project is only static HTML, CSS, and JavaScript, no build command is needed. GitHub Pages can serve `index.html` directly from the `main` branch:

```bash
gh repo create kevinrufino/lightweight-galaxy-canvas --public --source=. --remote=origin --push
gh api repos/kevinrufino/lightweight-galaxy-canvas/pages \
  --method POST \
  -F source[branch]=main \
  -F source[path]=/
```

After Pages finishes publishing, the demo is available at:

```text
https://kevinrufino.github.io/lightweight-galaxy-canvas/
```
