Loading a dataset is necessary for any command using the -d argument. The way the dataset is loaded is defined in the `run.py` file, specifically the `load_dataset` method of the `MainHandler` class. Datasets are currently loaded explicitly rather than using an external function (subject to change). All parameters inside the `load_dataset` parameter group act on the dataset post-loading: e.g. extracting energies, positions etc. 

Parameters are approximately ordered by importance.

### `var_funcs`

This parameter requires a integer-key dictionary of function values, e.g.:
```python
...
    'var_funcs':{
        0:'func:r_to_dist',
        1:'func:extract_R_concat',
        ...
    },
...
```

Each function corresponds to one piece of information to extract from the dataset. For MD datasets, this will usually correspond to one function to extract energies, one for atomic positions (or a function of the latter), and maybe one for the forces. In order to determine which of the extracted variables to use for all following operations (e.g. clustering by energy/positions), `var_index` parameters are given to all functions that need it, where the `var_index` corresponds to the index of `var_funcs`. That is, following the example given above, the `var_index` parameter must be set to `0` in the `clusters` parameters if clustering should be done according to pairwise atomic distances.

Examples of data-extraction functions available by default are found in the `data_handling.py` file:
* `r_to_dist` converts atomic distances of a `.npz` dataset to pairwise atomic distances
* `extract_E` saves energies of a `.npz` dataset
* `extract_F_concat` extract forces of a `.npz` dataset and flattens the array, i.e. (N, 3) -> (3*N)
* `schnet_r_to_dist` is the equivalent of `r_to_dist` but on a SchNet .db dataset

Functions given to the `var_funcs` parameter need to follow the following structure:
```python
def func(self, dataset):
    ...
    return data
```
Here, `self` is the main object of the program containing all information needed. `dataset` is the dataset as loaded by the `load_dataset` function, from which to extract the information and process it in the `...` part. The return value is a *numpy array* of dimension `(M, *)` where `M` is the number of data points inside of the dataset, and `*` is arbitrary. 

### `post_processing`

This parameter requires a *function* and is called right after the dataset is done loading. This is the place to check if everything was loaded properly (checksums etc) or do small edits to the dataset before proceeding.

### `schnet_preprocessed_npz` 

Extracting energies, forces and positions of data points inside a `.db` ASE database is slow for our purposes. You can instead extract this information and save them in a `.npz` file. The path of the npz file needs to be the exact same as the db file except the extension. For more information, see the `load_dataset` method of the `MainHandler` class.

