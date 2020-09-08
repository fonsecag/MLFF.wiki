The `storage` parameter group is a collection of minor parameters determining how to handle storage. 

####  `storage_dir` 

This determines the directory in which to save the output of every command. By default this is `saves`. 

####  `save_para_user` / `save_para_default`

Those boolean parameters determine whether a copy of the default/user-provided parameter files should be saved inside of the saved folder. 

####  `save_original_call`

When `True`, saves a `Call.txt` file in the storage directory containing the original call. 

#### `dir_name` 

Determines what to add to the storage folder name. By default (`'func:get_dataset_basename'`) adds the name of the dataset. 