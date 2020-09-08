The cluster error module performs an error analysis of a given model on a per-cluster-basis. This module includes the [cluster module](https://github.com/fonsecag/Cluster_tools/wiki/Cluster) but pre-made clusters can be given using the `-c` argument. The save file will contain all files listed in the [storage wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Storage) plus the following:

* `<error_name>.npz` 

This is a plotted version of the error of the model on each cluster of the dataset. The file is named after the error type, as given in the parameter file.

Usage: ```python run.py train [-h] -d <dataset_file> [-p <para_file>] [-c <cluster_file>] -i <model>```

## Arguments

* `-h`

Displays a help function explaining each parameter.

* `-d <dataset_file>`, `-p <para_file>`, `-c <cluster_file>` 

Explained in the [basics wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Basics).

* `-i <model>`

The model for which to test errors. By default, this should be a .npz file containing a pre-trained sGDML model. 