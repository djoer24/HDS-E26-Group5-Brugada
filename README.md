# Project information
- Course: Health Data Science, E26
- Syddansk Universitet, Tekniske Fakultet
- Sundheds- og Velfærdsteknologi

Group 5, members
- Ditte Feldt Jørgensen
- Freja Kyndesen
- Katrine Gaarde
- Maria Henriksen

# Project overview

## Project title
Brugada-HUCA: 12-Lead ECG Recordings for the Study of Brugada Syndrome

## What is Brugada syndrome? 
Brugada syndrome is a rare but potentially fatal cardiac arrythmia. It is characterized by distinctive ECG abnormalities, including a coved-type ST-segment elevation in leads V1-V3 often accompanied by a right bundle branch block pattern. 

<img width="331" height="245" alt="image" src="https://github.com/user-attachments/assets/90b6e96e-ed07-481a-8e28-31d716925ce7" />

[Picture from: https://my.clevelandclinic.org/health/diseases/16813-brugada-syndrome?fbclid=IwY2xjawUwKNFleHRuA2FlbQIxMQBwZG9mA3NydGMGYXBwX2lkATAAAR5VC8Da3CBltA5R7QWF8Is1061kF4L9qD2GSvOHMvS_7dbDp8NGXY5CEF1CdA_aem_1vf2jkmsHK7G2_AuzzVGDQ]

## Research question
Can ECG signals be used to develop a computational model that identifies Brugada syndrome, and how accurately can the model classify patients compared to the dataset's diagnostic labels? 

## Dataset
From PhysioNet Database: https://physionet.org/content/brugada-huca/1.0.0/

### Citations
Costa Cortez, N., & Garcia Iglesias, D. (2026). Brugada-HUCA: 12-Lead ECG Recordings for the Study of Brugada Syndrome (version 1.0.0). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/0m2w-dy83

Version: 1.0.0, from Feb 2. 2026

### Access type 
Open access 

### Information about the dataset
The dataset is about the Brugada syndrome, which is a potentially fatal cardiac arrythmia. The data is collected retrospectivley. 
There is a total of 363 subjects, including 76 patients diagnosed with Brugada syndrome. 

Each waveform file consists of 2 standard ECG leads - |, ||, |||, aVR, aVL, aVF, V1, V2, V3, V4, V5, V6, recorded over a 12-second period at a sampling frequency of 100 Hz. 
Signal amplitudes are expressed in millivolts (mV). 

### Labeling
The labels used in the dataset are patient_id, basal_pattern, sudden_death and brugada. 
<img width="560" height="209" alt="image" src="https://github.com/user-attachments/assets/dbe803ad-0045-4768-8461-06c4419ecff4" />

Diagnostic labeling of the subjects was performed by an expert electrophysiologist with clinical experience in the diagnosis and management of Brugada syndrome. 

In this project we only use the label "brugada" to inspect whether or not a participant is diagnosed or not. 

# Preprocessing
The data and signal quality have been verified prior to dataset release, but have otherwise not been altered. If the signal quality was bad, the data of the subject has been excluded. Therefore the 363 subjects have been accepted into the dataset by Physionet. 

### Data exploration
Before engaging with the full dataset, we explore what one record actually contains. The purpose of this is, that we verify the channels, the units and the number of records, and comparing this to the known informations about the dataset, as descriped above. 

The test can be revised in the file: "Testing the content of the dataset.ipynb", and contains the following steps:
- Importing packages
- Test that the data exist.
- Testing the content of the header for the first record

### Data selection
For this project we want to analyse a balanced dataset including the same amount of diagnosed participants and non-diagnosed participants. 

This is done in the file: "Selection of subjects.ipynb"

It was found that a few subjects were labelled with brugada=2, which is not described in the dataset description. 
We therefore only work with the two valid labels given by the metadata file: 

<img width="546" height="40" alt="image" src="https://github.com/user-attachments/assets/f42ffad0-6ebe-4ddd-b329-8d1fe2e88391" />

The diagnosed subjects were consequently narrowed down to only those labelled brugada=1. The number of non-Brugada subjects was then matched to the number of Brugada subjects by randomly undersampling the non-Brugada class.

We therefore include the dataset containing 138 subjects with an equal distribution between diagnosed and non-diagnosed subjects (50/50).


# Data analysis
The data analysis will present the following steps: 
1. Setup in python
2. Importing the dataset
3. Building a record manifest
4. Plotting 12-leads for the first record
5. Visual inspection of records and quality metrics
6. Updating the dataset by removing flat signals
7. Neurokit ECG prosessing
8. Exploring the ST-segment
9. Redirecting to R-peak analysis
10. R-peak analysis
11. Splitting the dataset
12. Making the model
13. Confusion matrix
14. Model evaluation

The documentation of the analysis and results are attatched under the name "Data_analysis.ipynb" in the main branch. This document should be run once to reproduce the results for this project. 

After the first run, one piece of code should be out-commented, due to creating a CVS folder. It is clarified later in the README in section 7.1 and in the jupytor notebook, which specific piece of code this is. 

## 1. Setup in python
Required packages to import in python: 

- wfdb
- numpy as np
- pandas as pd
- matplotlib.pyplot as plt
- neurokit2 as nk
- os
- from sklearn.model_selection import train_test_split, GroupShuffleSplit
- from sklearn.pipeline import Pipeline
- from sklearn.preprocessing import StandardScaler
- from sklearn.linear_model import LogisticRegression
- from sklearn.tree import (DecisionTreeClassifier, plot_tree)
- from sklearn.metrics import (accuracy_score,confusion_matrix,ConfusionMatrixDisplay,roc_curve,roc_auc_score)

## 2. Importing the dataset
First we import our balanced dataset in the same way as described in the "data selection". 

We then make two variables: RECORDS and DATABASE, which we will use throughout the analysis when importing information from the Physionet database by using the WFDB package. 

In python it looks like this: 
  RECORDS = balanced_dataset ["patient_id"].astype(str).tolist()
  DATABASE = "brugada-huca/1.0.0"

## 3. Building a record manifest
We then build a record manifest, so that we obtain overview of the information about each record. This includes the samplingrate, signal length, number of channels, channel names and units. 

## 4. Plotting 12-leads for the first record
We plot all 12-leads for the first record in the dataset, to inspect how the data looks. 

## 5. Visual inspection of records and quality metrics
Then the V1, V2 and V3 are plotted for all records in the dataset. The purpose of this is to visually inspect the signals. 
By this visual inspection it is observed, that a few of the records does not obtain 12-seconds of data, and that the signals are flat throughout a large part of the signals.

Common artifacts in physiological signals are: 

<img width="293" height="121" alt="image" src="https://github.com/user-attachments/assets/ad54076f-5e2b-4dd1-96d2-6f0459c77caf" />

We conclude that it is relevant to look further into the flat signal, why the basic quality metrics are used to assess the flat_fraction. The flat_fraction is a margin for how much of the signal is flat. 
This was used as a simple signal quality metric to identify and exclude low-quality ECG recordings. A high flat fraction indicates that a large portion of the signal shows little or no variation, which may suggest flatline segments, signal dropouts, or other recording artifacts.

We then inspect the records with a flat_fraction > 0,1, and find that the output is 3 records from the dataset. 
These 3 records are then once again visually inspected, which results in an exclution of 1 records. 

The two records are: 
- 267630

## 6. Updating the dataset by removing flat signals
Because we want to obtain a balanced dataset, it is relevant to check whether or not the flat-signal record are from a participant diagnosed with Brugada syndrome or not. 
We find that the record have the label brugada==1, which means that the participant is diagnosed with brugada syndrome. 
We therefore need to remove one record with the label brugada==0, to obtain a balanced dataset. 

The dataset is then updated and now contains a total of 136 records. 

## 7. Neurokit ECG processing 
We load the ECG signal for the first record and processes the signal with the Neurokit ecg_process command. 
This results in 19 extracted features, which are: 

['ECG_Raw', 'ECG_Clean', 'ECG_Rate', 'ECG_Quality', 'ECG_R_Peaks', 'ECG_P_Peaks', 'ECG_P_Onsets', 'ECG_P_Offsets', 'ECG_Q_Peaks', 'ECG_R_Onsets', 'ECG_R_Offsets', 'ECG_S_Peaks', 'ECG_T_Peaks', 'ECG_T_Onsets', 'ECG_T_Offsets', 'ECG_Phase_Atrial', 'ECG_Phase_Completion_Atrial', 'ECG_Phase_Ventricular', 'ECG_Phase_Completion_Ventricular']

We then do the same for the whole dataset. 

### 7.1 Saving as CSV
Running the ecg_process can take a long time, especially if the connection to Physionet is slow. 
We therefore save each signal_processing in a CVS file on our computer, which then enable us to import each file insted of having to run the code each time. 

When running the document for the first time, it will create a folder called "feature_tables" and it will be located in the same location as the document with the code. When downloading the code from this repository, the CSV part will run. It is therefore important, that you out-comment this part of the code, if you run the document a second time. 
It is also clearly decribed in the jupytor notebook, which specific part of code to out-comment. 

### 7.2 Importing feature tables from CSV
To now use the content of the CVS files, we import the feature_tables back into the document in a variable called "folder". 

### 7.3 Plot examples
To visualize part of the analysis we use two records, that are randomly chosen from the balanced dataset - one for each label. 

Brugada == 1: Record 188981

Brugada == 0: Record 3037390

## 8. Exploring the ST-segment
We plot the Neurokit ecg_plot for each of the two records to see how Neurokit have detected peaks in the signal. 

We know that the ST-segment is interesting to look at when analysing brugada syndrom, which is also presented in the background informatin on the Physionet website. 
We use the two records to inspect the S- and T peaks in the signals, and furthermore plot the detected S- and T-peaks for each of the two records, to inspect how Neurokit have done this. 

The plots look like this: 

<img width="538" height="211" alt="image" src="https://github.com/user-attachments/assets/e58c9280-5013-4a49-be69-a5acaa51f821" />

<img width="536" height="211" alt="image" src="https://github.com/user-attachments/assets/14e9454f-c8a4-4b48-a341-ad3555ddadb0" />

## 9. Redirecting to R-peak analysis
We observed that NeuroKit's peak detection algorithm does not consistently identify the S- and T-peaks across the ECG recordings.

Furthermore, NeuroKit does not extract the S-offset as part of its feature extraction, making it difficult to accurately define and analyze the ST-segment.

Due to these two limitations, we decided to redirect our analysis towards R-peak detection and analysis instead.

## 10. R-peak analysis
The R-peak analysis is based on the detected R-peaks found in the Neurokit ecg_processing. 
The idea is to compare the R-peak aplitude with the baseline of the signals, to inspect whether there is a significant difference between these depending on if the patient is diagnosed with Brugada Syndrome or not. 

The R-peak analysis will present the following steps for each signal: 
- Detect R-peaks with Neurokit
- Calculate baseline with "median()"
- Calculate hights of R-peaks
- Calculates average hight of R-peaks
- Creates dataframe with the results
- Adds "labels" to the dataframe from the metadata
- Displays dataframe with the features and label for each record id.


## 11. Splitting the dataset
The data is split by using the group wise split based on record_id's to ensure that there is no data leakage. For this we need the following features from the feature table "feature_table_R_peak_analysis":
- baseline
- mean_r_peak_amplitude
- baseline_r_peak
- n_r_peaks

When performing the group-wise split, we define X as the features used to train the model and y as the dependent variable, which in this case is the label indicating whether the patient has Brugada syndrome (1) or not (0). 

We perform the split with the following inputs: 
- n_splits = 1
- test_size = 0,50 
- random_state=42

This ensures that the split is divided only into training and test, the test size is 50% of the data and random state ensures that the split is reproducable. 

## 12. Making the model
A Logistic Regression model is implemented using a pipeline consisting of feature standardization and binary classification. The model is trained on the training set and subsequently applied to the test set to predict the probability of each patient having Brugada syndrome. 

The pipeline runs two steps:
1. It standardizes the features to have a mean of zero and a standard deviation of 1.
2. Uses a binary classification. For this it is determined that the model must use a maximum of 1000 iterations to train the model.

A classification threshold of 0.50 is applied to convert the predicted probabilities into binary labels.

## 13. Confusion matrix
Based on the model specifications we display the confusion matrix. 

<img width="689" height="498" alt="image" src="https://github.com/user-attachments/assets/548fd491-9fab-4627-b236-e2a93df10f85" />


## 14. Model evaluation
We evaluate the model by threshold and by comparison to a decision tree.

### 14.1. Threshold
The purpose of evaluating the model at threshold is to inspect whether the defined threshold is actually the best choice. 

The model is defined by a threshold at 0.50. 

We test the model at different thresholds, and inspect the results: 

<img width="759" height="274" alt="image" src="https://github.com/user-attachments/assets/cb39e505-fe75-485b-b4c8-df6094fb479d" />

Based on the results, we can see that at a threshold of 0.40, we have an approximately equal number of FP and FN. We also see that at any investigated threshold above 0.40, the number of FN increases, which we want to avoid. Therefore, we reject the investigated thresholds above 0.40.

We now want to inspect the lower threshold to determine whether it would be a better fit.

We see that a threshold of 0.30 has a sensitivity of 0.842, which is the highest sensitivity achieved among the investigated thresholds. However, this threshold still returns 6 FN and 22 FP.

A threshold of 0.30 is preferable if the goal is to identify as many patients with Brugada syndrome as possible, as this threshold returns the lowest number of FN.

A threshold of 0.40 is preferable if the goal is to achieve a more balanced distribution between FP and FN, since a large number of FP also contributes to additional workload for clinicians. Furthermore, this threshold provides the highest overall accuracy.

The final choice of threshold is therefore a trade-off between sensitivity and specificity, depending on which outcome is considered most and least preferable in the specific case.

In relation to Brugada syndrome, which is a potentially life-threatening condition, the consequences of FN are considered more severe than those of FP. It would therefore be preferable to prioritise sensitivity over specificity, making a lower threshold more suitable for this particular case.

### 14.2. ROC-curve
By looking at the ROC curve we can inspect if the model has actually learned anything valuable about the dataset.

For this model the ROC-curve looks like this: 

<img width="1085" height="435" alt="image" src="https://github.com/user-attachments/assets/db363e07-0c73-4153-97a4-074e4452223e" />


The area below the curve is 0,671, whereas the perfect model would have had an area = 1. 

A rule of thumb is, that any model with an area above 0,5 has learned something, but in this case, the model is not convincing. 

### 14.3. Decision tree
We now want to inspect if a decision tree would give a better result. 
This is done using the "DecisionTreeClassifier". 

We set the maximum depth to 3, to reduce the chance of overfitting the model. If overfitting the model, it can cause the model to not generalize well once testing the data later. 


<img width="1550" height="824" alt="image" src="https://github.com/user-attachments/assets/6299067b-ccb3-4655-aaeb-6d7a0c069653" />

The accuracy of the decision tree comes back at 0,603. 


# Discussion
This section discusses the challenges encountered throughout the project and how these influenced the final outcome. 

## Dataset size
The dataset contains a total of 363 records, but the distribution of labels 0 and 1 are very uneven, with only 76 diagnosed with Brugada Syndrome. In addition to this, some records were labelled with the number 2, which the dataset did not inform about. We therefore had to exclude these records. In order to obtain a balanced dataset we had to reduce the number of record in our analysis to 138 records. 
When considering that the purpose of the project is to train a model to be able to diagnose a patient based on an ECG signal, 138 records are not much. Especially when also considering, that the dataset will be split into train and test groups during the proces. 

## Versions and updates 
During the project timeline, the dataset was updated on november 23rd where a version 2.0.0 of the dataset was uploaded to Physionet. This was very late in the project duration, why the model was not modified to fit the new version. 
The  biggest difference from versino 1.0.0 to version 2.0.0 is that the developers have found, that a lot of the records in version 1.0.0 have been labelled wrong. As is, version 1.0.0 classifies a lot of records as non-brugada participants, when in reality the ECG signal belong to a person diagnosed with brugada syndrome. 
For our data analysis it means, that our model is training on ECG signals, that are actually "sick", but comparing its result with the label brugada==0. 
This means that our model might find a lot of false positives, that are actually true positives when knowing the full story. However, we can not definetively conclude that the model finds too many or too few false positives or negatives, because this project have yet to analyse the data in version 2.0.0. Therefore we can only speculate, wheter or not this is actually coherent with the accuracy of the model. 

In retrospect, this is one of the difficulties when working with a very new dataset. 

## Analysis
As our final dataset consists of 136 recordings, the data was divided equally between the training and test sets (50/50 split), resulting in 68 recordings being allocated to the training set. It is possible that the model's performance and the resulting outcomes would have differed if a larger proportion of the dataset had been allocated to the training set, as this could potentially have allowed the model to identify more underlying patterns and improve its ability to generalise. 


## Accuracy in models
When looking at the accuracy from the logistic regression model and the decisiontree, there is not much of a difference. For the logistic regression model, by evaluation at threshold, we see that the maximum accuracy is 0,647 at a threshold of 0.40. 
Comparing this to the accuracy of the decision tree, which is 0,603, both models would not be preferable in any clinical context. 

Instead of focusing on the ST-segment, our analysis focused on the R-peaks. However, this choice may have compromised the validity and reliability of our results, as there is currently insufficient scientific evidence to support the use of R-peak characteristics as a diagnostic marker for Brugada syndrome. The ST-segment, particularly its elevation in the right precordial leads, is a well-established feature in the electrocardiographic diagnosis of Brugada syndrome. Therefore, focusing on the R-peaks rather than the ST-segment may have limited the clinical relevance and diagnostic accuracy of our model.


# Conclusion
Based on the findings and the discussion it is concluded, that the current model is not suitable to identify Brugada Syndrome from ECG signals using R-peaks. 
Based on the ROC-curve, the area under the curve is 0,671. Because this is above 0,5 we can conlclude, that the model have learned a little, but not enough to be applied in a clinical context. 

This conclusion is based on the version 1.0.0 of the data, and it is therefore important to take into consideration, that the model trains on misleading grounds, where ECG signals are labelled wrong. 

It could be relevant to further investigate whether or not other features could be used to fit a better model, and to test this on version 2.0.0 with the corrected labels and information. 

Furthermore it could be relevant to evaluate the model at even lower thresholds than 0.30 to inspect if the distribution of FP and FN changes more. 

## Important
This repository will not be maintained to accomodate future versions other than 1.0.0.  








