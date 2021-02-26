# Getting started

## Preparing data for analysis
CyAnno is especially useful for large scale studies in which it can be used to label the cell type of every single live cell. To do that, CyAnno needs training data to first learn the features/properties of each cell type. Therefore, all the desired cell types that you want to predict in your study must be first hand-gated. However, you may need to hand-gate only a small subset of **_training samples_** containing live cells (non-debris; non-doublets). The choice of samples for hand-gating cell types is important. Ideally, you should include at least one sample from each "Batch" (e.g. date of data processing) and/or stimulation (if any). If your study has only one group and all samples are processed under the same Batch, choose at least three training samples for hand-gating the desired cell types, e.g. top three samples with the highest number of live cells.
 
Using state-of-the-art Machine Learning (ML) algorithms, CyAnno will learn the marker expression features from every single cell and build a model for each cell type you hand-gated. Once models are built successfully, CyAnno will assign every single live cell to one of the given cell type (or assign cell as ungated cell) in the **_unlabelled FCS file_** of live cells (non-debris; non-doublets; see below).

### Key considerations
 
1. From each sample that is chosen for training, all the given cell types must be hand-gated. 

2. Once hand-gated, no additional normalization or transformation must be performed on any of the files.

3. The clean live cells of **_training samples_** as well as **_unlabelled samples_** must be gated using the same strategy and settings.

4. If your study includes samples from different stimulations, we recommend to not train using samples with strong stimulation that can lead to aberrant marker expression profiles.

5. A unique advantage of CyAnno is that you may even hand-gate only one cell type for training. This is useful for hypothesis-driven studies, in which only a small subset of well-defined cells are required to be predicted for downstream analysis.


## Inputs and file format
It essentially requires three inputs:
1. **Training dataset**: CyAnno requires two files for training the models:
  
      a.) **[Hand-gated]** Table of FCS/CSV file(s), each representing a cell type manually gated from one training sample. Thus, one FCS file per cell type from every sample chosen for training. This is provided to CyAnno as a three-column CSV file:

    Column 1: Path of FCS/CSV manually gated file from a live cell sample.

    Column 2: Name of the cell type. You can choose any name of the cell type. However, the name must be exactly the same for all FCS/CSV files representing the given cell type.

    Column 3: Identifier of the training sample from which the given FCS/CSV file is manually gated. All the cell types manually gated from a given sample will have the same value of column 3. 

    An example file can be found in **_example/handgated.csv_**
  
      b.) **[All live cells]** Table of original FCS/CSV file(s) with all the live cells that were used for manual gating the cell types. The algorithm uses these cells to find out cells that are not part of any of the gated cell types, i.e. 'ungated' cells (only if Findungated=True). It contains only the live cells (non-debris; no doublets). This is subjected to CyAnno as a two-column CSV file:

    Column 1: Path of FCS/CSV file with live cells (non-debris; non-doublets).

    Column 2: Identifier of the training sample. Since the sample is also used for manual gating to generate training dataset, the identifier must match with one of the identifiers in column 3 of [Hand-gated] training dataset, indicating the name of hand-gated FCS files it is contributing.

    An example file can be found in **_example/LivecellsTraining.csv_**

    Note: From each training sample, all the given cell types must be hand-gated.
  
2. **Unlabelled dataset**: Table of FCS/CSV file(s) that are required to be labelled. These are the CyTOF samples (clean live cells: non-debris; non-doublets etc) in which you need to predict cell labels from one of the gated cell types. The input file format is the same as [All live cells]. This is a two-column CSV file:

    Column 1: Path of FCS/CSV file with live cells (non-debris; non-doublets) which will be cell labelled by CyAnno.

    Column 2: Identifier of the sample. This Identifier can be any unique name assigned to each sample. The identifier will be used as the prefix of the file name of output labelled CSV file.

    An example file can be found in **_example/Livecells.csv_**

