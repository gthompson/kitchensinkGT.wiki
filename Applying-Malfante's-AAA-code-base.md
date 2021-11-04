For ease, I copied the AAA repository into a folder in this repository [here](http://localhost:8888/tree/kitchensinkGT/PROJECTS/MontserratML/AAA-master). This allows me to modify this in a way to works best for the Montserrat dataset. 

I've added a [MONTSERRAT folder](http://localhost:8888/tree/kitchensinkGT/PROJECTS/MontserratML/AAA-master/MONTSERRAT) which contains configuration files.

I added several pre-computed features:
* band_ratio_1 (bandratio_[1.0_6.0_11.0]), 
* band_ratio_2 (bandratio_[0.8_4.0_16.0]), 
* medianF, 
* peakF, 
* bw_min
* bw_max 
by adding extra functions to [featuresFunctions.py](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/automatic_processing/featuresFunctions.py). These are loaded from from [precomputed_metrics.csv](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/MONTSERRAT/precomputed_metrics.csv). The read_montserrat function I added to [DataReadingFunctions.py](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/automatic_processing/DataReadingFunctions.py) ensures that precomputed_metrics.csv is a copy of the appropriate event CSV file.

A test data flow based on the one used by Falcin is contained in a Python Notebook called [test_montserrat.ipynb](http://localhost:8888/notebooks/kitchensinkGT/PROJECTS/MontserratML/AAA-master/automatic_processing/test_montserrat.ipynb). 

The workflow I had developed to loop over many different Trace IDs and included labels (jackknifing) is at [00_catalogue_reading_montserrat.ipynb](http://localhost:8888/notebooks/kitchensinkGT/PROJECTS/MontserratML/AAA-master/MONTSERRAT/00_catalogue_reading_montserrat.ipynb). 

# Algorithm

## Preparing the catalog

1. Copy external file MVO_labelled_events.csv from PyMSEC folder to [MONTSERRAT/catalog/MVO_labelled_events_filtered.csv](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/MONTSERRAT/catalog/MVO_labelled_events_filtered.csv)
1. Read external file MVO_labelled_events.csv from PyMSEC folder into a DataFrame called 'cat'. 
1. Print out total number of events, and by label
1. Create a blank list called 'frames'
1. Loop over rows fo 'cat' DataFrame. 
>* Read row['path'] (points to WAV file).
>* Replace '/WAV' (change to name of PyMSEC folder) with 'eventFiles' and add '.pickle' to WAV filename.
>* If found, update the row in 'cat' to point to the pickle file instead. (If not found, next row).
>* Load the corresponding event CSV file into DataFrame called 'tracedf'.
>* Set tracedf['filename'] = row['filename']
>* Append tracedf to frames
1. Concatenate all tracedf DataFrames from frames list into a single DataFrame called 'alltraces'.
1. Save alltraces to [MONTSERRAT/alltracesDFs.csv](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/MONTSERRAT/alltraceDFs.csv)
1. Print number of events each trace ID occurs in.
1. Save 'cat' to [MONTSERRAT/catalog/MVO_labelled_events_filtered.csv](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/MONTSERRAT/catalog/MVO_labelled_events_filtered.csv) and corresponding .pd file.

## Machine learning

1. Read general configuration from [config/general/newsettings_10.json](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/config/general/newsettings_10.json). Currently this sets analysis_type to "continuous", specific configuration to "config/specific/usecase1_continuous_classification/usecase1_EXAMPLE.json", ML algorithm to "RandomForestClassifier(n_estimators=100,criterion='entropy',bootstrap=True, class_weight=None)", splits the data 30 times into 50% training, 50% testing, sets the folder to "montserrat", the path_to_catalogue to "catalog/MVO_labelled_events_filtered.pd", the features to "path_to_config":"config/specific/features/features_montserrat.json", computation_domains to "time spectral cepstral", and thresholds to 0.8 for each class. The specific configuration defines the reading_function as 'read_montserrat', data_files as '*.pickle' and a path_to_data as 'Dropbox/MVO_labelled_events/'. It also seems to set a single time window of 15-s, sampling rate of 100 sps, a 2-pole bandpass filter from 0.5-25 Hz, and 256 samples per FFT.
1. Read and check the configuration
1. Set list of trace IDs to loop over ['MV.MBWH..SHZ', 'MV.MBLG..SHZ', 'MV.MBRY..SHZ']
1. Set list of minimum weight to loop over (1-4)
1. Set list of lists of classes to include [ ['l', 't'], ['e', 'r'], ['h', 'l', 't'], ['h', 'l', 't', 'r'], ['e', 'h', 'l', 't', 'r'] ]
1. Define functions to filter alltracesDFs by:
>* traceID
>* classes
>* minimum weight
1. Define function to check that there are sufficient traces in each class to continue (I use 30)
1. Loop over traceIDs:
>* Write this traceID to MONTSERRAT/current_traceID.txt (used by DataReadingFunctions.py).
>* Loop over minimum weights
>>* Loop over classes to include
>>* Load the catalog pd file into 'cat' DataFrame
>>* print traceID, classes included, minimum weight
>>* initialize dict called 'results' with traceID, classes, minWeight, NtraceID, Nclasses, Nweight, counts
>>* if there are enough events in each class:
>>>* create Analyzer object called 'analyzer' using the config and 'cat' DataFrame. analyzer.catalogue is now the 'cat' DataFrame. 
>>>* run Analyzer.learn method. This is where it gets complicated!

Analyzer.learn:
1. Create a FeatureVector object called 'features', which has attributes including domains, featuresFunctions, featuresValues, n_domains and n_values. It calls features._readFeaturesFunctions() to load [config/specific/features/features_montserrat.json](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/config/specific/features/features_montserrat.json) 
1. Loop over each row in analyzer.catalogue:
>1. Get the start time, duration, path. 
>1. Call the requestObservation function in DataReadingFunctions.py which calls the read_montserrat function set in the config, and returns fs and signature. 
>1. Return unfiltered signature as an element of allData list, and the label is returned as an element of allLabels list. 
>1. Bandpass filter (which uses fs) is commented out currently, but okay because I pre-filter traces (and remove trend, etc.).
>1. Call extract_features from [automatic_processing/tools.py](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/automatic_processing/tools.py) which:
>>* Optionally (currently True) normalizes the signature
>>* Calls features.compute() which converts signature to correct domain (not needed for time) and 
>>>* 
>>* 
 
>>>* compute accuracy (mean and standard deviation)
>>>* 
>>*

Each event is read from a symbolic link at MONTSERRAT/eventFiles which points to the PyMSEC parent folder.

Results from Paris are at [MONTSERRAT/results.csv](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/MONTSERRAT/results.csv). These can be compared with results obtained without the extra features I added [here](http://localhost:8888/edit/kitchensinkGT/PROJECTS/MontserratML/AAA-master/MONTSERRAT/results_without_extra_features.csv).

