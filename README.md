<h1 align="center">Aeris</h1>

<p align="center">Choose one of three jets, follow it off the runway and fly through a window into a four-room cabin.</p>

<p align="center"><a href="https://djordje3002.github.io/Airplane3D/"><strong>Fly the demo ↗</strong></a> &nbsp; · &nbsp; WebGL 2 · Software rasterization · Single HTML file</p>

[![Global 7500 on the runway at sunset, rendered by Aeris](runway.jpg)](https://djordje3002.github.io/Airplane3D/)

[Camera and rendering](#camera-and-rendering) · [Run locally](#run-locally)

## Cross the window in reverse

Scroll back just after entering the cabin. The interior camera gives way to an exterior view of the jet in flight. Both cameras follow the same progress value, so you can stop on either side of the glass and change direction.

## Try the flight

1. Use **←** and **→** on the runway to compare the Phenom 300E, Falcon 6X and Global 7500. Watch the aircraft geometry and flight card change together.
2. Scroll slowly through takeoff. The landing gear retracts as the camera moves behind the aircraft. Select **Board** to skip straight to the master suite.
3. Choose **Next room** to visit the lounge, conference area and club seats. Open the sample boarding pass at the end. **Home** returns to the fleet.

**Page Up** and **Page Down** move between chapters. With reduced motion enabled, the camera snaps to chapter positions.

## Camera and rendering

| Challenge | Implementation in [index.html](index.html) |
| --- | --- |
| Enter a moving aircraft | `outside()` steers the camera toward a window on the selected model. At the scene change, `interior()` takes over with a wider field of view. |
| Keep motion reversible | `tick()` smooths the difference between current and target progress using elapsed time. The camera pose follows that progress in either direction. |
| Run without WebGL 2 | `Raster` projects triangles, clips against the near plane and uses a depth buffer to decide which surfaces are visible. |

![The cabin bedroom and central aisle in the software renderer](cabin.jpg)

Both previews use the software renderer. WebGL adds surface textures and lighting. All three jets share a conceptual interior. Flight data and fares are illustrative, and the pass makes no reservation.

## Run locally

Open `index.html` in a modern browser. The meshes, shaders and encoded sky images ship in the file. To check the camera handoff, scroll slowly in both directions through the cabin window, then use **Home** and change aircraft.

[Fly the demo ↗](https://djordje3002.github.io/Airplane3D/) · [More interactive projects](https://github.com/Djordje3002#03--creative-development--3d)
