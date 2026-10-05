# HDS-F26-Group5-Brugada-HUCA
Group 5 repository for Health Data Science course

### Group members
- Ditte Feldt Jørgensen
- Freja Kyndesen
- Katrine Gaarde
- Maria Henriksen

# Project title
Brugada-HUCA: 12-Lead ECG Recordings for the Study of Brugada Syndrome

## Project topic
Brugada-HUCA: 12-Lead ECG Recordings for the Study of Brugada Syndrome

### Dataset
From PhysioNet Database: https://physionet.org/content/brugada-huca/1.0.0/

### Citations
Costa Cortez, N., & Garcia Iglesias, D. (2026). Brugada-HUCA: 12-Lead ECG Recordings for the Study of Brugada Syndrome (version 1.0.0). PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/0m2w-dy83
Version: 1.0.0, from Feb 2. 2026

### Access type 
Open access 

### Information about the dataset
The dataset is about the Brugada syndrome, which is a potentially fatal cardiac arrythmia. The data is collected retrospectivley. 
There is a total of 363 subjects, including 76 patients diagnosed with Brugada syndrome. 

Wach waveform file consists of 2 standard ECG leads - |, ||, |||, aVR, aVL, aVF, V1, V2, V3, V4, V5, V6, recorded over a 12-second period at a sampling frequency of 100 Hz. 
Signal amplitudes are expressed in millivolts (mV). 

### What is Brugada syndrome? 
Brugada syndrome is a rare but potentially fatal cardiac arrythmia. It is characterized by distinctive ECG abnormalities, including a coved-type ST-segment elevation in leads V1-V3 often accompanied by a right bundle branch block pattern. 

<img width="331" height="245" alt="image" src="https://github.com/user-attachments/assets/90b6e96e-ed07-481a-8e28-31d716925ce7" />

[Picture from: https://my.clevelandclinic.org/health/diseases/16813-brugada-syndrome?fbclid=IwY2xjawUwKNFleHRuA2FlbQIxMQBwZG9mA3NydGMGYXBwX2lkATAAAR5VC8Da3CBltA5R7QWF8Is1061kF4L9qD2GSvOHMvS_7dbDp8NGXY5CEF1CdA_aem_1vf2jkmsHK7G2_AuzzVGDQ]

### Labeling
The labels used in the dataset are patient_id, basal_pattern, sudden_death and brugada. 
<img width="560" height="209" alt="image" src="https://github.com/user-attachments/assets/dbe803ad-0045-4768-8461-06c4419ecff4" />

Diagnostic labeling of the subjects was performed by an expert electrophysiologist with clinical experience in the diagnosis and management of Brugada syndrome. 

### Preprocessing
The data and signal quality have been verified prior to dataset release, but have otherwise not been altered. If the signal quality was bad, the data of the subject has been excluded. Therefore the 363 subjects have been accepted into the dataset. 


# Group data analysis

### Setup in python
Required packages in pyhton to work with the data: 
- numpy as np
- pandas as pd
- wfdb
- matplotlib.pyplot as plt
- scipy.signal (including: butter, sosfiltfilt, filtfilt, iirnotch, resample_poly)

### Testing the content of the dataset
We have tested the content of the dataset before beginning a full data analysis. The purpose of this is, that we verify the channels, the units and the number of records, and comparing this to the known informations about the dataset, as descriped above. 

The test can be revised in the file: "Testing the content of the dataset.ipynb", and contains the following steps:
- Importing packages
- Test that the data exist.
- Testing the content of the header for the first record

### Selection of subjects
The dataset contains 363 subjects total, including the 76 who are diagnosed with Brugada syndrome. 
For the following analysis we select a smaller amount of subjects, so that the number of diagnosed patients match the number of non-diagnosed patients. 

This is done in the file: "Selection of subjects.ipynb"

It was found that a few subjects were labelled with brugada=2, which is not described in the dataset description. 
We therefore only work with the two valid labels given by the metadata file: 
<img width="546" height="40" alt="image" src="https://github.com/user-attachments/assets/f42ffad0-6ebe-4ddd-b329-8d1fe2e88391" />

The diagnosed subjects were consequently narrowed down to only those labelled brugada=1. The number of non-Brugada subjects was then matched to the number of Brugada subjects by randomly undersampling the non-Brugada class.

The final dataset consists of 138 subjects, with an equal distribution between diagnosed and non-diagnosed subjects (50/50).






















## Project status
Work in progress

