Given the large scale of the datasets and the overall project, the dataset is stored separately and managed through a unified data loading and preprocessing pipeline. 
All downstream projects are trained based on this shared model framework, with only task-specific configurations and hyperparameters adjusted accordingly. 
This design ensures reproducibility, modularity, and ease of maintenance across different projects.
