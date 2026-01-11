The Rescue standard workflow involves three steps:

- `rescue simulate`
- `rescue train`
- `rescue predict`

and an additional evaluation function for some simple plots:

- `rescue evaluate`

In the `simulate` step, Rescue performs random sampling on the scRNA-seq data to produce artificial data for training and validation. 

In the `train` step, Rescue uses the simulated bulk datasets to train our model.

Finally, in the `predict` step, Predictions are generated from the trained models from either simulated data (evaluation of model) or real bulk RNA-seq data

## scRNA-seq data preprocessing and formatting

You can use Python, R, or other programming languages for data preprocessing to get cell type files and scRNA-seq expression matrices.

We used [Seurat_PBMC3k_tutorial](https://satijalab.org/seurat/articles/pbmc3k_tutorial.html) for all data preprocessing.

In order to allow Rescue to recognize your data, the data should be stored as:

- `celltypes.txt`

where there is only one column storing all the celltypes of the scRNA sample with the column name as "Celltype"

- `counts.txt`

which should be a file of shape m X n, where m are your samples and n are your feature genes. So each row corresponds to a sample with all the counts of respective genes.

You can check the Dataset section for examples if you are in doubt.

## rescue simulate

After data preprocessing, you can use Rescue to simulate artificial training and validation data. To allow Rescue to find your dataset, **TWO** files need to be stored in the same directory and formatted like this:

`DATA_.txt` for counts data
`DATA_celltypes.txt` for cell type labels

where `DATA` is the name code of the dataset which needs to be the same for both files and will be presevered in the outputed simulated data file.

For example, you can generate an dataset with *4000* artificial bulk samples with *500* cells per samples with the following command:

```bash
rescue simulate --n_samples 4000 --n_cells 500 --data <data_directory> --pattern <your_file_pattern> --out_name <your preferred dataset name>
```

Here, the default pattern would be `*_counts.txt`. This pattern allows Rescue to find `DATASET_counts.txt` and `DATASET_celltypes.txt` datasets. 

**Make sure to include `*` in your pattern!**

This command would produce a simulated artificial sample in the current working directory. You can specify an output directorying using the `--out_path` or `-o` command.

As previously mentioned, the name `DATA` will be preserved so the default output would be `DATA_4000.h5ad` in this example, where the `4000` records the number of samples in this dataset.

For more parameters for finer tuning, find using:

```bash
rescue simulate --help
```


## rescue train

With datasets prepared, it is the time for training your model. Training is simple, just tell the model where the datasets are:

```bash
rescue train --data_path <training file> --test_path <validation file>
```

By default, the model is trained 1500 iterations with a early stop algorithm for 50 consecutive iterations without improvements.

When not specified, the model is saved to the working directory as `model.pt`. If wanted to save elsewhere, use:

```bash
--out-dir <path/to/model/>
```

## rescue predict

Finally, your model is trained so it is time for predictions. If a model is just trained in the working directory, you do not need to specify the model directory and can just use the following for deconvolution:

```bash
rescue predict --data_path <training file> --test_path <prediction file>
```

or just add the model path parameter:

```bash
--model_path <path/to/model.pt>
```

**Important**

The `--data_path` is essential as it makes sure only common genes is used for prediction.


## rescue evaluate

This is a simple function that easily plots the RMSE and CCC correlation graph. Use the following code to produce these two graphs in working directory

```bash
rescue evaluate --adata_path <.h5ad file for prediction> --results_path <path to model prediction>
```