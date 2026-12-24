# 3D PCB Perfboard Simulator (Three.js)

An interactive 3D PCB perfboard simulator built with **Three.js** (and refactored for **TypeScript + Vite**). It renders a realistic FR-4 green perfboard (2.54 mm / 0.1" pitch) with through-hole components—starting with a **TO-92 NPN Transistor (`2N2222`)** and a **1/4W `1kΩ` Axial Resistor**—featuring interactive lift-and-place, rotation, real-time collision detection, laser pin guides, and dynamic solder joints.

---

## Features

- **Realistic FR-4 Perfboard**
  - Standard `2.54 mm` pitch grid with plated pads, dark drill holes, corner mounting holes outside the grid, and tinned edge pads along top/bottom margins.
  - Configurable board dimensions (`cols`, `rows`, `minCols`/`maxCols`, `minRows`/`maxRows`, `pitch`, margins).
  - Bright daylight studio lighting with soft shadows, **Flip (Solder Side)** view, and **X-Ray Transparency Mode**.

- **Detailed Through-Hole Components**
  - **1/4W `1kΩ` Axial Resistor (`R1`)**: Brown-Black-Red-Gold color bands, rounded dog-bone body, bent metallic leads.
  - **TO-92 NPN Transistor (`Q1`)**: D-shaped epoxy package with `2N2222 NPN / E B C` front marking label and fanned-out leads matching the silkscreen footprint.
  - **Inherited Silkscreen Architecture** *(TS/Vite version)*: Each component owns its own 3D silkscreen/footprint mesh so rotation always matches automatically, with show/hide toggle support.

- **Interactive Placement Mode**
  - **Lift & Hover**: Select a component to lift it above the PCB; its underside solder joints and raised 3D gold rings are temporarily removed.
  - **Real-Time Validation**: Ghost footprint shadow and vertical **Laser Pointer** beams from every pin down to target PCB holes.
    - **Pink (`#ec4899`)** — Valid placement (inside board bounds & no overlap).
    - **Red (`#ef4444`)** — Blocked (out of bounds or colliding with another component).
  - **Spacecraft Landing Animation**: Accepting a valid placement smoothly lowers the component into the holes and rebuilds its solder joints and gold rings.
  - **Rotation Lock**: Landed components cannot be rotated until lifted off the board.

---

## Controls

| Action | Control |
| :--- | :--- |
| Orbit / Zoom / Pan | Mouse drag / Scroll / Right-click drag |
| Lift Component | Click **Lift R1 (1kΩ)** or **Lift Q1 (NPN)** |
| Move along grid | Arrow keys (`↑` `↓` `←` `→`) |
| Rotate 90° clockwise | `Space` (or **↻ Rotate 90°** button) |
| Accept & Land | `Enter` (or **Accept (Land)** button) |
| Cancel Move | `Esc` (or **Cancel Move** button) |
| Flip Board | **Inspect Solder Side / Inspect Top Side** |
| Toggle Transparency | **X-Ray Mode** |
| Reset Camera | Reset button (circular arrow) |

---

## Quick Start

### Option 1: Standalone HTML (No Build Step)
1. Download `pcb_perfboard.html`.
2. Open it directly in any modern web browser.

### Option 2: TypeScript + Vite Project
1. Initialize a Vite project (if you haven't already):
   ```bash
   npm create vite@latest pcb-perfboard-3d -- --template vanilla-ts
   cd pcb-perfboard-3d
   npm install three
   npm install -D @types/three
   ```
2. Copy the `src/` modules into your project:
   ```text
   src/
   ├── types/
   │   └── pcb.ts               # Shared config types & DEFAULT_PCB_CONFIG
   ├── utils/
   │   ├── grid.ts              # gridToWorld() & min/max board clamping
   │   └── textures.ts          # FR-4 solder mask, edge pads, labels
   ├── components/
   │   ├── BaseComponent.ts     # Abstract base class (owns 3D silkscreen)
   │   ├── Resistor.ts          # Parametric 1/4W axial resistor
   │   └── Transistor.ts        # Parametric TO-92 NPN transistor
   ├── core/
   │   ├── Perfboard.ts         # Configurable PCB builder & X-Ray toggle
   │   └── SolderAndTraces.ts   # Underside solder joints & copper traces
   └── main.ts                  # Scene, lighting, OrbitControls, UI wiring
   ```
3. Run the dev server:
   ```bash
   npm run dev
   ```

---

## Customization (TypeScript)

You can customize the board size in `src/types/pcb.ts` or pass a partial config to `new Perfboard(config)`:

```ts
const board = new Perfboard({
    cols: 20,
    rows: 14,
    minCols: 6,
    maxCols: 40,
    minRows: 6,
    maxRows: 40,
    pitch: 2.54,
    showLabels: true,
});
```

Toggle silkscreen footprints globally or per component:

```ts
board.setAllSilkscreensVisible(false);
r1.setSilkscreenVisible(true);
```

---

## Roadmap / Ideas
- Add more component classes (`LED`, `Capacitor`, `IC DIP-8`, `Header Pins`, `Jumper Wires`).
- Add interactive netlist / wire routing mode on the solder side.
- Add mouse raycasting to click components directly in 3D space.

---

## Author
Created by **Jamorn**