# ML4H Project 2
Interpretable and Explainable Classification for Medical Data, using methods such as Logistic Lasso Regression, SHAP, Neural Additive Models, Integrated Gradients and GradCAM.
*Authors: Tommaso Nanni, Marco Ronconi, Lorenzo Venturoli*
## General Setup
To run this project, the default ml4h environment for project 2 was used. No additional libraries are required. To execute the code, unzip the project in the same folder where the ml4h_data directory is contained.
```bash
# Unzip the folder
unzip ml4h_p2.zip
```
Now you should have the code files in the same directory as the ml4h_data folder.
### If the environment is missing
Execute:
```bash
pip install -r requirements.txt
```
In general, make sure that the lines of code referring to the data, point to the folder ml4h_data correctly.
## Part 1
Run the code contained in *Proj2\_pt1\_q1.ipynb* to prepare the data. Then run the code in *Proj2\_pt1\_q234.ipynb*. Make sure the data folder correctly contains clean\_{train,val,test}_data.parquet before running the code in the second notebook.

### If ml4h_data can't be found in the parent directory
Change the variables *train_val_data* and *test_data* in the beginning of the folder, from the default value to `/path/to/ml4h_data/p2/part1/heart_failure/{train_val_split.csv, test_split.csv}`

## Part 2
Run the code contained in *Proj2\_pt2\_q1.ipynb* to prepare the data. Then run the code in *Proj2\_pt2\_q2345.ipynb*. Make sure the data folder correctly contains pt2\_{train,val,test}.pkl before running the code in the second notebook.
Note that the folder *ckpt* already contains the weights of the trained CNN, both for the normal and the randomized labels case, so it is possible to skip the training part in the code.

### If ml4h_data can't be found in the parent directory
Change the variables *train_dir*, *val_dir* and *test_dir* in the beginning of the folder, from the default value to `/path/to/ml4h_data/p2/part2/archive/chest_xray/chest_xray/{train, val, test}`
