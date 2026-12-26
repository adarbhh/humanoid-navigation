# Autonomous Maze Navigation: Unitree G1 Humanoid Robot

End-to-end autonomous navigation pipeline for the Unitree G1 humanoid robot in MuJoCo.
The robot navigates procedurally generated mazes using only onboard sensors — no ground-truth pose at any point.

**Result: 100% solve rate across 120 held-out seeds. Zero stuck events.**

**KPI report:** [adarbhh.github.io/humanoid-navigation/report/kpi_report.html](https://adarbhh.github.io/humanoid-navigation/report/kpi_report.html)

<p align="center">
  <img src="screenshot_demo.png" width="340" alt="Unitree G1 navigating inside the MuJoCo maze"/>
  &nbsp;&nbsp;&nbsp;
  <img src="mazes/seed00042_size10/maze_viz.png" width="340" alt="Seed 42 — 10×10 maze with solution path"/>
</p>
<p align="center">
  <em>Left: G1 navigating the maze in MuJoCo (t=17s, minimap overlay) &nbsp;|&nbsp; Right: Seed 42 — 10×10 maze with BFS solution path (46 waypoints, 62 m)</em>
</p>

---

## Quick Start

### 1. Setup (one command)

**Windows:**
```
setup.bat
```

**Linux / macOS:**
```
make setup
```

This installs MuJoCo, downloads the G1 model, and creates the `robotics-assignment` conda environment with all pinned dependencies.

### 2. Run the live demo

**Linux / macOS:**
```
make demo SEED=42
```

**Windows:**
```
demos\demo.bat 42
```

A MuJoCo viewer opens. The robot navigates a maze it has never seen, in real time.
You can pass any integer seed — a fresh maze is generated on the fly, no pre-caching.

---

## Entry Points

| Command | Description |
|---|---|
| `make demo SEED=<n>` | Live demo — watch the robot navigate a seeded maze |
| `make run SEED=<n>` | Headless single episode |
| `make record SEED=<n>` | Episode with full data recording (HDF5) |
| `make maze SEED=<n>` | Generate and inspect a maze without running the robot |
| `make batch` | Run all 120 held-out seeds headlessly and save KPIs |
| `make report` | Generate `report/kpi_report.html` from batch results |
| `make test` | Run the full test suite |

All commands use the `robotics-assignment` conda environment automatically.

---

## Reproduce the KPI Report

```
make batch       # runs 120 seeds, writes runs/batch_results.json
make report      # generates report/kpi_report.html
```

Open `report/kpi_report.html` in any browser. No server required.

`make report` reads `runs/batch_results.json`, so run `make batch` first. The report committed in this repository was generated from the 120-seed run.

---

## Project Structure

```
├── runner.py                  # Main episode runner
├── runner_dynamic.py          # Dynamic obstacle demo
├── runner_fault.py            # Sensor fault injection demo
├── Makefile                   # All entry points
├── setup.bat / setup.sh       # One-command environment setup
│
├── demos/                     # Windows demo launchers (.bat), run from anywhere
│   ├── demo.bat               # Live demo (A*)
│   ├── demo_dijkstra.bat      # Live demo with the Dijkstra planner
│   ├── demo_planner.bat       # Choose a planner: astar / dijkstra / wastar3 / wastar10
│   ├── demo_dynamic.bat       # Moving wall obstacle
│   ├── demo_fault.bat         # Locked knee joint (sensor fault)
│   └── demo_compare.bat       # Normal vs dynamic obstacle, side by side
│
├── maze/                      # Seeded procedural maze generator
├── navigation/                # Full navigation stack
│   ├── occupancy_grid.py      # LiDAR-based occupancy mapping
│   ├── localization.py        # IMU dead-reckoning
│   ├── planner.py             # BFS + Dijkstra + Weighted A*
│   └── controller.py          # Pure-pursuit controller
├── robot/                     # G1 model, sensors, recorder
│   ├── model/g1/              # MuJoCo XML model
│   ├── sensors.py             # LiDAR, IMU, camera interfaces
│   └── recorder.py            # Crash-safe HDF5 data logger
│
├── scripts/
│   ├── batch_eval.py          # Batch KPI evaluator
│   ├── benchmark_planners.py  # Planner timing benchmark
│   ├── compare_planners.py    # Dijkstra vs A* benchmark
│   └── download_models.py     # Fetch the G1 model assets
│
├── dev/                       # Debug / inspection scripts (see dev/README.md)
│   ├── README.md              # What each script does
│   ├── check_centered_path.py # Check the path stays centred in corridors
│   ├── debug_gait.py          # Debug the kinematic gait
│   ├── debug_planner.py       # Debug planner output
│   ├── inspect_g1.py          # Print G1 model structure
│   ├── inspect_joints.py      # Print joint names and limits
│   ├── inspect_mjspec_api.py  # Explore the MuJoCo MjSpec API
│   ├── inspect_waypoints.py   # Print solution waypoints
│   ├── view_g1.py             # View the bare G1 model
│   └── view_maze.py           # View a generated maze
│
├── seeds/
│   ├── held_out.txt           # 120 unseen evaluation seeds
│   └── seen.txt               # 10 seen seeds (overfit check)
│
├── runs/                      # Batch results, created by `make batch` (not stored in the repository)
├── report/
│   ├── generate_report.py     # KPI report generator
│   └── kpi_report.html        # Latest report
│
└── dashboard/                 # Live telemetry dashboard (browser)
```

---

## Navigation Stack

| Layer | Implementation |
|---|---|
| Perception | 16-ray 270° LiDAR ring on torso |
| Localisation | Seeded gyro-noise IMU dead-reckoning |
| Mapping | Known occupancy grid (0.1 m/cell, 0.3 m inflation) |
| Planning | BFS — corridor-centred waypoints |
| Control | Pure-pursuit (lookahead 0.6 m, max 0.35 m/s) |
| Locomotion | Kinematic freejoint (no joint-torque physics) |

---

## Additional Demos

**Windows:**
```
demos\demo_dynamic.bat 42       # Moving wall obstacle — robot stops and waits
demos\demo_fault.bat 42         # Locked knee joint — sensor fault resilience
demos\demo_compare.bat 42       # Two windows: normal vs dynamic obstacle side by side
```

**Linux / macOS:**
```
make demo-dynamic SEED=42    # Moving wall obstacle — robot stops and waits
make demo-fault SEED=42      # Locked knee joint — sensor fault resilience
```

---

## KPI Summary (120 held-out seeds)

| Metric | Value |
|---|---|
| Solve rate | 100% (95% CI 97%–100%) |
| Median time to goal | 171 s |
| Path efficiency | 0.838 (84% of optimal) |
| Stuck events | 0 |
| Min wall clearance | 0.271 m |

<p align="center">
  <img src="report/chart_path_efficiency.png" width="440" alt="Path efficiency distribution — 120 held-out seeds"/>
  &nbsp;
  <img src="report/chart_time_to_goal.png" width="440" alt="Time to goal distribution — 120 held-out seeds"/>
</p>
<p align="center">
  <em>Left: path efficiency distribution (median 0.838) &nbsp;|&nbsp; Right: time-to-goal distribution (median 171 s) — 120 held-out seeds</em>
</p>

---

## Requirements

- [Anaconda](https://www.anaconda.com/) or Miniconda
- Windows 10/11 or Ubuntu 20.04+
- 8 GB RAM minimum (16 GB recommended for batch runs)
- No GPU required

---

## License

The code in this repository is released under the [MIT License](LICENSE).
The Unitree G1 model files under `robot/model/g1/` keep their own license (`robot/model/g1/LICENSE`).
