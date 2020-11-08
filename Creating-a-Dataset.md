# Overview
A dataset contains face embeddings extracted from e.g. facenet or insightface/arcface as well as the ID for each image and other attributes for the corresponding image, e.g. age of the person, ethnicity, gender or other biometric or soft-biometric data. For legal reasons we do not provide any datasets in this project.

The project provides an abstract basis class in _codebase.datasets.base\_dataset.py_ that must be implemented by the respective data sets. 

After creating the dataset class, import it in _codebase.datasets.\_\_init\_\_.py_ and add it to the **DATASETS** dictionary with a key of your choice.

# Face embeddings
To support various face embeddings, a namedtuple **EMBEDDING_TYPES** in _codebase.datasets.\base_dataset.py_ is used.
It is possible to add a new face embedding type by adding it to the list of supported face embeddings:
`["ARCFACE", "FACENET", "VGG", "NEW_TYPE"]`.

The new type can be used in code with `EMBEDDING_TYPES.NEW_TYPE`.
As the namedtuple is directly created with respective values for the specified keys, the new embedding type needs to be added to the paranthesis as well:
`("arcface", "facenet", "vgg", "new_type")`.

The result can look like this: `EMBEDDING_TYPES = namedtuple("FEATURES", ["ARCFACE", "FACENET", "VGG", "NEW_TYPE"])("arcface", "facenet", "vgg", "new_type")`

Spaces should be avoided in the choice of names.

# Example Dataset
To get you started faster we have implemented an exsample data set in the _datasets_ folder.
When creating a dataset with it's constructor, the embedding type, the folds used and the data path to the dataset need to be specified.
* **embedding_type**: string, needs to be in namedtuple **EMBEDDING_TYPES** in _codebase.datasets.base\_dataset.py_.
* **folds**: A list of ints. Specifies which folds are used for loading the dataset. Used for cross-validation.
* **data_path**: string, you can use this to set the path where your dataset is located.
## Properties
The dataset has several property methods that have to be implemented.
These are explained in the following.
### Dataset.embeddings
This method returns the face embeddings. The shape of the returned array should be (\<length of dataset\>, \<embedding size\>).

### Dataset.ids
Returns the ID for each sample in your dataset. It is used to identify genuine images or imposter images. 
For a sample A sample B is a genuine image, if A and B are images of the same person. If image B is from another person as image A, image B is an imposter image for image A.
The IDs are int-arrays, where each person is mapped to one exactly one int.
The shape is (\<length of dataset\>,).

### Dataset.filenames
Returns the filename for each image. Can be handy if you want to inspect certain images, e.g. with low score.

### Dataset.features
Returnes features/attributes of the **whole** dataset. Again namedtuples are used, the namedtuple constructor needs to be created in the constructor of your own dataset. You have to pass the name/key of each feature to the namedtuple.

If you have for example, age, gender, ethnicity features in your dataset:
```
self._feature_constructor = namedtuple("Choose-A-Name", ["age", "gender", "ethnicity"])
```
The features property-method uses the previously created constructor to pass the feature data to the namedtuple:
```
def features(self):
        return self._feature_constructor(
                                         self._my_loaded_age_data,
                                         self._my_loaded_gender_data,
                                         self._my_loaded_ethnicity_data
                                         )
```
When calling features property-method on this dataset, it will return a namedtuple object with age, gender and ethnicity as attributes:
```
example_dts = ExampleDataset() # Create the example dataset
all_features = example_dts.features # Call the property method, namedtuple is created with feature data
age_feature = all_features.age # Previously given "age" is now an attribute
gender_feature = all_features.gender
ethnicity_feature = all_features.ethnicity

# Length of all features is the length of the dataset
len(age_feature) == len(example_dts) # -> needs to be true
```
You are free to choose names for your features and your feature constructor. Ordering while creating/setting the constructor is not important. However, check if the namedtuple constructor gets it's data passed correctly.

### Dataset.dataset_name
Returnes the name of the dataset as a string.

### Dataset.subgroups
Returnes the subgroups of a dataset as a dictionary. See more about subgroups on the subgroups wiki page.

## Other dataset functions
### Dataset.remove_singletons()
Removes all IDs from the dataset which only have one (1) sample in the whole dataset. This is important because for training the GBSN (**G**roup-**B**ased-**S**core-**N**ormalization) model we need to find imposter **and** genuine pairs of a sample. But with just one sample in the whole dataset, no genuine pair can be found.
Therefore, create a mask of IDs and mask out every sample in **all** data arrays present in the dataset (embeddings, ids, filenames, feature data etc.).

### Dataset.generate_cv_mask(num_folds : int, embedding_type : str, data_path : str)
A static method used to create cross-validation folds. It utilizes preprocessing.generate_subject_exclusive_folds(id_arrays, num_folds) method.
* **num_folds**: Amount of folds to use, for 5-fold-cross-validation set num_folds to 5.
* **embedding_type**: A value in **EMBEDDING_TYPES**, can be used to save the mask.
* **data_path**: Use this to pass the save location to the method.
You have to load the ID array first and pass it together with the amount of folds to preprocessing.generate_subject_exclusive_folds(id_arrays, num_folds).
It will return a bool-numpy-array with shape (\<num_folds\>, }<length of ID array\>).
This mask should be then saved to disk and not be recomputed for your testing phase.
The computed mask is used in your own dataset constructor to mask the correct samples for the folds specified.