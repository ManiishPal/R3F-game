# 🎮 Marble Race 3D — Procedural Physics Platformer

A high-performance 3D web game built with **React 19**, **Three.js**, **React Three Fiber (R3F)**, **Rapier Physics (WASM)**, and **Zustand**. Control a dynamic physics-driven marble through procedurally generated obstacle courses, dodge moving hazards, and race against the clock to reach the finish line.

![React 19](https://img.shields.io/badge/React-19.0-61DAFB?style=for-the-badge&logo=react)
![Three.js](https://img.shields.io/badge/Three.js-r174-black?style=for-the-badge&logo=three.js)
![React Three Fiber](https://img.shields.io/badge/R3F-v9.1-black?style=for-the-badge)
![Rapier Physics](https://img.shields.io/badge/Rapier_Physics-WASM-orange?style=for-the-badge)
![Zustand](https://img.shields.io/badge/Zustand-v5.0-bear?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-v6.2-646CFF?style=for-the-badge&logo=vite)

---

## 🌟 Key Features & Advanced Highlights

### 🎲 Procedural Level Generation & Seeded Randomization
- **Modular Block System**: Courses are constructed procedurally using custom block components (`BlockStart`, `BlockSpinner`, `BlockLimbo`, `BlockAxe`, and `BlockEnd`).
- **Deterministic Seed Management**: Each course layout is dynamically randomized based on a reactive seed (`blocksSeed`), allowing infinite unique level combinations while maintaining deterministic rendering.
- **Dynamic Adaptive Bounds**: The perimeter wall geometry (`Bounds`) dynamically calculates and scales its length according to `blocksCount` to enclose the entire course.

### ⚡ WASM-Powered Physics Engine (Rapier 3D)
- **RigidBody Dynamics**: Realistic physical interactions with custom linear and angular damping, friction coefficients, and restitution (bounciness).
- **Raycasting Ground Detection**: Custom physics raycasting via `world.castRay()` prevents infinite mid-air jumps by casting downward vectors from the sphere origin to verify contact with surfaces (`timeOfImpact < 0.15`).
- **Kinematic Obstacles**: Obstacles utilize `kinematicPosition` physics bodies controlled via quaternions (`setNextKinematicRotation`) and vector translations (`setNextKinematicTranslation`) synchronized with the rendering loop.

### 🎥 Dual-Target Lerp Camera Tracking
- **Smooth Linear Interpolation**: Camera movement utilizes dual `Vector3.lerp()` smoothing algorithm for camera position and camera look-at target.
- **Dynamic Offset Calculation**: Follows player position in real-time while maintaining an optimal isometric view angle to prevent jarring transitions.

### 💡 Camera-Relative Dynamic Lighting & Shadow Mapping
- **Frustum-Optimized Directional Shadows**: The primary directional light tracks the player's Z-axis position in lockstep (`light.current.position.z` and `target.position.z`), ensuring maximum shadow resolution within a tightly bounded shadow camera frustum (`1024x1024` resolution map).

### ⚡ Zero-Re-Render UI & High-Precision Timer
- **Out-of-React HUD Engine**: High-frequency timer updates bypass React's standard reconciliation cycle by subscribing directly to the `@react-three/fiber` animation loop via `addEffect()`, modifying direct DOM node references (`textContent`) for steady 60+ FPS UI performance.
- **Selective State Subscriptions**: Powered by `zustand/middleware` with `subscribeWithSelector` for decoupled, performant state listening across 3D canvas and HTML DOM boundaries.

---

## 🛠️ Architecture & System Design

```
src/
├── index.jsx           # Application entry point, Canvas setup & KeyboardControls mapping
├── Experience.jsx      # Core R3F scene wrapper, Physics world initialization
├── Level.jsx           # Procedural level blocks, obstacle logic & dynamic boundaries
├── Player.jsx          # Ball physics body, movement impulses, raycasting jump & camera lerp
├── Lights.jsx          # Frustum-optimized shadow tracking lighting system
├── Interface.jsx       # Non-blocking HUD display, timer & on-screen control visualizer
├── style.css           # Custom styling for HUD, typography & responsive UI overlay
└── stores/
    └── useGame.jsx     # Zustand state store managing game phases, seeds & timing
```

### Game Phase State Machine

```mermaid
stateDiagram-v2
    [*] --> Ready: Initial Load / Restart Triggered
    Ready --> Playing: Any Movement Key Pressed (Timer Starts)
    Playing --> Ended: Marble Crosses Finish Line (Timer Stops)
    Playing --> Ready: Marble Falls Off Edge (Auto Reset & New Seed)
    Ended --> Ready: Click Restart Button / Reset Action
```

---

## 🔬 Deep Dive into Advanced Implementations

### 1. Physics Raycasting for Ground Detection (`Player.jsx`)
To avoid double-jumping in mid-air, the jump action executes a real-time Rapier raycast:
```javascript
const jump = () => {
    const origin = body.current.translation()
    origin.y -= 0.31 // Ray origin near bottom of sphere
    const direction = { x: 0, y: -1, z: 0 }
    const ray = new rapier.Ray(origin, direction)
    const hit = world.castRay(ray, 10, true)

    if (hit && hit.timeOfImpact < 0.15) {
        body.current.applyImpulse({ x: 0, y: 0.5, z: 0 })
    }
}
```

### 2. Kinematic Harmonic Oscillations (`Level.jsx`)
Limbo and Axe obstacles calculate sinusoidal translation coordinates based on delta time offsets:
```javascript
useFrame((state) => {
    const time = state.clock.getElapsedTime()
    const y = Math.sin(time + timeOffset) + 1.15
    obstacle.current.setNextKinematicTranslation({
        x: position[0],
        y: position[1] + y,
        z: position[2]
    })
})
```

### 3. Direct DOM Frame Synchronization (`Interface.jsx`)
Updating React state every frame at 60Hz causes heavy CPU re-renders. Bypassing React's Virtual DOM via R3F's `addEffect`:
```javascript
useEffect(() => {
    const unsubscribeEffect = addEffect(() => {
        const state = useGame.getState()
        let elapsedTime = 0
        if (state.phase === 'playing') elapsedTime = Date.now() - state.startTime
        else if (state.phase === 'ended') elapsedTime = state.endTime - state.startTime
        
        if (time.current) time.current.textContent = (elapsedTime / 1000).toFixed(2)
    })
    return () => unsubscribeEffect()
}, [])
```

---

## ⌨️ Controls & Input Mapping

| Key Input | Action |
| :--- | :--- |
| <kbd>W</kbd> / <kbd>↑</kbd> | Move Forward (Impulse + Torque Z-) |
| <kbd>S</kbd> / <kbd>↓</kbd> | Move Backward (Impulse + Torque Z+) |
| <kbd>A</kbd> / <kbd>←</kbd> | Move Left (Impulse + Torque X-) |
| <kbd>D</kbd> / <kbd>→</kbd> | Move Right (Impulse + Torque X+) |
| <kbd>Spacebar</kbd> | Jump (Raycast Surface Validated) |

---

## 💻 Tech Stack & Dependencies

| Library | Version | Purpose |
| :--- | :--- | :--- |
| **React** | `^19.0.0` | UI Component Framework |
| **Three.js** | `^0.174.0` | WebGL 3D Rendering Library |
| **@react-three/fiber** | `^9.1.0` | React Renderer for Three.js |
| **@react-three/drei** | `^10.0.4` | Useful Helpers & Controls for R3F |
| **@react-three/rapier** | `^2.0.0` | WASM-Powered 3D Physics Integration |
| **Zustand** | `^5.0.0` | Reactive State Management |
| **Vite** | `^6.2.2` | Lightning Fast Bundler & Dev Server |

---

## 🚀 Quick Start & Installation

### Prerequisites
- **Node.js** (v18.0.0 or higher recommended)
- **npm** or **yarn** / **pnpm**

### Step-by-Step Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/r3f-marble-race.git
   cd r3f-marble-race
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Start Development Server**
   ```bash
   npm run dev
   ```
   Open your browser at `http://localhost:5173` to play the game!

4. **Build for Production**
   ```bash
   npm run build
   ```
   The production-ready assets will be compiled into the `dist/` directory.

---

## ⚡ Performance Optimizations

- **Geometry Reusability**: Shared geometries (`BoxGeometry`) across all level blocks to reduce draw calls and memory allocation.
- **Flat Shading & Tone Mapping**: Customized material properties for optimal visual performance and minimal GPU shading overhead.
- **Delta-Scaled Physics Inputs**: All force impulses and rotation torque vectors scale with frame `delta` time to guarantee consistent player speed regardless of screen refresh rate (60Hz, 120Hz, 144Hz+).

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).
