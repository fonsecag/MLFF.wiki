The classification module tries to build a classifier able to determine the correct cluster for a given data point. This module includes the [cluster module](https://github.com/fonsecag/Cluster_tools/wiki/Cluster) but pre-made clusters can be given using the `-c` argument. The save file will contain all files listed in the [storage wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Storage) plus the following:

* `clf_x_scaler.z` 

This file contains an archived version of the standard scaler used on the data to improve the classification. By default, the standard scaler of sklearn is used. This file is omitted if no scaling is performed.

* `clf.z` 

This file contains an archived version of classifier. By default, this will be an sklearn object.

Usage: ```python run.py cluster [-h] -d <dataset_file> [-p <para_file>] [-c <cluster_file>]```

## Arguments

* `-h`

Displays a help function explaining each parameter.

* `-d <dataset_file>`

Mandatory argument, explained in the [basics wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Basics).

* `-p <para_file>` 

Optional argument, explained in the [basics wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Basics).

* `-c <cluster_file>` 

Optional argument, explained in the [basics wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Basics).

