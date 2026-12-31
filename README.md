# FEAT_Descriptor_ZippyPoint

**PAI-SG Phase 11 `ZippyPoint` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| ZippyPoint | `representation.feature_embedding` | supervised (synthetic homographies) | from_scratch, S budget | pass | 0.912 | 8 / 8 |

## Method

Mixed precision: binary convolutions with real-valued shortcuts, real-valued layers where the resolution or width changes (8-bit in the paper), binary descriptors. Reference: the same matches shuffled; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Kanakis et al., ZippyPoint: Fast interest point detection, description, and matching through mixed precision discretization, CVPRW 2023

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: MMA@3px of mutual matches of 256 key points.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_zippypoint_v2` | 0.912 | 0.003 | 0.203 | 1.181 -> 0.672 | pass |
| 778 | `fm_zippypoint_v2_s778` | 0.869 | 0.005 | 0.205 | 1.163 -> 0.654 | pass |
| 779 | `fm_zippypoint_v2_s779` | 0.898 | 0.005 | 0.205 | 1.154 -> 0.660 | pass |
| 780 | `fm_zippypoint_v2_s780` | 0.762 | 0.004 | 0.204 | 1.177 -> 0.657 | pass |
| 781 | `fm_zippypoint_v2_s781` | 0.879 | 0.005 | 0.205 | 1.169 -> 0.664 | pass |
| 782 | `fm_zippypoint_v2_s782` | 0.816 | 0.005 | 0.205 | 1.169 -> 0.656 | pass |
| 783 | `fm_zippypoint_v2_s783` | 0.773 | 0.005 | 0.205 | 1.200 -> 0.652 | pass |
| 784 | `fm_zippypoint_v2_s784` | 0.770 | 0.005 | 0.205 | 1.176 -> 0.652 | pass |

All 8 finished seeds: mean 0.835, range 0.762 - 0.912 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 392570 |
| bs | 8 |
| mutual_matches | 180.9733 |
| simple_reference | 0.0035 |
| train_min | 9.1 |
| peak_vram_gb | 1.16 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

## Earlier version (kept)

First version: an error of this re-implementation, not of ZippyPoint: the binary layers had no real-valued shortcuts and the descriptor was not scaled before binarisation, so the network hardly learned; v2 adds both.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_zippypoint` | 0.044 | 0.028 | 0.228 | 4.855 -> 4.502 | fail(not_converging) |

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_zippypoint_v2_model.pth` (1.6 MB), SHA-256 `7a47a4ad57602be3eb049e963bde37d8172df4467db864f267082b7bdf50aa80`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model zippypoint --name fm_zippypoint_v2
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
