# Drug-Microbiome-prediction-using-GNN
# Predicting Gut-Microbiome Drug Metabolism with Graph Neural Networks

Which gut bacterium changes which drug? Given a drug and a bacterial strain, the models predict whether the strain biotransforms the drug (binary link prediction).

**[Open the live demo]( https://drug-microbiome-predictions-using-gnn.github.io/Drug-Microbiome-prediction-using-GNN/)**: pick a drug to see the ranked strains and the graph. The demo shows precomputed results, not live model inference.

## Data

- **Labels:** Zimmermann et al. 2019, covering 271 drugs × 76 gut strains = 20,596 measured pairs (12.8% positive)
- **Enzyme and diet layers:** MASI v2.0 and MagMD, filtered to prevent label leakage

## Method

- **Graph:** drug, strain, enzyme and food nodes
- **Models:** Random Forest, XGBoost, GCN, GAT
- **Splits:** random, unseen drug, unseen strain, unseen species (5 seeds each)
- **Metric:** PR-AUC (a random classifier scores about 0.13)

## Results

PR-AUC, mean of 5 seeds, using drug and microbiome information:

| Split | Random Forest | XGBoost | GCN | GAT |
|---|---|---|---|---|
| Random | 0.785 | 0.793 | 0.831 | 0.833 |
| Unseen drug | 0.292 | 0.267 | 0.355 | 0.326 |
| Unseen strain | 0.792 | 0.784 | 0.771 | 0.778 |
| Unseen species | 0.805 | 0.800 | 0.777 | 0.789 |

![Ablation results](results/zimmermann/ablation_pr_auc.png)

**Key findings**

- Microbiome information improves every model.
- The GNN lead is small, and mostly disappears on the random split once XGBoost also gets a strain ID.
- Enzyme and diet layers add no measurable gain with the available data.

## Run it

```bash
git clone https://github.com/noorcissist/Drug-Microbiome-prediction-using-GNN.git
cd Drug-Microbiome-prediction-using-GNN
pip install -r requirements.txt
python -m pytest tests -q
python scripts/run_experiments.py --data data/zimmermann --out results/zimmermann --seeds 0 1 2 3 4
```

Web app:

```bash
pip install -r app/requirements.txt
python app/server.py    # http://127.0.0.1:5000
```

## Project layout

| Folder | Contents |
|---|---|
| `src/gutdrug/` | Core package |
| `scripts/` | Data preparation, experiments, figures |
| `data/` | Real and synthetic datasets |
| `results/` | Tables and figures |
| `app/` | Web app |
| `docs/` | Live demo page (GitHub Pages) |
| `tests/` | Automated tests |

## Limitations

- Hyperparameters were not tuned on the real data.
- Unseen-drug prediction remains weak.
- Model scores are likelihoods, not experimental or clinical evidence.

## Authors

Fatima Noureen and Mahnoor, MS AI & Autonomous Systems
