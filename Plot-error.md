The plot error module performs re-creates the plots, as given by the [cluster error module](https://github.com/fonsecag/Cluster_tools/wiki/Cluster-error). The save file will contain the same files as the cluster-error module. This module is simply a shortcut to re-drawing the error plots if one wishes to change plotting parameters without re-calculating all the errors.


Usage: ```python run.py plot_error [-h] -i <info_file> [-p <para_file>]```

## Arguments

* `-h`

Displays a help function explaining each parameter.

* `-p <para_file>`

Explained in the [basics wiki page](https://github.com/fonsecag/Cluster_tools/wiki/Basics).

* `-i <info_file>`

Mandatory argument giving the path to the `info.p` file containing the information from a cluster error run, and from which new plots will be re-drawn.