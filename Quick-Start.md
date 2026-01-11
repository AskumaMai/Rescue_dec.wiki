Here, we provide a full quick start that you can follow (brainlessly) to run rescue.

To allow a quick start, all the file directories and names as well as other training parameters are stored as Default and are tunable. Please find out more through [Usage](https://github.com/AskumaMai/Rescue_dec/wiki/Usage) or the command `--help` after each function.

## Working directory preparation

Please either prepare your own `celltypes.txt` and `counts.txt` or simply use our prepared sets and put them in a folder under working directory as `.\data\`

## Simulation

Here, we simulate 3 datasets:
- n_samples = 4000 for training
- n_samples = 1000 for validation
- n_samples = 500 for prediction

```bash
rescue simulate -n 4000 --out_name train
rescue simulate -n 1000 --out_name test
rescue simulate -n 500 --out_name pred
```

You should find `train.h5ad`, `test.h5ad`, and `pred.h5ad` in working directory. 


## Training

We recommend training 500 epochs as it normally performs well and require much less time than full 1500 epochs

```bash
rescue train -e 500 
```

You should have three new files created as the training goes:
- `loss_ccc_joint.png` shows the change in ccc and loss across epoches
- `training_log.csv` stores the loss and ccc for every epoch for reconstructing visualization
- `model.pt` store the model
<img width="800" height="500" alt="loss_ccc_joint" src="https://github.com/user-attachments/assets/6cc981ef-56b4-4a0a-a585-c1668899ae5f" />


## Prediction

You can easily do the prediction using:

```bash
rescue predict
```

This results in the prediction result file `model_outputs.txt`


## Evaluation

If you want to get a quick idea of how well the model is, just simply use our evaluation function:

```bash
rescue evaluate
```

This would produce two diagrams:
- `Correlation_plot.png`
- `RMSE_plot.png`



## Further Information

Again, all the params used are stored as default to allow a quite start. We provide a lot of tunable params in rescue and they can easily being accessed through our [Usage](https://github.com/AskumaMai/Rescue_dec/wiki/Usage) page or using the `--help` command following every function.