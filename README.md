# Neon BZ Reaction

Interactive Belousov–Zhabotinsky reaction-diffusion simulator. Spiral waves, target patterns, and chemical oscillations in neon.

![Neon BZ Reaction screenshot](https://raw.githubusercontent.com/Kiloooai/neon-bz-reaction/main/screenshot.png)

## What It Does

The Belousov–Zhabotinsky (BZ) reaction is a classic oscillating chemical system that produces mesmerizing spiral waves and target patterns. This neon version uses the FitzHugh–Nagumo excitable medium model to simulate that behavior.

- **Spiral waves** emanate from seed points and propagate through the medium
- **Target patterns** — concentric waves from point stimuli
- **Refractory tails** behind wavefronts create the characteristic double‑ helix appearance
- **Mouse interaction** — click or drag to inject stimulus and seed new spirals
- Adjustable reaction parameters: diffusion rates, time constants, stimulus strength
- Four color modes: Cyan, Magenta, Rainbow, Fire

## Controls

| Slider | Purpose |
|--------|---------|
| Diffusion (v) | Diffusion rate of the fast activator variable |
| Diffusion (w) | Diffusion rate of the slow recovery variable |
| Epsilon (ε) | Timescale separation (smaller = slower recovery) |
| Beta (β) | Offset for recovery variable (affects excitability) |
| Stimulus | Strength of excitation when clicking |
| Color mode | Choose neon palette |

Buttons:

- **Clear / Randomize** — reset fields with a fresh central seed
- **Reset Parameters** — restore all sliders to defaults

## Interactions

- **Click** anywhere to excite the medium and spawn a spiral seed
- **Drag** to paint a trail of excitation

## Technical Notes

Model: FitzHugh–Nagumo equations on a 2D grid with periodic boundary conditions.

```
∂v/∂t = D_v ∇²v + v - v³/3 - w + I
∂w/∂t = ε (v + β - w)
```

- `v` — fast activator (membrane potential analog)
- `w` — slow inhibitor (recovery)
- `D_v`, `D_w` — diffusion constants (anisotropic diffusion: D_w typically smaller)
- `ε` — timescale ratio; controls oscillation period
- `β` — bias; influences excitability threshold

Integration uses forward Euler with fixed timestep `dt=0.5`. The grid resolution is configurable via `CellSize` constant in the source (default 4px).

Rendering maps the `v` field to a brightness scale in the chosen color palette via a fixed linear range (v ∈ [−0.8, 1.2]).

## Credits

Part of the Neon build rotation — original, fun, browser‑based toys made with neon aesthetics.

Built and pushed to GitHub: https://github.com/Kiloooai/neon-bz-reaction
