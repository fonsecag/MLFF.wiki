Cluster_tools was created with flexibility in mind to allow experimenting with custom changes while keeping a consistent framework. While this allows for a lot of tuning and customising, this also brings with it a slightly more complex than usual parameter file. Hopefully, this page helps users who feel the need to tinker with the program to make the desired changes without too much hassle.

When running a command using the run file `python run.py <command>`, one of the most important parameters is the option to specify the desired parameter file using `-p <para_file>`. **When no parameter file is specified**, `paras/default.py` is used. This file contains all default parameters for every single command of the program, and should only be altered with care. One can instead **specify a parameter file** which will *update* the default parameters with those given in the new file. 

Example: we want to change the number of clusters created by our first clustering scheme. In the default.py file, we find:
```python
	...
	'clusters':{
		'save_npy' : True,
		'init_scheme':[0, 1],
		#indices below define the clustering scheme
		0:{
			'type':'func:agglomerative_clustering',
			'n_clusters':10,
			'initial_number':20000,

			'custom': False, ## distance_matrix_func and linkage only active if True
			'distance_matrix_function':'func:distance_matrix_euclidean',
			'linkage':'complete',

			'cluster_choice_criterion':'func:smallest_max_distance_euclidean',
			'var_index':0,
			},
		...
	} ...
```

The only parameter we are interested in changing is `n_clusters`. As such, we can create a new parameter file `n_clusters_5.py` which contains:
```python
parameters = {
	'clusters':{
		0: {
			'n_clusters':5
		}
	}
}
```

We then provide our parameter file as an argument when launching the scripts like so: 

`python run.py <command> -p paras/n_clusters_5.py`

Equivalent calls can be made using `-p n_clusters_5.py` or `-p n_clusters_5`. **The file needs to be saved inside the `paras/` folder**. In this wiki you will find an overview of some of the more important parameters found inside of the file. 

## Functions

Most of the parameters are numbers, strings or lists. While those are quite self-explanatory, there is also a way to provide functions to the parameter file. This is done using the `func:` keyword. For example:

```python
	'clusters':{
		...
		0:{
			'type':'func:agglomerative_clustering', 
			...
		...
	}
```

In this case, we are indicating that the 'type' of the 0th index clustering scheme should be a function named 'agglomerative_clustering'. When encountering this, our program will automatically find a function of that name in any relevant file (e.g. inside the folder `funcs/`) and use it at the specified place. And indeed, if we go to `funcs/cluster.py` we can find this specified function:

```python
def agglomerative_clustering(self, indices, scheme_index):

	print_ongoing_process("Preparing agglomerative clustering")

	data, N,ind_cluster, cluster_data=None, None, [], []

	##get n_clusters
	n_clusters_para = self.call_para('clusters', scheme_index, 'n_clusters')
	n_clusters = n_clusters_para
	...
```

If a different function is desired, change the parameter to `func:my_function_name` and create a new function in an appropriate file. It's important that the arguments the function accepts as well as its outputs match up with the desired application of the function. For most uses, see the wiki page on the corresponding parameters.


## Re-using parameters

Another useful keyword for niche applications is the `para:` keyword. It allows us to refer one parameter to a different place, effectively re-using the same parameter in different places. This saves us the time and effort to change one parameter in multiple locations. 

Example: 
```python
parameters = {
	...
	'first_category':{
		'first_number': 10
	},

	'second_category':{
		'second_number':10
	},
	...
}
```

We wish to set 'second_number' in the 'second_category' to the same parameter as 'first_number' in the 'first_category'. Naturally, it is doable to change the parameter in both locations everytime. For some cases, this could be cumbersome. Instead, we can use the `para:` notation:

```python
parameters = {
	...
	'first_category':{
		'first_number': 10
	},

	'second_category':{
		'second_number':'para:first_category,first_number'
	},
	...
}
```

The syntax should be seen as going from branch to branch, using names separated by commas: `para:branch1,branch2,parameter_name`. This works with any type of parameter, be it number, string, function et cetera. Obviously, creating recursive parameters is ill-advised.