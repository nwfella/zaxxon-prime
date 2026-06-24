# ⚡ Zaxxon Prime

An isometric corridor shooter homage to the classic 1982 Zaxxon arcade game by Sega. Built as a single-file HTML5 Canvas game with zero dependencies.

**Play it live:** [nwfella.github.io/zaxxon-prime](https://nwfella.github.io/zaxxon-prime)

## 🎮 Features

- **Isometric 3D perspective** — Forward-scrolling fortress corridor with perspective grid
- **Altitude-based navigation** — Fly through wall gaps at the right height or crash
- **Ship shadow** — Your altitude is shown by the shadow on the ground below (just like the original)
- **Enemy variety** — Ground turrets, flying drones, and homing missiles
- **Auto-fire** — Continuous fire on mobile; Space bar on desktop
- **Fuel management** — Collect fuel canisters to keep flying
- **Progressive difficulty** — Walls tighten, enemies spawn faster as you advance
- **Medal system** — Bronze, Silver, Gold, Platinum based on score
- **Full mobile support** — Virtual joystick + altitude slider, auto-fire, orientation prompts
- **PWA ready** — Can be installed to home screen and played offline
- **Sound effects** — Synthesized via Web Audio API (no external audio files)
- **Screen shake** — Cinematic feedback on hits and explosions

## 🎯 How to Play

| Control | Desktop | Mobile |
|---------|---------|--------|
| Move left/right | `← →` or `A D` | Left-side virtual joystick |
| Altitude up/down | `↑ ↓` or `W S` | Right-side altitude slider |
| Fire | `SPACE` (or auto-fire) | Auto-fire enabled |

### Objective
Navigate through the isometric fortress corridor. **Fly through the gaps in walls** at the correct altitude — your shadow shows you where you are relative to the ground. Shoot enemies for points. Collect fuel canisters. Survive as long as possible.

## 🛠 Tech Stack

- **Canvas 2D** — Custom perspective projection engine with painter's algorithm depth sorting
- **Web Audio API** — All sounds synthesized at runtime (shoot, hit, explode, wall pass, etc.)
- **Pointer Events API** — Unified input handling across mouse, touch, and stylus
- **Virtual Joystick** — Touch-optimized controls with deadzone, altitude slider
- **Object Pool** — Particle system with pre-allocated pool (zero GC pressure)
- **localStorage** — High score persistence
- **Service Worker** — PWA offline caching (inline blob registration)

### Architecture

- Fixed-timestep game loop (60fps accumulator pattern)
- World coordinate system with perspective projection
- Painter's algorithm for depth-sorted rendering
- Entity spawn/cull system for infinite corridor generation

## 🏗 Development

The game is a single `index.html` file — no build step, no dependencies. Open it in any browser to run locally.

```bash
# Clone and play
git clone https://github.com/nwfella/zaxxon-prime.git
cd zaxxon-prime
# Open index.html in your browser
```

## 📜 License

MIT — see [LICENSE](LICENSE).

---

*Built with 💙 for the arcade era.*
