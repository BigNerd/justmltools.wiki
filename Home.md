# Standardized Directory Layout
justmltools suggests and supports the following directory layout for organizing your machine learning data in any local file system, in AWS S3 buckets and/or in MLflow experiment runs:
```
<prefix>
│
└───input
│   │
│   └───config
│   │   │   <your_config_file_1>
│   │   │   <your_config_file_2>
│   │   │   ...
│   │
|   └───data
|       │   <your_data_file_1>
|       │   <your_data_file_2>
|       |   ...
|
└───model
|       │   <your_model_file_1>
|       │   <your_model_file_2>
|       |   ...
|
└───output
        │   <your_output_file_1>
        │   <your_output_file_2>
        |   ...
```
In a local file system the prefix can be any root path, such as `/opt/ml/` or `C:\projects\my_project\data`, for example.
In an S3 bucket the prefix can be any root path, such as `/projects/my_project`, for example.
In an MLflow experiment run, artifacts can be stored in the same layout, but require no prefix.

Beneath the suggested standard paths
* `input/config`
* `input/data/`
* `model/`
* `output/` 

you can either store files directly or use further sub paths to organize your files.

# Typical Sequence of a Machine Learning Process

![alt text](https://github.com/BigNerd/justmltools/blob/master/doc/plantuml/typical_sequence_diagram.png)