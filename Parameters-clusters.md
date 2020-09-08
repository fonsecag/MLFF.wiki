The `clusters` parameter group determines how clusterisation should be performed in detail. This is handled by the `ClusterHandler` module in the `module/cluster.py` file. 

###  `init_scheme`

This parameter is usually a list of integers, e.g. `[0, 1]`. Using this particular example, we are telling the program to perform initial clusterisation according to the `0th` clustering scheme first, then re-cluster each resulting subset using the `1st` clustering scheme afterwards. The clustering schemes corresponding to these indices are given to the `clusters` parameter group with integer keys, e.g.:
```python
	'clusters':{
		'init_scheme':[0, 1],
		...
		0:{
			'type':'func:agglomerative_clustering', 
			'n_clusters':10,
			...
			},
		...
```
Here, the first step of the initial clustering scheme is an agglomerative clustering step creating 10 clusters, as given by the `0` parameter of the `clusters` group. 

###  Clustering schemes

Many different clustering schemes are possible and can be user-defined by adding functions to the `funcs/cluster.py` file. We will outline here the 2 main algorithms and their parameters, *KMeans* and *agglomerative clustering*. Many of the most important parameters are shared and are described below:

####  `type`

The `type` parameter requires a function as an input. This function is the core of the clustering scheme and it explicitly uses all the other parameters given in the scheme. Examples of such functions are `agglomerative_clustering` and `kmeans_cluster` in the `funcs/cluster.py` file. To define your own custom clustering function, use one of those as a reference. The skeleton of a clustering function is the following:
```python
def clustering_function(self, indices, clustering_index):
	parameters = self.para['clusters'][cluster_index]
	data = self.vars[para['var_index']

	if indices is not None:
		data = data[indices]

	... # perform clustering 

	return cluster_indices
```
Here, `self` is once again the program's main object containing all necessary information. The `indices` argument contains the sub-indices to cluster, i.e. if this clustering scheme is called after an initial clusterisation has already been done, these indices would for example contain all indices of a single initial cluster. The `clustering_index` argument is passed automatically and is given to the function in order to recover the parameters given to the scheme (see line 2 of example). The `return` value of the function is a list of lists of indices, where each sublist contains all indices of the corresponding cluster. Note: if your clustering algorithm provides cluster labels rather than indices, use the utility function provided in the `cluster.py` file `label_to_cl_ind` to convert it before returning.

#### `n_clusters`

This parameter (int) simply determines the number of clusters that should be created, if the algorithm needs it to be explicitly given.

#### `var_index` 

This parameter (int) determines what the main variables are by which to perform clusterisation. The index corresponds to the functions given in the `load_dataset`,`var_funcs` parameter.

###  Agglomerative clustering

While KMeans clustering is fully operational with only the generic parameters above, agglomerative clustering requires a few more.

####  `initial_number` 

This parameter (int) determines the number of points to use for the initial agglomerative clustering scheme. Often, a subset of the entire dataset needs to be used as agglomerative clustering is very memory-intensive and often scales out of control for large datasets. All remaining points past the `initial_number` will be added to corresponding clusters in post using a choice function defined below.

####  `cluster_choice_criterion`

This function handles the adding of non-clustered points to the created clusters using a custom criterion. 

####  `custom` 

This boolean determines if default sklearn parameters should be used (ward linkage with euclidean distance) or not. If `False`, the `distance_matrix_function` and `linkage` parameters are ignored.

####  `distance_matrix_function`

This function calculates the distance matrix function for given samples, ready to be passed to the agglomerative clustering algorithm. An example would be the euclidean distance matrix.

####  `linkage`

Determines the linkage of the algorithm, as passed to sklearn's [AgglomerativeClustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html). 