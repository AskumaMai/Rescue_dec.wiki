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

## scRNA-seq data preprocessing



## rescue simulate

After data preprocessing, you can use Rescue to simulate artificial training and validation data. To allow Rescue to find your dataset, **TWO** files need to be stored in the same directory and formatted like this:

`DATA_.txt` for counts data
`DATA_celltypes.txt` for cell type labels

where `DATA` is the name code of the dataset which needs to be the same for both files and will be presevered in the outputed simulated data file.

For example, you can generate an dataset with *4000* artificial bulk samples with *500* cells per samples with the following command:

```bash
rescue simulate --n_samples 4000 --n_cells 500 --data <data_directory> --pattern <your_file_pattern>
```

Here, the default pattern would be `*_counts.txt`. This pattern allows Rescue to find `DATASET_counts.txt` and `DATASET_celltypes.txt` datasets. 

**Make sure to include `*` in your pattern!**

This command would produce a simulated artificial sample in the current working directory. You can specify an output directorying using the `--out_path` or `-o` command.

As previously mentioned, the name `DATA` will be preserved so the default output would be `DATA_4000.h5ad` in this example, where the `4000` records the number of samples in this dataset.

For more parameters for finer tuning, type:

```bash
rescue simulate --help
```
