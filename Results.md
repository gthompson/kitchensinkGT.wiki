# Original Dataset
* Events: 217,290 transients detected on the MVO digital seismic network between 1996/10/21 and 2008/10/16.
* Labels: Five main labels used by MVO for local volcano-seismic events: rockfall (ROC: 58%), hybrid (HYB: 19%), long-period (LPE: 11%), lp-rockfall (LP-ROC: 5.8%), and volcano-tectonic (VT: 3.1%). 

# Methods 1: From the original dataset to our dataset
* We computed a range of data quality and statistical and physical metrics on each waveform trace for each transient
* Waveform QC: We automatically removed waveforms with dropouts (and list other problems we look for here). 
* We computed a range
* We manually reviewed/reclassified transient classifications until we had approximately 100 transients of each class (total 522). 

# Results 1
* ~21% of these transients were incorrectly classified at MVO. 

# Methods 2: Supervised ML
* code from [http://github.com/malfante/AAA]. This code was used by Malfante et al. (2008) to classify 109,609 transients at Ubinas volcano with a 93.5% accuracy. They transformed each waveform into a set of 102 features: 34 features for each of three domains (time, spectral, cepstral). 
* We added 5 frequency features of our own, including band ratios, peak frequency, median frequency, bandwidth, and (not yet done) frequency change. The resulting 107-point vectors of features were then used for modeling. 
* The dataset is randomly divided 50 times into training and testing datasets, to produce a robust model. One model is produced per channel. We use the Random Forest Classifier algorithm from the scikit-learn library. For each waveform, a probability is computed for each class.

Initial results are promising. Separate models for 3 channels yield accuracies of 76-80%. If the LP-ROC class is omitted (following Langer et al, 2006), accuracy rises to 82-85%. If only VT and LP classes are considered, accuracy is 96-99%. We intend to expand our labelled dataset to 1000 events, add new features, build models for each channel, and reclassify the catalog of 217,290 transients by a weighted average of probabilities.