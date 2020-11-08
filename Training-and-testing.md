# Introduction
This chapter utilizes _gbsn.py_. The arguments are the following:
* **--mode**: default="gbsn", choices=["gbsn", "batch", "pp-cv"], Mode selection
* **--file**: Path to a json file containing "k":[\<ints\>], with k being the key for a list of ints containing cluster amounts for batch calculations. 
Only used if `--mode batch` is used.
* **--folds**: Amount of folds for cross validation. Only used if `--mode pp-cv` is set.
* **--model-name**: Specifying the model name which is used for saving the model data. If no value is set, the model name is constructed from dataset name, embedding name and cluster amount k.
* **--dataset**: Name of dataset to be used. The given name needs to fit to a key in **DATASETS** dictionary located in _codebase.datasets.\_\_init\_\_.py_.
* **--embeddings**: Name of embedding type, needs to be a key in **EMBEDDING_TYPES** namedtuple located in _codebase.datasets.base\_dataset.py_. E.g. "ARCFACE" or "FACENET".
* **--cluster-method**: The cluster method. Currently only kmeans is implemented.
* **--k**: The cluster amount for a **single** run. Only used if `--mode gbsn` is used.

# Dataset preprocessing
Before you can run the fair score normalization method on a dataset you have to create a cross-validation mask for respective dataset.
To do this, implement your dataset, add the used embeddings to **EMBEDDING_TYPES**, add your dataset class to the **DATASETS** dictionary and run
```
python gbsn.py --mode pp-cv --folds <fold count> --embeddings <EMBEDDING TYPE> --dataset <DATASET>
```
to create a cross validation mask for selected dataset with selected embedding type and an amount of folds of your choice.
This will call the _generate_cv_mask(...)_ method implemented in your dataset.

# Train-test cross-validation run
_gbsn.py_ will wrap the selected dataset into *CVDataset* class in _codebase.datasets.base\_dataset.py_ which will run it in automatically in cross-validation mode.
There are two (2) run modes, a single-run and a batch-run mode.
The single-run mode will only use one cluster amount given via `--k`, batch-run will load a given json file and will apply every cluster amount on the dataset which is specified in an int-array with key **k** in that json file.
For either choice, the model data will be saved in _/data/models/\<model-name\>.gbsn_.

## Single-run mode
To run our method with a single cluster amount k on a dataset:
```
python gbsn.py --mode gbsn --folds <fold count> --embeddings <EMBEDDING TYPE> --dataset <DATASET> --k <k>
```

## Batch-run mode
To run our method with multiple cluster amounts, create a json file with your desired **k** values
```
{
    "k" : [1,2,5,10,15 <....>]
}
```
and save it on your disk (the _data_ folder is a good choice).

Execute the script and pass the file name to the program:
```
python gbsn.py --mode batch --folds <fold count> --embeddings <EMBEDDING TYPE> --dataset <DATASET> --file <data/path/my_ks.json>
```