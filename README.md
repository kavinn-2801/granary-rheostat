# GRANARY RHEOSTAT

**GRANARY RHEOSTAT** is a 2D industrial electrical puzzle and grain-logistics game built with HTML5 Canvas, CSS3, Vanilla JavaScript, and the Web Audio API. Step into the boots of the Chief Granary Engineer, walk through ten progressively complex granary sectors, calibrate DC circuit rheostats using Ohm's Law ($I = V / R$), route conveyor diverters, manage multi-machine pipelines, and prevent dangerous electrical overloads.

---

## Screenshots

### Main Menu
![Main Menu](docs/screenshots/main-menu.png)

### Gameplay — Level 1 (First Grain)
![Gameplay Level 1](docs/screenshots/gameplay-level1.png)

### Interactive Rheostat Control Console
![Rheostat Console](docs/screenshots/rheostat-modal.png)

### Responsive Mobile Layout & Touch Controls
![Mobile Gameplay](docs/screenshots/mobile-gameplay.png)

---

## Main Features

- **10 Complete Handcrafted Levels** with escalating electrical and conveyor logistics puzzles.
- **Live Ohm's Law Electrical Simulation ($I = V / R_{\text{total}}$)** featuring resistance steppers, sliders, fine trimmers, ballast resistors, voltage tap selectors (`120 V` / `240 V`), and thermal overload breaker trips.
- **6 Real-Time Machine States:** `OFF`, `INSUFFICIENT POWER`, `OVERLOAD`, `READY`, `RUNNING`, and `COMPLETED`.
- **Animated 2.5D Granary Environment:** Moving chevron conveyor belts, flowing grain kernels, rotating machine rotors, animated electrical cable pulses, dust/spark particle systems, and locked security doors.
- **Animated 2D Engineer Character:** Breathing idle cycle, 4-phase walk animation, facing directions, interaction animations, and AABB collision detection.
- **Procedural Web Audio Synthesizer:** Menu, gameplay, victory, and game-over music plus dynamic SFX with master/music/SFX volume sliders and autoplay-safe initialization.
- **Persistent Progress (`localStorage`):** Saves unlocked levels, best scores, earned stars (out of 30), audio settings, and prevents duplicate score farming on replays.
- **Desktop & Mobile Responsive Support:** Keyboard controls, mouse/tap interaction, virtual touch D-pad & Interact button, and automatic viewport scaling without horizontal overflow.

---

## Technologies Used

- **HTML5** & **HTML5 2D Canvas**
- **CSS3** (CSS Grid, Flexbox, responsive media queries, custom industrial styling)
- **Vanilla JavaScript** (Modular ES5/ES6 UMD-style namespaces, `requestAnimationFrame` delta-time game loop)
- **Web Audio API** (Procedural synthesis for music and sound effects)
- **Web Storage API (`localStorage`)**

No external libraries, bundlers, or backend server required.

---

## Installation Instructions

1. Download or clone this repository:
   ```bash
   git clone https://github.com/<your-username>/granary-rheostat.git
   cd granary-rheostat
   ```
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari), **or** serve the directory with any static web server (see Local Development below).

---

## How to Play

