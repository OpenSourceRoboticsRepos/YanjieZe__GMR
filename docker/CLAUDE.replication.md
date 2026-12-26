# CLAUDE.replication.md

Notes on the Docker replication. The repository's own `CLAUDE.md` is left as it is.

## What this is

GMR retargets human motion (BVH, SMPL-X, FBX, live streams) to humanoid robots by
frame-by-frame inverse kinematics (mink on MuJoCo). Paper: "Retargeting Matters:
General Motion Retargeting for Humanoid Motion Tracking" (ICRA 2026, arXiv 2510.02252).

## Build and run

See `docker/README.md`. CPU only, `MUJOCO_GL=osmesa`.

## Architecture

- `general_motion_retargeting/motion_retarget.py`: `GeneralMotionRetargeting.retarget(frame)`:
  scale around the root, offsets, then two IK stages (table 1: rotations and feet;
  table 2: rotations and positions), warm-started from the previous frame.
- `ik_configs/<source>_to_<robot>.json`: body pairs, weights, offsets, scales (`DOC.md`).
- `utils/lafan1.py`: BVH to per-body position (m, z up) and quaternion (wxyz).
- `scripts/`: command-line tools; the single-motion ones open a MuJoCo window.

## Things to know

- `retarget()` returns qpos: root xyz, root quaternion wxyz, joints. The saved LAFAN1
  pickles use xyzw; those of `xsens_bvh_to_robot.py` use wxyz.
- `scripts/bvh_to_robot_dataset.py` needs a CUDA device (`cuda:0` is fixed in the code);
  `docker/lafan1_eval.py` does the same retargeting on the CPU.
- The height step of the paper (subtract the lowest body height) is present there but
  switched off (`HEIGHT_ADJUST = False`).
- Create only one `mujoco.Renderer` per process with OSMesa; a second one gave black images.
