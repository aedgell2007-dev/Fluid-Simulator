# Fluid-Simulator#
Fluid Time Simulator

People drifting down a river of time. One anomaly (a traveler going backward) swims upstream and leaves a wake behind it.

## Run it
- **VS Code:** install the Live Server extension, right-click `index.html`, choose Open with Live Server.
- **No extension:** open `index.html` directly in a browser. There are no dependencies and no build step.
- **Terminal:** `python3 -m http.server` in this folder, then visit http://localhost:8000.

## Files
- `index.html` the page and control panel
- `style.css` styling
- `sim.js` simulation, rendering, and sliders (physics constants are near the top: `KG` is the vortex growth rate)

## How it works
- Particles flow downward (forward in time) with smooth random drift. Collisions either stick (pairs only, with an unstick rate) or bounce.
- Run sends the anomaly upstream. Behind it a V-shaped wake pushes particles outward along its edges and drags the fluid inside it. Alternating vortices sit inside the wake, travel together, and grow at a constant rate.
- When the anomaly stops it becomes an ordinary particle and the wake fades.
- With "Link wake to size and speed" on, reverse size scales cone width, cone length, and vortex size, and reverse speed scales cone length.
