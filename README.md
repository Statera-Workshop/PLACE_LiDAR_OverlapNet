# PLACE_LiDAR_OverlapNet

**PAI-SG Phase 11 `OverlapNet` - S-verification FAILED - challengers welcome**

> Trained and tested on KITTI Object (CC BY-NC-SA 3.0): **the released weights are for non-commercial use only**; the data are not included.

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| OverlapNet | `representation.feature_embedding` | supervised (place identity) | from_scratch, S budget | fail(below_min) | 0.872 | 0 / 5 |

## Method

Siamese range-image encoder with a delta head (overlap) and a correlation head (yaw). The overlap label is a function of the known shift; normals and semantics are not used. Reference: 32-bin height histogram of the single cloud; minimum = reference + 0.05 (above 0.90: half of its remaining error must go). **Limit of this test:** the query comes from the same scan, so the height histogram used as the reference hardly changes, and it gets stronger with more points (8,192 here, 1,024-2,048 for some other models of this series). The minimum is therefore high (0.92-0.93), and a failure here does not show that the method is weaker than models with a lower minimum. The minimum was fixed before the runs and was not changed.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Chen et al., OverlapNet: Loop closing for LiDAR-based SLAM, RSS 2020

## Results

Data: KITTI Object LiDAR scans; the query uses other points of the scan, a shift up to 2 m and any yaw.

Value: recall@1.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `ps_overlapnet` | 0.872 | 0.868 | 0.918 | 1.944 -> 1.191 | fail(below_min) |
| 778 | `ps_overlapnet_s778` | 0.855 | 0.868 | 0.918 | 1.913 -> 1.211 | fail(below_min) |
| 779 | `ps_overlapnet_s779` | 0.862 | 0.868 | 0.918 | 1.902 -> 1.193 | fail(below_min) |
| 780 | `ps_overlapnet_s780` | 0.852 | 0.868 | 0.918 | 1.919 -> 1.195 | fail(below_min) |
| 781 | `ps_overlapnet_s781` | 0.853 | 0.868 | 0.918 | 1.905 -> 1.194 | fail(below_min) |

All 5 finished seeds: mean 0.859, range 0.852 - 0.872 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 255345 |
| train_min | 1.8 |
| simple_reference_recall1 | 0.8683 |
| peak_vram_gb | 0.23 |

</details>

Synthetic revisits only (KITTI Object has no second drive through a place).

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`ps_overlapnet`): fail(below_min) - 0.871666669845581 < 0.9183
- seed 778 (`ps_overlapnet_s778`): fail(below_min) - 0.8550000190734863 < 0.9183
- seed 779 (`ps_overlapnet_s779`): fail(below_min) - 0.8616666793823242 < 0.9183
- seed 780 (`ps_overlapnet_s780`): fail(below_min) - 0.8516666889190674 < 0.9183
- seed 781 (`ps_overlapnet_s781`): fail(below_min) - 0.8533333539962769 < 0.9183

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `ps_overlapnet_model.pth` (1.0 MB), SHA-256 `3a72c77e079e866358964d60eacd0a61baf8596cdcf0e0bc70b1a3626167ee81`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_seq.py --model overlapnet --name ps_overlapnet
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