3. **Lineage markers**: CyAnno expects the user-defined list of lineage or discriminant marker names which were used for manually gating the given cell types. The choice of lineage markers is critical and, in theory, should be based on the markers used for manual gating. If you have CSV file, then its the list of column name (header name) for the columns (or markers) you want to use as lineage markers. If you have FCS files, then you can find marker names in FCS file using following commands. 

Note: All FCS files must have same marker names and panel. CyAnno will get confuse if any two FCS files are produced using different panels or marker names.

```
python getMarkerName.py PATH_TO_ANY_ONE_FCS_FILE
```  
The above command will give you list of marker names. Choose your set of lineage markers and write it within CyAnno.py as:
```
relevantMarkers = ['Lineage Marker 1','Lineage Marker 2'.....,'Lineage Marker n']
```

### Configuring CyAnno parameters
Fortunately, CyAnno does not require much tuning of the input parameters as it automatically tunes the ML hyperparameters it requires for model building. However, you can still customize CyAnno according to your needs by changing the values of the following parameters. 
All parameters discussed so far need to be set within the [CyAnno.py](https://github.com/abbioinfo/CyAnno/blob/master/CyAnno.py) file (included in the package). Open this python script in any text editor (e.g. nano or gedit). 
In the editor, change the values of the argument of your choice. These arguments are defined as:
```
### Muti-Center dataset, included in example directory with CyAnno ###
##### Mandatory ######
handgatedFileinfo='example/Handgated.csv' 		## [Mandatory] hand-gated cells to be used for training
LiveFileinfo= 'example/LivecellsTraining.csv'    	## [Mandatory] All Live cells of the samples used for hand-gating (i.e. training)
unlabelledDataset= 'example/Livecells.csv'    		## [Mandatory] All Live cells to be used for annotation, i.e. for cell type identification
relevantMarkers = ["0","1","2","3","4","5","6","7"] 	## [Mandatory] lineage markers used for hand-gated; based on column names in FCS/CSV file  
outdir = 'MultCent' 					## [Mandatory when loadModel=False] user-defined directory name. After successful execution of CyAnno, this directory would have session files (i.e models_ and others_) and labelled CSV file (*_labelled_expr.csv).
loadSession = '' 					## [optional; Mandatory when loadModel=True] if the user wants to reuse the previously built models/training, the name of directory having all the session files needs to be provided here.


######### Optional #######
threads = 20 			## (Int) number of available threads to use; set it to -1 if all available threads are to be used

method = 'x'  			## e= ensemble (XGboost+MLP+SVM) ; x = XGboost ; m=Multi-layer-perceptron ; l = multi-LDA; b = best model from x/m/l for each cell type (may use different model for different cell types)

loadModel = False  		## When using previously generated models, this needs to be changed to 'True' and the path of the CyAnno generated output folder needs to be set in the loadSession parameter.

postProbThresh=0.5  		## [0.0 to 1.0] Posterior Prob. threshold; if mLDA method is used then the recommended value is 0.4 else the default 0.5 should be appropriate; for higher stringency increase this threshold (maximum is 1.0)

Findungated = True  		## Logical; if True then 'ungated' cells will be predicted. However, the original sample ID (live cells) must be present in LiveFileinfo.
		    		## if False then any of ungated cells will not be CALCULATED in training/testing (aka model generation);  though they will still be identified/labelled in the unlabeled dataset.
	            		## [False] if you already have an ungated population (as FCS/CSV file(s)) and you don’t want the program to re-calculate the ungated cells then set it to False.
                                ## Note: In most cases, this should remain set to True. If the user already has them in the training dataset, Ungated cells will not be predicted for those samples.
						
normalizeCell=True 		## Logical; if True arcsine transformation with the cofactor (set in next parameter) will we used to normalize both the hand-gated and unlabeled cell expression files.

cofactor=5.0 			## valid only when normalizecell = True; this is the cofactor for arcsin transformation of raw expression values.

header = 'infer' 		## 'infer' or 'None' ; do all the input CSV files (LiveFileinfo, unlabelledDataset and handgatedFileinfo) contain headers. infer means 'yes' otherwise its None.

nlandMarks = 10 		## number of landmarks cells you need from each cell type. [default 10] good enough for most studies; a higher value means more neighboring cells; improves training but reduce execution speed.

cellCount = 20			## For a given cell type, the minimum number of cells that should be present in the entire training dataset.

index_col = False 		## [False or 0; when CSV used instead of FCS] rownames in Marker expression CSV file to be considered or not ; 0 means the first column will be used for row name else use False; if the first column contains marker expression values then set this to False

Note: Please use quotes wherever applicable.

Warning: When using loadModel=True and loadSession='[path of the directory with sessions]', any *_labeld_expr.csv file with the same name will be overwritten. Make sure to back up these files.

```

### **_Method_**
One of the most important argument in CyAnno is the 'method' argument, which helps the user decide which ML algorithm CyAnno must use for learning the features of cell types. CyAnno offers three different ML algorithms for building prediction models, i.e. extreme gradient boosting (XGboost; fastest), Multi-Layer Perceptron (MLP; slow) and Support Vector Machine (SVM; very slow). For each of the ML algorithms, the hyperparameters are optimized using a random grid search with cross-validation analysis, wherein the large search space is defined for different parameter options. These algorithms can be called independently or they all can be used together for predicting cell labels using an ensemble model (very slow but less likely to build overfit model), which combines the results of multiple base estimators and provides consensus results by majority voting approach. If time is not a constraint, we recommend method='e' otherwise method='x' should be good for most of the studies.  

## Starting CyAnno
Once all the required parameters and arguments, including path to the input, are specified in 'CyAnno.py', CyAnno can be executed from the working directory as:

```
python CyAnno.py
```
Please make sure that all the FCS/CSV and input files are accessible from the working directory.

## Output

In the output directory ([example](https://github.com/abbioinfo/ExpectedOutputs/tree/master/Multi_center_Expected_output)), CyAnno will generate the following files and folders:

1. *_labelled_expr.csv: These are the labelled CSV files, in which, for each cell/row, the last column contains the name of the cell type predicted by CyAnno. Here, * is the identifier used in column 2 of Unlabelled data.

2. models_: Directory containing all the machine learning models generated by CyAnno for each cell type.

3. others_: This directory contains all the input parameters, landmarks and settings under which the models were generated.

Note: models_ and others_ directories are saved as CyAnno session by default in the defined output directory. 
	These are essential for reusing these models to label more FCS/CSV files later (see below).



## Execution Time
Execution time depends upon Method used for training the cell type model. For the ensemble method (='e') execution time can reach up to an hour per cell type. For faster execution, we recommend XGboost method (='x') which usually takes a few minutes for training the model. However, the overall execution time also
depends upon:
* Number of threads used.
* Size of the training dataset.
* Number of cell types. 


## Saving session and reusing CyAnno models
Once CyAnno is trained successfully, the output directory ('outdir' argument) contains all the essential models and settings. 
To label a new set of FCS/CSV unlabeled live cells using the already saved models, simply edit the CyAnno.py 
and define the path of new Unlabeled data (argument: 'unlabelledDataset') and define the path of session directory ('loadSession' argument) 
as directory having the saved session (i.e. models_ and others_ directory).   

Warning: Make sure to backup all the *_labelled_expr.csv files in the session directory, before reusing the session, since they will be overwritten.


# Cite
If you use CyAnno for your research. Please [cite](https://www.biorxiv.org/content/10.1101/2020.08.28.272559v1)

```
CyAnno: A semi-automated approach for cell type annotation of mass cytometry datasets
Abhinav Kaushik, Diane Dunham, Ziyuan He, Monali Manohar, Manisha Desai, Kari C Nadeau, Sandra Andorf

bioRxiv 2020.08.28.272559; doi: https://doi.org/10.1101/2020.08.28.272559 
```
