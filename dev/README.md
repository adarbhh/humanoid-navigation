# dev/

Debugging and inspection scripts used during development. They are not part of the
evaluation pipeline (`make batch`, `make report`, `make test`) and nothing else imports them.

Run them from the repository root inside the `robotics-assignment` conda environment, e.g.:

```
conda run -n robotics-assignment python dev/view_maze.py --seed 42
```

| Script | Purpose |
|---|---|
| `view_maze.py` | Open a generated maze in the MuJoCo viewer |
| `view_g1.py` | Open the bare G1 model in the viewer |
| `inspect_g1.py` | Print G1 model structure (bodies, joints, sensors) |
| `inspect_joints.py` | Print joint names and limits in the maze scene |
| `inspect_mjspec_api.py` | Explore the MuJoCo `MjSpec` API |
| `inspect_waypoints.py` | Print the solution waypoints for a seed |
| `check_centered_path.py` | Check that the planned path stays centred in corridors |
| `debug_planner.py` | Debug planner output on a seed |
| `debug_gait.py` | Debug the kinematic gait |
