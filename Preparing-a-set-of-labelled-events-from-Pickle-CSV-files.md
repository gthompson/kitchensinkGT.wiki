1. `10_select_best_events.ipynb`: This was my first attempt to find the best N events of each class, and create an input file for ingestion into Malfante's AAA code-base. [[More details]](10_select_best_events.ipynb)
1. `10_select_best_events.py` was exported from `10_select_best_events.ipynb` at some point. Not clear which is more current. But not important because we also have...

It does the following:
* Calls read_volcano_def() to get a list of subclasses allowed by Seisan
* Creates a list of subclasses allowed for ML
* Reads `catalog_all.csv` if it exists and subsets the DataFrame to certain columns. Otherwise, it calls build_master_event_catalog() on `catalog_all_original.csv`. Either way, the catalog DataFrame is dfall.
* Reads STATION0_MVO.HYP by calling parse_STATION0HYP().
* Begins main loop:
>* calls _count_by_subclass() ask asks user how many more events (N) of each class to reclassify
>* gets/updates fingerprints for each class by calling get_weighted_fingerprints(), and save_fingerprints()
>* selects best N unchecked events of each subclass based on quality, by calling _select_best_events()
>* user manually QCs these best N events (of each class) with qc_best_events()
>* these reclassified events are then merged back into dfall based on index, and dfall is written to `catalog_all.csv`
>* user is then asked if they want to loop again.
* remove_marked_events() is called, which subsets the catalog
* to_AAA() is then called on this subsetted catalog, and writes out `aaa_labelled_events.csv` 
* report_checked_events() is called to give information about the events reclassified so far

Functions defined within this code are parse_STATION0HYP(), add_station_locations(), plot_amplitude_locations(), deconvolve_instrument_response(), read_volcano_def(), build_master_event_catalog(), _count_by_subclass(), _select_best_events(), get_weighted_fingerprints(), save_fingerprints(), _merge_dataframes(), _guess_subclass(), qc_best_events(), remove_marked_events(), to_AAA(), and report_checked_events().

The notebook has some additional sections to:
* examine the variable onset of events listed in `aaa_labelled_events.csv`
* sort `catalog_all.csv` by trigger_duration, and plot one event at a time
* as above, but plot the detection window too
* view events marked for splitting
* read fingerprint files
* subset `catalog_all.csv` for events checked but not marked to ignore, delete or split. Hopefully this logic made its way into remove_marked_events().
* there must have been a bug where sometimes say when subclass=r but new_subclass=h, still had r=100 and needed to change this to r=0. 
* a test subset of dfall by columns

`10_select_best_events.py` was exported from `10_select_best_events.ipynb` at some point. Not clear which is more current. But not important because we also have:

`11_select_best_events_one_at_a_time.ipynb` and `12_select_best_events_one_at_a_time.py`. It looks like the latter was exported from the former on 2021/08/04 but not edited thereafter, while the former has been edited. So we go with the former. A big difference is that all functions have been moved to `libMontyML.py`. These are: read_volcano_def(), build_master_event_catalog(), parse_STATION0HYP(), qc_event(), get_weighted_fingerprints(), save_fingerprints(), remove_marked_events(), to_AAA(), and report_checked_events(). The main body of the program is otherwise similar to `10_select_best_events.ipynb`. It:
* Calls read_volcano_def() to get a list of subclasses allowed by Seisan
* Creates a list of subclasses allowed for ML
* Reads `MVOE_catalog.csv` if it exists and subsets the DataFrame to certain columns. Otherwise, it calls build_master_event_catalog() on `MVOE_catalog_original.csv`. Either way, the catalog DataFrame is dfall.
* Reads STATION0_MVO.HYP by calling parse_STATION0HYP().
* Begins main loop, now just one event at a time:
>* gets/updates fingerprints for best 100 events of each class (including checked events) by calling get_weighted_fingerprints(), and save_fingerprints()
>* user manually processes event with qc_event(), which also prompts user if want to loop again
>* the reclassified event is then merged back into dfall based on index, and dfall is written to `MVOE_catalog.csv`
* remove_marked_events() is called, which subsets the catalog
* to_AAA() is then called on this subsetted catalog, and writes out `aaa_labelled_events.csv` 
* report_checked_events() is called to give information about the events reclassified so far

Some other sections in this code:
* (useful for merging catalog from laptop with catalog on Hal) merge one catalog into another:
<pre>
# When I work on hal, I will want to build a full catalog 
# from all the event CSV files. But I would lose my checked events.
# So this is how I took care of that before.
# 1. Move the catalog file to a new name, e.g. MVOE_catalog_previous.csv
# 2. Move the original catalog file also, e.g. MVOE_catalog_original_previous.csv
# 3. Run the code above but with iterate=False
# 4. Now we should have a new MVOE_catalog_original.csv. 
#    Copy that to MVOE_catalog.csv
# 5. Now we need to update the newest catalog using the oldest. 
#    Any rows with matching file times should be replaced
print(dfall.path)

