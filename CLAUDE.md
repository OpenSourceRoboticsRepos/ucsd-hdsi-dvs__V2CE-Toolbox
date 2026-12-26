# CLAUDE.md

Guidance for working in this repository.

## What it is

Official code of "V2CE: Video to Continuous Events Simulator" (ICRA 2024, arXiv 2309.08891).
A video is turned into an event camera stream in two stages:

1. a 3D U-Net (`V2ce3d`) predicts event voxels (2 polarities x 10 time bins x 260 x 346) for
   16 consecutive frame pairs;
2. LDATI samples event time stamps from the voxels (no learning).

## Layout

- `v2ce.py`: the released tool, video or PNG folder in, event stream (`*-events.npz`) and
  event frame video out. Needs `weights/v2ce_3d.pt` (Google Drive link in `readme.md`) and CUDA.
- `scripts/`: network (`v2ce_3d.py`, `unet_2layer.py`, `submodules.py`), `LDATI.py`, `video_reader.py`.
- `train/`: the authors' raw training and test code (PyTorch Lightning 1.9).
  - `main.py --test_only`: Table I metrics on the MVSEC test split.
  - `scripts/data/data_paths_new.pkl`: the train/val/test split (2463/308/308 chunks).
  - `scripts/tools/MVSEC_data_utils.py`: MVSEC hdf5 to chunks of 17 frames.
  - `scripts/stage2/stage2_metrics.py`: time stamp metrics (Tables III and IV).

## Run

    python v2ce.py -i video.mp4 -b 4 --infer_type=center --write_event_frame_video

Input is resized to height 260; `center` crops the width to 346, `pano` tiles it.

## Docker (replication, no training)

- `Dockerfile`: Python 3.10, PyTorch 2.0.0 cu118.
- `docker/fetch_data.py <data>`: weights, and the 308 test chunks cut from the public MVSEC
  bags with HTTP range requests.
- `docker/run_demo.sh`: `STAGE=0` v2ce.py on one chunk, `1` Table I, `2` Tables III and IV,
  `summary` comparison with the paper, `all` (default).
- `docker/stage1.py`: runs `train/main.py --test_only` with the released weights (GPU, about
  17 minutes on a Quadro P3000; about 2 minutes per chunk on two CPU cores).
- `docker/stage2.py`: the authors' samplers with a vectorised rewrite of their
  `ts_diff_metric`; `--check` compares both. Runs on CPU or GPU, `SOURCES=gt|v2ce` selects one table.
- `docker/summary.py`: comparison with the paper and the PASS/FAIL line.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/ucsd-hdsi-dvs__v2ce-toolbox:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/ucsd-hdsi-dvs__v2ce-toolbox:demo osrr/ucsd-hdsi-dvs__v2ce-toolbox:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
