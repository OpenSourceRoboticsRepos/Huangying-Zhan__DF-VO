# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

DF-VO, frame-to-frame monocular visual odometry (ICRA 2020 "Visual Odometry Revisited: What Should Be Learnt?" and the
extended report arXiv 2103.00933). Two pretrained networks give single-view depth (monodepth2) and optical flow
(LiteFlowNet); the pose comes from classic geometry. Plain Python, no build step, no tests, no ROS.

## Run

```bash
python apis/run.py -d options/examples/default_configuration.yml -c options/examples/kitti_stereo_train_icra.yml --no_confirm -s 10
python tools/evaluation/odometry/eval_odom.py --result result/stereo/0 --align 6dof   # asks y/n on stdin
```
`-c` is merged over `-d`. `*_icra.yml` are the settings of the ICRA paper (370x1226, no fine-tuning); `*_extend.yml` turn on
online fine-tuning of the flow network. Use `6dof` for the stereo-trained depth model and `7dof` for Mono-SC, as in the paper.
All commands are run from the repository root. `scripts/experiment.sh` lists the ablations.

## Architecture

- `apis/run.py`: configuration, seed, `libs/dfvo.py:DFVO`. `DFVO.main()` loops over frames: read image, `deep_model_inference()`,
  `tracking()`, drawing, and at the end writes `<result_dir>/<seq>.txt` (KITTI format, starting at the first ground-truth pose).
- `libs/deep_models/`: depth (`depth/monodepth2`), flow (`flow/lite_flow_net`, correlation layer written in CUDA through CuPy; importing
  it needs a GPU), experimental HD3 and pose networks. `flow/deep_flow.py` holds the forward-backward consistency check.
- `libs/matching/`: selection of the best 2D-2D matches by flow consistency (`local_bestN`: 10x10 cells, 2000 points).
- `libs/tracker/E_tracker.py`: essential matrix with repeated RANSAC, model choice by GRIC, scale from triangulated depth against
  CNN depth (scikit-learn RANSAC). `pnp_tracker.py` is the fallback.
- `libs/datasets/`: loaders. For `kitti_odom`: `<img_seq_dir>/<seq>/{calib.txt,image_2/%06d.jpg}`; the extension is `image.ext`.
- `tools/evaluation/odometry/kitti_odometry.py`: evaluator (t_err, r_err, ATE, RPE).

## Version-sensitive points

- `F.grid_sample` is called without `align_corners`. The code was written for PyTorch 1.1 (behaves as `True`); since 1.3 the default
  is `False`, which shifts the flow warping. `docker/run_dfvo.py` restores the old default.
- CuPy 8 dropped `cupy.util`, later versions `cupy.cuda.compile_with_cache` (`correlation.py`); NumPy 1.24 dropped `np.int`.
- `max_depth` is in the units of the depth model. Mono-SC depth is about 5 times too large, so 50 cuts it at about 10 m. 200 helps on sequence 10, not on 09; it is set in
  `ablation_depth_mono_sc.yml` and release v0.1. `kitti_mono_sc_train_icra.yml` and `_extend.yml` do not set it and inherit 50.
- The `*_icra.yml` files use GRIC model selection and local best-N matches (2021 report). The ICRA paper describes a flow threshold
  of 5 pixels and global best-N; that code is release v0.1 (`363a3f7`), which has other file names and reads PNG images.
- With `visualization.enable: True` the drawer calls `cv2.imshow`, so it needs a display.

## Docker

`Dockerfile` (usage in its header): Python 3.6, PyTorch 1.7.1 and CuPy 7.8 on CUDA 11.0, other packages as in `envs/requirement.yml`.
- `docker/fetch_data.py`: weights and trajectories from the authors' Dropbox, and KITTI 09 and 10 from the raw data server, no account.
- `docker/run_dfvo.py`: headless run of one sequence with the authors' configuration.
- `docker/run_v01.py`: the same for release v0.1, which the image holds in `/opt/dfvo_v0.1` (`-e RELEASE=v0.1` in the demo).
- `docker/run_demo.py`: runs, evaluates with both evaluators, compares with Table I, prints `[demo] RESULT`.
  The default (this tree, `*_icra.yml`) ends with FAIL: the rotation error is above the limit. Release v0.1 is closer to the paper.
- `docker/evaluate.py`: independent evaluator, NumPy only.
