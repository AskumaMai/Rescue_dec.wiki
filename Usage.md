# Usage

The Rescue standard workflow involves three steps:

- `rescue simulate`
- `rescue train`
- `rescue predict`

and an additional evaluation step if you want to benchmark the model through plots:

- `rescue evaluate`

In the `simulate` step, Rescue performs random sampling on the scRNA-seq data to produce artificial data for training and validation. 

In the `train` step, Rescue uses the simulated bulk datasets to train our model.

Finally, in the `predict` step, Predictions are generated from the trained models from either simulated data (evaluation of model) or real bulk RNA-seq data

## rescue simulate

```bash

```
