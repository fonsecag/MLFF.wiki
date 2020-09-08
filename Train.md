The training module builds an improved ('error-flattened') model based on the given parameters. This module includes the [cluster module](https://github.com/fonsecag/Cluster_tools/wiki/Cluster) and [cluster error module](https://github.com/fonsecag/Cluster_tools/wiki/Cluster-error) but pre-made clusters can be given using the `-c` argument. The save file will contain all files listed in the [storage wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Storage) plus the following:

* `model.npz` 

This is an archived version of the resulting model. By default, this corresponds to an sGDML model. If a different model is used, the extension might be different.

* `old_model.npz` 

This is an archived version of the model one iteration step before the resulting model. By default, this corresponds to an sGDML model. If a different model is used, the extension might be different.

Usage: ```python run.py train [-h] -d <dataset_file> [-p <para_file>] [-c <cluster_file>] -n <n_steps> -s <step_size> -i <init>```

## Arguments

* `-h`

Displays a help function explaining each parameter.

* `-d <dataset_file>`, `-p <para_file>`, `-c <cluster_file>` 

Explained in the [basics wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Basics).

* `-n <n_steps>`

The number of iterations that should be performed. At each iteration, `<step_size>` training points are picked and added to the model.

* `-s <step_size>`

The step size of the iteration. At each iteration, `<step_size>` training points are picked and added to the model.

* `-i <init>`

The initial number of training points. For sGDML, this can also be a path to the initial model on which to iterate.