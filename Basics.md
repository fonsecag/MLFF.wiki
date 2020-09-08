For all applications, your work directory should be the Cluster_tools main folder. The default way to run a script is the following:

```
python run.py <command> <args>
```

To see a list of all available commands:

```
python run.py -h
```

A basic explanation as well as a list of arguments is available for each command using
```
python run.py <command> -h
```

### Common arguments

Common arguments given to commands include:

`-d <dataset_path>`

This tells the script to load the dataset found on the given path. Currently only .npz and .xyz (extended) are supported. Extension to arbitrary datasets with arbitrary loading functions will be implemented soon. 

`-c <clusters_path>` 

This argument allows the script to skip the clustering step and instead use pre-made clusters from a .npy file. The file must be a list of lists containing the indices of each cluster. The indices must match those of the given dataset. Common usage includes re-using the clusters made from a previous command, which can usually be found in `/storage/<name>/cluster_indices.npy`. 

`-p <para_path>`

This is an optional argument that allows for flexibly changing the parameter file on-the-fly. When omitted, the `/paras/default.py` file will be used. When given, the parameter file given in `<para_path>` will *update* the default parameters (not replace). As such, these optional files only need to contain those parameters that should be different than the default. For more details on the parameter files, read the [parameter files wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Parameter_files).
