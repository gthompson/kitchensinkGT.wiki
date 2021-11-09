What we will do here is go through the various codes in the MontserratML directory and reconstruct what they do.


1. `00_convert_seisandb_to_csvfiles.ipynb` and `00_convert_seisandb_to_csvfiles.py`: I believe the Python code is more recent, from memory and git history. main() is called which calls processSeisanYearMonth() one month at a time. 
* processSeisanYearMonth() does the following:
>* calls get_sfile_list(), 
>* loops over each S-file in the returned list, reading it in to an Sfile object, and constructing the paths to the linked WAV-files,
>* if there is a linked WAV-file with 'MVO' in the filename, this indicates it comes from the MVO Digital seismic network, so then processWAV() is called on it, returning the contents in a dict called eventrow. More info on processWAV() is given later.
>* parameters 'sfile', 'main class' and 'subclass' are added to this dict, and eventrow is then added to a list of dicts.
>* once all S-files for the year/month have been processed, the list of dicts is turned into a DataFrame and saved as a CSV file called `reawav_MVOE_YYYYMM.csv` file.
* processWAV() does the following:

