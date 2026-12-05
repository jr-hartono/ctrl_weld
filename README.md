# ctrl_weld

**Team ConstructCrew** · [Construction Robotics Hackathon 2026](https://ctrl-rwth.de/events/ctrl-hackathon-2026) (27–29 Nov) by the Construction Technology and Robotics Laboratory (CTRL e.V.) · Challenge *Weld the Cage* by nesseler

🏆 **Winner of the "Cleanest Code" prize, sponsored by OpenAI**

An ABB cobot with a wrist-mounted depth camera scans the rebar cage, matches it to the cage's CAD model and moves a weld torch to each planned crossing at a tilted weld angle, without collisions. It runs in a MuJoCo simulation and on the real robot.

https://github.com/user-attachments/assets/755c4c4e-f8fd-423e-8d6b-618bb2d2119f

## How it works
The robot scans the cage with the D405 depth camera from three poses and fits the point cloud to the CAD model (IFC or GLB) to find the cage pose. For each planned crossing it takes a close-up, measures the two real bars, and moves the torch straight into a 35° weld pose. An operator web UI and a Rerun digital twin show the progress.

## Pipeline
```
 IFC / GLB ─► cage model ─► tie/weld split ─┐
                                            ▼
 wrist depth ─► survey scan ─► cage pose (grid-aware fit) ─► per crossing: close-up ─► weld pose ─► MoveIt ─► FollowJointTrajectory
 (sim or real)  (3 views)      OK / AMBIGUOUS / FAILED                    (2 bar fits)  (35° tilt)   (collision-free)  (sim or ABB EGM)
                                                                                                                         │
                           Operator web UI + Rerun digital twin: robot, cloud, cage, crossings by state ◄────────────────┘
```
How it works and the operator procedure: [`docs/localization.md`](docs/localization.md).

## Quickstart (Docker only)
Requires Docker with Compose and the NVIDIA Container Toolkit. No host ROS install is used.
```bash
make setup    # build the image (ROS 2 Jazzy, MoveIt 2, MuJoCo, Open3D, Rerun)
make doctor   # versions, ABB xacro, MuJoCo EGL render, DDS loopback
make build    # colcon build of ros2_ws into this checkout
make test     # pytest + colcon test
make help     # all targets

make cage CONFIG=beam SEED=0           # ground-truth cage -> data/cages/beam_s0.json
make cage CONFIG=st1000                # real ST1000 cage imported from the organizers' GLB (docs/test_stand.md)
make urdf                              # cell URDF (robot + weld head + camera + stand) -> data/urdf/cell.urdf
make viz-demo MODE=web CAGE=beam       # offline twin, open http://localhost:9090/?url=ws://localhost:9877
make viz-fake                          # live twin node fed by fake ROS sources (same URL)
make sim CAGE=beam SIM_ARGS="twin:=true"  # MuJoCo sim + live twin (same URL)
make sim-smoke                         # headless sim check: joint states, camera, trajectory, ground truth
make sim CAGE=st1000 CELL=test_stand_short  # lab test stand: real cage on sawhorses, robot at the short side (or test_stand_long)

# Cage localization and weld visits (docs/localization.md)
make loc-sim LOC_ARGS='as_built:={"shift":0.1}'  # sim + move_group + localize node, cage moved 0.1 m
make localize                          # one round: scan, cage pose, close-ups, weld poses
make ui                                # operator web UI at http://localhost:8090
make eval-loc CAGE=st1000 CELL=test_stand_short SEEDS=0-19  # localization metrics on perturbed cages

# Real robot over EGM (docs/real_robot.md)
make real-mock                         # real stack with mock hardware (no robot)
make egm-fake  &  make real            # real driver against a fake ABB controller
make real REAL_ARGS="twin:=true"       # REAL ROBOT (start CtrlWeldEGM.mod on the controller)
make jog JOINT=joint_6 DELTA=5 CONFIRM=1  # first-motion test: one joint, 5 deg and back, 5 deg/s

# RealSense D405 (docs/camera.md)
make camera-udev                       # HOST, once: udev rules, then re-plug
make camera-snap                       # RGB + depth PNGs + intrinsics check -> data/camera/
make camera-view                       # live RGB / depth / cloud in the Rerun web viewer
make camera                            # ROS 2 driver on /camera/... (same topics as the sim)

# Hand-eye calibration of the wrist camera (docs/calibration.md)
make calib-capture SESSION=s1          # live board detection + capture views with FlexPendant poses
make calib-solve SESSION=s1 APPLY=1    # tool0 -> camera, written into configs/camera/d405.yaml
```

## Hardware
| Thing | Model | Config |
|---|---|---|
| Robot | ABB GoFa CRB 15000-12/1.27 (OmniCore, RobotWare 7.21.6; `ros-industrial/abb` description, `abb_ros2` EGM driver) | `configs/robot/gofa_crb15000_12_127.yaml` |
| Camera | Intel RealSense D405 (librealsense 2.59.1, `realsense2_camera`) | `configs/camera/d405.yaml` |
| Weld head | parametric primitives on `tool0` | `ctrl_weld_description` |
| ROS names | `configs/topics.yaml` | remap at launch |

The industrial problem and metrics: [`docs/challenge.md`](docs/challenge.md). How the robot finds the cage and visits the crossings: [`docs/localization.md`](docs/localization.md). Lab test stand in the sim: [`docs/test_stand.md`](docs/test_stand.md). Digital twin: [`docs/twin.md`](docs/twin.md).

Pinned versions: [`docs/VERSIONS.md`](docs/VERSIONS.md). Decisions: [`docs/decisions/`](docs/decisions/).