oldcatfile = 'MVOE_catalog_previous.csv'
newcatfile = 'MVOE_catalog.csv'
newcat = pd.read_csv(newcatfile)
newcat.update(pd.read_csv(oldcatfile))
newcat.to_csv('MVOE_catalog.csv')</pre>
* sometimes multiple S-files point to same WAVfile. this creates a many-to-many relationship. `reawav_MVOE_YYYYDD.csv` establishes the link between each S-file and each DSN WAV-file. (Better might be Sfile, SfileTime, DSNWavfile, DSNWavFileTime, ASNWavfile, ASNWavFileTime -> add to issues). A lengthy code here looks for rows in `catalog_all.csv` with matching filetime (I think this comes from DSN WAV-file). If there is a match:
>* S-file is read, including up to two Wavfile objects, which have their own filetime.
>* earliest Wavfile filetime is selected.
>* get corresponding S-file path (using find_sfile method in Wavfile class) and ensure the 'sfile' element in this row of dfall is set to this (the previous row likely already points to this).
>* if there is a classification mismatch between the two S-files (last row and this row), re-read the S-file (this seems unnecessary), and set the previous row mainclass and subclass to match (this assumes the second S-file is always correct, which seems incorrect).
>* if last row not checked, change its new_subclass to match current row subclass (not new_subclass, not sure why!)
>* if this row checked, change last row new_subclass to match this new_subclass, and update all the subclass percentages to match too
>* mark the current row for deletion, since we know the reclassification has been applied to both, and they refer to the same DSN WAV-file. the only difference can be in the S-file (we want the first), and the original main class and subclass (we chose values from the current row, not sure why).
* remove rows marked for deletion and write to `catalog_unique.csv` (result is 17,489 unique rows from laptop)
<pre>
import os, sys
import pandas as pd
LIBpath = os.path.join( os.getenv('HOME'),'src','kitchensinkGT', 'LIB')
sys.path.append(LIBpath)
import seisan_classes
SEISAN_DATA = os.path.join( os.getenv('HOME'),'DATA','MVO')
DB = 'MVOE_'

def sfile2spath(sfile):
    parts = sfile.split('.S')
    YYYY = parts[1][0:4]
    MM = parts[1][4:6]
    spath = os.path.join(SEISAN_DATA, 'REA', DB, YYYY, MM, sfile) 
    return spath    

catfile = 'catalog_all.csv'
dfall = pd.read_csv(catfile)

print('Number of rows %d' % len(dfall))
print('Number of unique filetimes %d' % len(dfall['filetime'].unique()))
print('Number of unique paths %d' % len(dfall['path'].unique()))

for i,row in dfall.iterrows():
    if i>0:
        if row['delete']==True:
            continue
        if row['filetime']==lastrow['filetime']:
            rows=[lastrow, row]
            
            # Fix the S-file path. Sometimes we have two S-files that point to same DSN MVO WAVfile.
            # We have to examine both S-files, and determine what name they should have based on the WAVfiles
            # they point to. The key is the first WAVfile in time. Then we ultimately drop the later S-file.
            predicted_sfilepath = ""
            first_wavfile = None
            for r in rows:
                sfilepath = sfile2spath(r['sfile'])
                sfileobj = seisan_classes.Sfile(sfilepath, use_mvo_parser=True)
                for wavfile in sfileobj.wavfiles:
                    if not first_wavfile:
                        first_wavfile = wavfile
                    if first_wavfile.filetime > wavfile.filetime:
                        first_wavfile = wavfile
            predicted_sfilepath, was_found = first_wavfile.find_sfile(mainclass=sfileobj.mainclass[0])  
            dfall.loc[lasti, 'sfile'] = os.path.basename(predicted_sfilepath)
            
            # Fix the subclass
            if row['subclass']!=lastrow['subclass']:
                sfileobj = seisan_classes.Sfile(sfilepath, use_mvo_parser=True)
                dfall.loc[lasti, 'mainclass'] = sfileobj.mainclass
                dfall.loc[lasti, 'subclass'] = sfileobj.subclass
                
            # If either event was checked, assume the new_subclass is correct
            keep = lasti
            if dfall.loc[lasti, 'checked'] == False:
                dfall.loc[lasti, 'new_subclass'] = sfileobj.subclass
            if dfall.loc[i, 'checked'] == True:
                dfall.loc[lasti, 'new_subclass'] = dfall.loc[i, 'new_subclass']
                for subclass in ['R', 'r', 'e', 'l', 'h', 't']:
                    dfall.loc[lasti, subclass] = dfall.loc[i, subclass]
                dfall.loc[lasti, 'checked'] = True
                dfall.loc[lasti, 'ignore'] = dfall.loc[i, 'ignore']             

            # Mark the duplicate for removal    
            dfall.loc[i, 'delete'] = 2
            
            # Print the modified rows of the dataframe  
            print(dfall.loc[[lasti, i], ['sfile','subclass','new_subclass', 'checked','delete']])
            
    lastrow=row
    lasti=i
    
# Remove duplicated rows previously marked for deletion
dfall = dfall[dfall['delete']!=2]
print('Number of rows %d' % len(dfall))

outfile = catfile.replace('all', 'unique')
</pre>