1. Click **Start Game** from the Main Menu (or open **Level Select** to replay any unlocked level, or **How To Play** for an interactive Ohm's Law lab).
2. Walk around the granary floor to inspect **Power Breakers**, **Rheostat Consoles**, **Diverter Gates**, **Hoppers**, and **Security Doors**.
3. Ensure the required breaker switches are turned **ON** and diverter gates route grain to the proper destination silo.
4. Open each **Rheostat Console** and adjust resistance until the circuit current sits cleanly inside the machine's green safe operating band.
5. Open the grain **Hopper** feed gate to transport grain across conveyors, through processing machinery, and into target collection bins until 100% of objectives are satisfied.

---

## Keyboard Controls

| Key | Action |
| --- | --- |
| `W` / `Up Arrow` | Move Up |
| `S` / `Down Arrow` | Move Down |
| `A` / `Left Arrow` | Move Left |
| `D` / `Right Arrow` | Move Right |
| `E` (or `Space` in Arrows+Space preset) | Interact with nearby console, switch, gate, or hopper |
| `R` | Restart current level |
| `ESC` | Pause / Resume / Close modal |
| `Mouse Click` | Click nearby interactable objects on the canvas or UI buttons |

*(You can switch between `WASD + Arrows` and `Arrows + Space` presets in Settings.)*

---

## Mobile Controls

- **On-Screen Virtual D-Pad:** Smooth directional movement (auto-detected on touch devices or selectable in Settings).
- **INTERACT [E] Button:** Operates the nearest highlighted console, switch, or hopper.
- **Direct Tap:** Tap the glowing prompt pill at the bottom of the canvas or tap nearby machinery directly, and adjust rheostats using touch-friendly sliders and `-5 / -1 / +1 / +5 Ω` buttons.

---

## Rheostat Mechanics

Every machine operates under a simplified DC series circuit model:

$$I = \frac{V}{R_{\text{total}}}, \quad R_{\text{total}} = R_{\text{rheo}} + R_{\text{trim}} + R_{\text{motor}} + R_{\text{ballast}}$$

- **Resistance Too High $\rightarrow$ `INSUFFICIENT POWER`:** Current falls below the minimum required amperage ($I < I_{\min}$). Decrease resistance to raise current.
- **Resistance Too Low $\rightarrow$ `OVERLOAD`:** Excessive current ($I > I_{\max}$) heats machine windings. Raise resistance immediately before Overload Protection trips the circuit breaker (`OFF`) and deducts points!
- **Target Band Met $\rightarrow$ `READY` / `RUNNING`:** Safe current powers the machine to process grain along conveyors into storage silos.
- **Zero-Division Protection:** Minimum rheostat resistance is safely bounded above zero (`>= 5 Ω` in levels, clamped `>= 1 Ω` in the simulator).

---

## Description of All Ten Levels

1. **Level 1 — FIRST GRAIN:** Introduces movement, opening wheat hoppers, and calibrating your first rheostat (`120 V`, target `20–30 Ω` for `4.0–6.0 A`) to clean `100 kg` of wheat.
2. **Level 2 — CONVEYOR CHALLENGE:** Power on the main breaker, redirect a conveyor diverter gate away from the Reject Chute to Flour Bin A, and deliver `140 kg`.
3. **Level 3 — POWER CONTROL:** Introduces internal motor winding resistance (`10 Ω`) on a `180 V` line—calculate `R_total = R_rheo + R_motor` to deliver `180 kg` hulled barley.
4. **Level 4 — GRAIN STORAGE:** Manage two separate silos (`120 kg` Wheat, `120 kg` Barley), unlock an industrial storage bay door, and switch diverters cleanly without crop contamination.
5. **Level 5 — MACHINE BALANCE:** Switch a voltage tap from `120 V` to `240 V`, balance a coarse `6 Ω` console with a `1 Ω` fine trimmer, and re-balance mid-run when a heavy moisture batch spikes motor load.
6. **Level 6 — DUAL MACHINES:** Coordinate a sequential two-machine line—Grain Cleaner (`M1`) feeding a Surge Tank into Roller Mill (`M2`)—to grind `220 kg` final flour.
7. **Level 7 — PRODUCTION CHALLENGE:** Operate twin parallel lines (`180 kg` Fine Meal + `180 kg` Cracked Corn) sharing a master Conveyor Bus switch, South Bay security gate, and diverter.
8. **Level 8 — ADVANCED RHEOSTAT:** Solve a hardware range puzzle where the rheostat alone maxes out in overload—switch to `240 V` and engage the `+12 Ω` ballast resistor to stabilize Precision Polisher `M1` feeding Electro-Separator `M2`.
9. **Level 9 — GRANARY EMERGENCY:** Timed `120-second` crisis! Clear an active thermal overload on `M1`, restore diverter `D1`, tune `M2`, reset a tripped circuit breaker, and fill both silos (`120 kg` each) before time expires.
10. **Level 10 — FINAL GRANARY CHALLENGE:** Combine every mechanic across a 3-machine processing chain (`M1` Cleaner $\rightarrow$ `M2` Master Mill with `240 V` tap & `+10 Ω` ballast $\rightarrow$ East Wing Gate $\rightarrow$ `M3` Twin-Silo Packer with coarse/fine trimmers) to fill Reserve Silos A and B (`140 kg` each).

---

## Local Development Instructions

To serve the project locally via HTTP:

```bash
# Using Python 3
python -m http.server 8080

# Or using Node.js (npx serve)
npx serve .
```

Then open `http://localhost:8080` in your browser.

---

## GitHub Pages Deployment Instructions

1. Create a new repository on GitHub (for example, `granary-rheostat`).
2. Push this entire directory (ensuring `index.html` remains in the repository root):
   ```bash
   git init
   git add .
   git commit -m "Initial release of GRANARY RHEOSTAT"
   git branch -M main
   git remote add origin https://github.com/<your-username>/granary-rheostat.git
   git push -u origin main
   ```
3. In your GitHub repository, go to **Settings $\rightarrow$ Pages**.
4. Under **Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
5. GitHub Pages will publish your playable game at `https://<your-username>.github.io/granary-rheostat/`.

---

## License

Licensed under the [MIT License](LICENSE).
