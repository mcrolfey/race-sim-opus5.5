# Torque Line

A 3D racing sim in the browser, built with three.js. It models tyres, suspension and the drivetrain.

- **Tyres:** four compounds (Street, Hard, Medium, Soft) with temperature, wear and dirt.
- **Physics:** brake fade, a limited-slip differential, aero and slipstream.
- **Tracks:** six of them, including a full-size, mountain-climbing take on Bathurst's Mount Panorama.
- **Opponents:** up to five computer-driven cars.

## Play

Serve the folder over HTTP and open it in a browser:

```
python -m http.server 8123
```

Then go to http://localhost:8123/.

**Controls:**

| Key | Action |
| --- | --- |
| W / ↑ | Throttle |
| S / ↓ | Brake (hold to reverse) |
| A, D / ←, → | Steer |
| Space | Handbrake |
| E / Q | Shift up / down |
| C | Change camera |
| R | Reset car to the track |
| T / B / H | Toggle traction control / ABS / countersteer assist |
| Esc | Pause |

Gamepads are supported.
