This simulation code package reproduces Figs. 3–5 of the following paper [1].

[1] C. Zhen, Z. Wan, A. Liao, N. Zlatanov, and Z. Gao, “Deep Reinforcement Learning-Enabled Adaptive Pilot Placement and Channel Extrapolation for Movable Antenna Systems,” *IEEE Trans. Veh. Technol.*, to appear.

## Steps

1. Install Matplotlib with `python -m pip install matplotlib`.
2. Run `python reproduce_figures.py` from the project root.
3. Open `figures/` to view the PDF and PNG plots generated from `figure_data.json`.

For training, install `requirements.txt` with `python -m pip install -r requirements.txt`. Place `train.npy` and `val.npy` in `data/s2d_umi_ref_v2_spacing15/` as float32 arrays of shape `[samples, 8, 2, 16, 32]` with real and imaginary parts on axis 2. Datasets and checkpoints are not included.

```bash
python scripts/train.py --config configs/s2d_cen_full.json
python scripts/train_apn.py --config configs/apn_optimized.json
python scripts/finetune_cen_apn_masks.py --config configs/s2d_cen_apn_mask_ft.json
```

For the FiLM ablation, repeat the second command with `configs/apn_wo_film.json`.

The code was tested with Python 3.12 and PyTorch 2.8.

For questions, contact Ziwei Wan (ziweiwan@bit.edu.cn) or Zhen Gao (gaozhen16@bit.edu.cn).

## Citation

If you use this code in your research, please cite our paper.

```bibtex
@article{zhen2026adaptive,
  title   = {Deep Reinforcement Learning-Enabled Adaptive Pilot Placement and Channel Extrapolation for Movable Antenna Systems},
  author  = {Zhen, Cheng and Wan, Ziwei and Liao, Anwen and Zlatanov, Nikola and Gao, Zhen},
  journal = {IEEE Transactions on Vehicular Technology},
  note    = {To appear}
}
```
