# FEAT_Descriptor_ZippyPoint

**PAI-SG Phase 11 `ZippyPoint` - S-verification FAILED - challengers welcome**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| ZippyPoint | `representation.feature_embedding` | supervised (synthetic homographies) | from_scratch, S budget | fail(not_converging) | 0.044 | 0 / 1 |

## Method

Binarised convolutions and binary descriptors. Reference: the same matches shuffled; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Kanakis et al., ZippyPoint: Fast interest point detection, description, and matching through mixed precision discretization, CVPRW 2023

## Results

Data: KITTI Object images (grey, 128x416, frames 0-2999, every 5th frame is test) and random homographies of them with exact ground truth; 300 test pairs.

Value: MMA@3px of mutual matches of 256 key points.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `fm_zippypoint` | 0.044 | 0.028 | 0.228 | 4.855 -> 4.502 | fail(not_converging) |

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 392570 |
| bs | 8 |
| mutual_matches | 18.04 |
| simple_reference | 0.0281 |
| train_min | 9.0 |
| peak_vram_gb | 1.21 |

</details>

Planar synthetic motion only: this says nothing about real viewpoint change, day/night or indoor benchmarks.

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`fm_zippypoint`): fail(not_converging) - last10/first10=0.927 > 0.8

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `fm_zippypoint_model.pth` (1.6 MB), SHA-256 `ef9b422dce1b8917badf55d0ce9e279c1147532cd36a82663960192c62a108f9`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_match.py --model zippypoint --name fm_zippypoint
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
