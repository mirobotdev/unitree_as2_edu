# unitree_as2_edu

Unitree As2 EDU and As2-W EDU open-source code, curated by [MiRobot](https://www.mirobot.ai) for **ROKO**, MiRobot's robotics programming IDE.

This repository brings Unitree Robotics' publicly released code for the **Unitree As2** quadruped and its wheeled **As2-W** variant together in one place, keeps it in sync with the original repositories, and is the base that ROKO integrates with.

> All code under `upstream/` is © Unitree Robotics (HangZhou YuShu Technology Co., Ltd) and is redistributed unmodified under its original licence. See [NOTICE.md](NOTICE.md).

## Which robots this is for

The As2 comes in **AIR**, **PRO** and **EDU** versions. Unitree lists secondary development (SDK access) as supported on the **EDU** only, so this code runs on:

- **As2 EDU**
- **As2-W EDU** (wheeled; 16 motors: 12 leg joints plus 4 wheels). Unitree's public code for the As2-W is currently its robot description (URDF) only; the As2 SDK examples are the starting point.

It does **not** run on the As2 AIR or As2 PRO. The **A2** is a different, larger robot; see [unitree_a2](https://github.com/mirobotdev/unitree_a2).

Unitree's public As2 SDK currently covers **sport (high-level) control, robot state and audio**. There is no public low-level motor-control example for the As2 yet.

### Model support by component

| Component | As2 EDU | As2-W EDU | Notes |
|---|---|---|---|
| unitree_sdk2 | ✅ | Untested | As2 client API in `include/unitree/robot/as2` (sport, audio); examples in `example/as2` |
| unitree_sdk2_python | ✅ | Untested | `unitree_sdk2py/as2` module (sport); examples in `example/as2` |
| unitree_ros2 | ⚠️ Untested | Untested | No As2 examples. The As2 publishes the same `unitree_go` `SportModeState` message type the Go2 uses (topic `rt/lf/sportmodestate`), so the ROS 2 messages should read its state |
| unitree_mujoco | ✅ | ❌ | `unitree_robots/as2` model and terrain scenes |
| unitree_rl_mjlab | ✅ | ❌ | As2 velocity training tasks (no As2 deployment code yet) |
| unitree_ros | ✅ | ✅ | `robots/as2_description` and `robots/as2w_description` (URDF, meshes) |

## Getting the code

```bash
git clone --recurse-submodules https://github.com/mirobotdev/unitree_as2_edu.git
```

Already cloned without submodules?

```bash
git submodule update --init --recursive
```

`upstream/unitree_ros` is large (about 1.4 GB) because it holds descriptions for every Unitree robot; if you don't need it, clone without `--recurse-submodules` and fetch only the ones you want, e.g. `git submodule update --init upstream/unitree_mujoco upstream/unitree_rl_mjlab`.

## What's inside

| Folder | Original repository | What it is | Licence | How it's included |
|---|---|---|---|---|
| `upstream/unitree_sdk2` | [unitreerobotics/unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | Official C++ SDK: As2 sport control, state and audio | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_sdk2_python` | [unitreerobotics/unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) | Python interface for unitree_sdk2 | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_ros2` | [unitreerobotics/unitree_ros2](https://github.com/unitreerobotics/unitree_ros2) | ROS 2 messages and examples for Unitree robots over DDS | BSD-3-Clause | Copied (subtree) |
| `upstream/unitree_mujoco` | [unitreerobotics/unitree_mujoco](https://github.com/unitreerobotics/unitree_mujoco) | MuJoCo simulator that runs the same SDK code as the real robot | BSD-3-Clause | Linked (submodule; ~330 MB) |
| `upstream/unitree_rl_mjlab` | [unitreerobotics/unitree_rl_mjlab](https://github.com/unitreerobotics/unitree_rl_mjlab) | Reinforcement learning on MuJoCo, with As2 training tasks | Apache-2.0 | Linked (submodule; ~270 MB) |
| `upstream/unitree_ros` | [unitreerobotics/unitree_ros](https://github.com/unitreerobotics/unitree_ros) | ROS 1 robot descriptions, including As2 and As2-W (URDF, meshes) | BSD-3-Clause | Linked (submodule; ~1.4 GB) |
| `roko/` | — | MiRobot's ROKO integration for As2 EDU and As2-W EDU | Apache-2.0 | MiRobot code |

`platform.yaml` is the machine-readable version of this table that ROKO reads.

## Requirements (from Unitree's documentation)

- Ubuntu 20.04 or 22.04, x86_64 or aarch64
- ROS 2 Humble (recommended) or Foxy, with Cyclone DDS
- A wired Ethernet connection to the robot for SDK and ROS 2 control

## Keeping in sync with Unitree

A GitHub Action (`.github/workflows/sync-upstream.yml`) runs weekly. It pulls Unitree's latest changes into `upstream/` and opens a pull request for review, so nothing changes on `main` without a check. You can also run it by hand from the **Actions** tab, or locally:

```bash
./scripts/sync_upstream.sh
```

Files under `upstream/` are not edited in place. MiRobot fixes to Unitree code are offered back to Unitree as pull requests, and MiRobot's own work goes in `roko/`.

## Licence

MiRobot's own code in this repository is licensed under the [Apache License 2.0](LICENSE). Code under `upstream/` keeps the licence of its original repository. See [NOTICE.md](NOTICE.md).

"MiRobot" and "ROKO" are trademarks of MiRobot Global Pty Ltd. "Unitree", "As2" and "As2-W" belong to HangZhou YuShu Technology Co., Ltd. The Apache licence grants no trademark rights.
