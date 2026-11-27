# TMRC

Official code of **TMRC** (temporal multi-features representation learning-based clustering), a time-series
clustering method that learns representations from several temporal features of each series.

> Paper: *Temporal multi-features representation learning-based clustering for time-series data*, IEEE Access 12
> (2024) 87675–87690. https://doi.org/10.1109/ACCESS.2024.3417888
>
> Author: Jaehoon Lee ([@ijaehun](https://github.com/ijaehun)) · questions via GitHub Issues

<p align="center">
  <img src="figures/overallframework.png" alt="TMRC overall framework" width="100%"/>
</p>

## Model

```
input series -> VMD (K intrinsic mode functions) -> one LSTM autoencoder per mode
             -> concatenated representations -> TimeSeriesKMeans
```

Clustering is evaluated with the Rand Index (RI) and normalized mutual information (NMI).

## Repository

```
main.py                  entry point: grid search over K and hidden size, or a single run
src/model.py             VMD, LSTM autoencoder, clustering and evaluation
src/data_loader.py       UCR data loading
src/utils.py             result files and summaries
run_experiments.bat      all 36 datasets, full grid search
run_quick_test.bat       all 36 datasets, one setting each
run_single_dataset.bat   one dataset, full grid search
```

## Installation

```bash
# PyTorch for your CUDA version: https://pytorch.org/get-started/locally/
pip install -r requirements.txt
```

## Data

UCR archive files are read from `datasets/UCR/<name>/<name>_TRAIN.tsv` and `<name>_TEST.tsv` (set by `--data_dir`).
The 36 datasets used in the paper:

```
ArrowHead, Beef, BeetleFly, BirdChicken, Car, ChlorineConcentration, Coffee, DiatomsizeReduction,
Dist.phal.outl.agegroup, Dist.phal.outl.correct, ECG200, ECGFiveDays, GunPoint, Ham, Herring, Lighting2, Meat,
Mid.phal.outl.agegroup, Mid.phal.outl.correct, Mid.phal.TW, MoteStrain, OSULeaf, Plane, Prox.phal.outl.ageGroup,
Prox.phal.TW, SonyAIBORobotSurface, SonyAIBORobotSurfaceII, SwedishLeaf, Symbols, ToeSegmentation1,
ToeSegmentation2, TwoLeadECG, TwoPatterns, Wafer, Wine, WordsSynonyms
```

## Experiments

```bash
# one dataset, grid search over K and hidden size
python main.py --dataset ECG200 --K_list 2 3 4 5 6 --hidden_size_list 10 50 100 400 800 --output_dir results

# one dataset, first setting only
python main.py --dataset ECG200 --single_run
```

On Windows, `run_experiments.bat`, `run_quick_test.bat`, and `run_single_dataset.bat ECG200` run the same commands.
Each dataset writes `ri_<name>.csv`, `nmi_<name>.csv`, and `summary_<name>.csv` to `results/`.

| Argument | Default | Meaning |
|---|---|---|
| `--K_list` | 2 3 4 5 6 | numbers of VMD modes searched |
| `--hidden_size_list` | 10 50 100 400 800 1200 1600 2000 | LSTM hidden sizes searched |
| `--num_epochs` | 1001 | training epochs |
| `--lr` | 0.0002 | learning rate |
| `--num_layers` | 1 | LSTM layers |
| `--vmd_alpha`, `--vmd_tau`, `--vmd_tol` | 2000, 0.0, 1e-7 | VMD settings |
| `--seed` | 42 | random seed |
| `--dataset_list` | — | CSV file listing datasets to run |

## License

Apache License 2.0 (`LICENSE`).

## Citation

```bibtex
@article{lee2024temporal,
  title={Temporal multi-features representation learning-based clustering for time-series data},
  author={Lee, Jaehoon and Kim, Dohee and Sim, Sunghyun},
  journal={IEEE Access},
  volume={12},
  pages={87675--87690},
  year={2024},
  doi={10.1109/ACCESS.2024.3417888}
}
```
