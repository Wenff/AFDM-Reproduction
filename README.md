# AFDM Reproduction

This project provides code and data for reproducing the coded AFDM and deep-unfolded AFDM receiver experiments.

**[Download the reproduction package](./AFDM_Reproduction_Project.zip?raw=true)** and extract it. Each experiment folder contains English and Chinese READMEs.

| Folder | Contents |
| --- | --- |
| `Coded_AFDM` | MATLAB simulations for SVD-OAMP and exact MuLap-OAMP with and without LDPC, plus BLER and net spectral efficiency data and plotting code (Fig. 10). |
| `Unfolded_AFDM` | Training-channel generation, PyTorch training, MATLAB inference, trained checkpoints, BER data, and plotting code for unfolded OAMP and MAMP (Fig. 9). |

### Quick start

- To redraw the reported curves, open MATLAB R2023b in the relevant extracted folder and run `plot_fig10` or `plot_fig9a`, `plot_fig9b`, and `plot_fig9c`. These scripts read the archived CSV files.
- To retrain the unfolded detectors, run `generate_training_channels` in MATLAB, then run `prepare_data.py` followed by `train.py` in Python. See the experiment README for dependencies and inference commands.

## 中文说明

[下载复现工程 ZIP](./AFDM_Reproduction_Project.zip?raw=true) 并解压。`Coded_AFDM` 包含有无 LDPC 的链路仿真及 Fig. 10 的绘图数据。`Unfolded_AFDM` 包含深度展开的信道生成、训练、推理、权重和 Fig. 9 的绘图数据。

如只需重绘论文结果，可在对应目录运行绘图脚本，直接读取归档 CSV。如需从头训练，请依次运行 `generate_training_channels`、`prepare_data.py` 和 `train.py`。两个实验目录内均有中英文 README，列出了依赖、参数和运行命令。
