`dfall_tools.ipynb` appears to have codes that migrated from [[10_select_best_events.ipynb]](https://github.com/gthompson/kitchensinkGT/blob/master/PROJECTS/MontserratML/10_select_best_events.ipynb). I have copied those notes here, but they are for the latter, and I still need to examine the former:
* examine the variable onset of events listed in `aaa_labelled_events.csv`
* sort `catalog_all.csv` by trigger_duration, and plot one event at a time
* as above, but plot the detection window too
* view events marked for splitting
* read fingerprint files
* subset `catalog_all.csv` for events checked but not marked to ignore, delete or split. Hopefully this logic made its way into remove_marked_events().
* there must have been a bug where sometimes say when subclass=r but new_subclass=h, still had r=100 and needed to change this to r=0. 
* a test subset of dfall by columns

`count_sfiles.ipynb`: for MVOE_ Seisan database, this counts:
* cum_N_sfiles, 
* cum_N_DSN_wavfiles, 
* cum_N_DSN_traces, 
* cum_N_ASN_wavfiles,

`seisanDBwrappers.py` may be an obsolete library. It contains the following definitions:
* def get_sfile_list(SEISAN_DATA, DB, startdate, enddate): 
* def generate_monthly_csv(mm, flag_sfiles_only=False):
* def sfilecsv_daycount(list_of_csv_files):
* def generate_monthly_wav_csv(mm):
* def wav_to_picklefile(wavfile):
* def resp2stationxml(SEISAN_DATA, montserrat=False):
*     We still have the problem that once corrected, an inventory could contain definitions for say MV.MBGH..BHZ and MV.MBGH..HHZ.
* def seisanfap2stationxml(fapfile, stationXMLfile):
* def create_event_picklefiles(SEISAN_DATA, DB, YYYY, MM, shortperiod, MAX_FILES_TO_PROCESS=999999):
* def create_event_spectrograms(SEISAN_DATA, DB, YYYY, MM):                       
* def pickle2csv(SEISAN_DATA, DB, YYYY, MM, MAX_FILES_TO_PROCESS=999999):
* def create_catalog_website(SEISAN_DATA, DB, YYYY, MM):                       
* def build_event_webpage(allwebpages, c, streamdf=None, streamplot=None, sgramplot=None, csv=None):
* def summarize_each_event(SEISAN_DATA, DB, YYYY, MM):
* def events_from_channel_detections(st): 
* def sfiles2csv(SEISAN_DATA, DB, startdate, enddate, csvfile, MAXFILES=99999):
* def processREAfiles(SEISAN_DATA, DB, YYYY, MM, MAXFILES=3):
* def processSeisanYearMonth(SEISAN_DATA, DB, YYYY, MM, MAXFILES=999999):
* def processSeisanYearMonth2(SEISAN_DATA, DB, YYYY, MM, MAXFILES=999999):
* def processWAVfiles(SEISAN_DATA, DB, YYYY, MM, MAXFILES=3):
* def choose_best_events(SEISAN_DATA, NUM_EVENTS, mainclass, subclass):
* def processWAV(wavfile, shortperiod=False, correct_data=False, make_png_files=False):