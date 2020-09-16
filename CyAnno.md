# Getting started

## Preparing data for analysis
CyAnno is especially useful for large scale studies in which it can be used to label the cell type of every single live cell. To do that, CyAnno needs training data to first learn the features/properties of each cell type. Therefore, it is expected you must first hand-gate all the mutually exclusive cell types you want to predict in your study. However, you may only need to hand-gate only a small subset of samples for hand-gating (e.g. one FCS file per cell type from every chosen sample). The choice of samples for hand-gating cell types is important. Ideally, we include at least one sample from each "Batch" (e.g. date of data processing) and/or stimulation (if any). If your study has only one group and all samples are processed under the same Batch, choose at least 3 samples for hand-gating the desired cell types. However, you still have to generate a pool of live cells _for all the samples in your study_ (under the same settings), before choosing a subset of these samples for hand-gating.
 
Using state-of-the-art machine learning algorithms, CyAnno will learn the marker expression features of every single cell and build a model for each cell type you hand-gated. Once models are built successfully, CyAnno will assign every single cell to one of the given cell type (or ungated cell) in the **_unlabelled pool of live cells_**.

### Key considerations
 
1. From each chosen sample, all the given cell types must be hand-gated.

2. Once hand-gated, no additional normalization or transformation must be performed on neither hand-gated FCS files nor live-cell pool.

3. The **_unlabelled pool of live cells_** must be generated under the same settings, as live cell pool of the training dataset.

4. You may even hand-gate only one cell type for training. This is useful for hypothesis-driven studies, in which only a small subset of well-defined cells needs to predicted for downstream analysis.


## Inputs and file format
It essentially requires three inputs:
1. **Training dataset**: CyAnno requires two files for training the models:
  
      a.) **[Hand-gated]** Table of FCS/CSV file(s), each representing a cell type manually gated from clean pool of live cells (non-debris; non-doublets). This is provided to CyAnno as a three column csv file:

    Column 1: Path of FCS/CSV manually gated file from a live cell sample.

    Column 2: Name of the cell type. You can choose any name of the celltype. However, the name must be exactly the same for the FCS/CSV files representing the given cell type.

    Column 3: Identifier of the training sample from which the given FCS file is manually gated. All the cell types manually gated from a given sample will have the same value of column 3. 

    Example file can be found in **_example/handgated.csv_**
  
      b.) **[All live cells]** Table of original FCS/CSV file(s) with all the live cells that were used for manual gating the cell types. The algorithm uses these cells to find out cells that are not part of any of the gated cell type, i.e. 'ungated' cells (only if Findungated=True). It contains only the live cells (non-debris; no dublets). This is subjected to CyAnno as a two column csv file:

    Column 1: Path of FCS/CSV file with live cells (non-debris; non-doublets).

    Column 2: Identifier of the training sample. Since, the sample is also used for manual gating to generate training dataset, the identifier must match with one of the identifier in column 3 of [Hand-gated] training dataset, indicating the name of hand-gated FCS files it is contributing.

    Example file can be found in **_example/LivecellsTraining.csv_**

Note: From each training sample, all the given cell types must be hand-gated.
  
2. **Unlabelled dataset**: Table of FCS/CSV file(s) that are required to be labelled. These are the CyTOF samples (clean live cells: non-debris; non-doublets etc) for which you need to predict cell labels from one of the gated cell types. The input file format is same as [All live cells]. This is a two column csv file:

    Column 1: Path of FCS/CSV file with live cells (non-debris; non-doublets) which will be cell labelled by CyAnno.

    Column 2: Identifier of the sample. This Identifier can be any unique name assigned to each sample. The name of the output labelled CSV file will be this identifier.

    Example file can be found in **_example/Livecells.csv_**

3. **Lineage markers**: Marker names which were used for manually gating the given cell types.

## Configuring CyAnno parameters
Fortunately, CyAnno does not require much tuning of the input parameters as it automatically tunes the machine learning hyperparameters it requires for model building. However, you can still customize CyAnno according to your needs by changing the values of the following parameters.

### Methods
CyAnno uses three different ML algorithms for building prediction models, i.e. extreme gradient boosting (XGboost; fastest), Multi-Layer Perceptron (MLP; slow) and Support Vector Machine (SVM; very slow). For each of the ML algorithms, the hyperparameters are optimized using a random grid search with cross-validation analysis, wherein the large search space is defined for different parameter options for each ML algorithm. These algorithms can be called independently or they all can be used together for predicting cell labels using an ensemble model (very slow but less likely to build overfit model), which combined the results of multiple base estimators and provide consensus results by majority voting approach. 

## Starting CyAnno

## Saving session and reusing CyAnno Models
Once CyAnno is trained successfully, the output directory ('outdir' argument) contains all the essential models and settings. 
To label a new set of FCS/CSV unlabeled live cells using the already saved models, simply edit the CyAnno.py 
and create a new Unlabeled data (argument: 'unlabelledDataset') and set the path of session directory ('loadSession' argument) 
as directory having the saved session (i.e. models_ and others_ directory).   

Warning: Make sure to backup all the *_labelled_expr.csv files in the session directory, before reusing the session, since they will be overwritten.
