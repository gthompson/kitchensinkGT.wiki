## Improvements

* SeisanDB to Pickle/CSV:
>* Extract station and volcano coordinates too.

* Metrics:
>* Should a stronger high pass filter be used?
>* I could use peak amplitudes across the network. Perhaps by running ASL on that. Only because MBLG is so often much larger than other traces for rockfalls, but not necessary for earthquakes.
>* Spectrograms are often taken to be the most useful metric, since they combine amplitude, phase, frequency and time. Is there a way to include them, given that window length changes and start/end of event within time window is unknown?
>* some "magnitude" of each event might be useful too, e.g. from energy-magnitude scale.
>* is signal to noise used?
>* If phase pick times, locations and magnitudes are available, I should include that information, though weighted in a way that reflects that such information is sparse. If P and S picks exist, event is likely t (or R). If only P, it might be h. If neither, r, e, or l are possibilities too. However, if no picks, could still be t, R or h (even l). 
>* I could examine the frequency metrics before and after peak amplitude time. And an envelope. What events would this help for:
>> * r might be expected to have a single peak. Frequency no different before and after.
>> * e could peak twice - in l and r phase. Frequency around each should be constant, but different from other peak.
>> * l should peak once.
>> * h should have a different frequency before and after peak. So this is where measuring frequency on time windows is potentially most useful.
> * t should peak once and frequency be constant before and after peak.

* Fingerprints:
> * I may need to build a statistical model for each NSLC. And then I could combine guesses from each good channel, perhaps weighted by amplitude or signal-to-noise. The event summary CSV files are then useless. This requires a mechanism to deselect bad traces during manual review, below.

* Picking:
>* Would AR_pick be good for detecting impulsive onsets, to separate VTs and hybrids from rockfalls? Not sure how it would do with LPs.
>* I could visually pick the start and end of waveforms (might need MATLAB). Could I create an efficient way to then update metrics?

* Keeping previous work:
> * Need to keep the work I have done. So need a mechanism that can easily update metrics, and transfer information from previously reviewed events.

* Event review/labelling:
>* Implement an interface more like eev (use MATLAB?) to navigate between events more easily? I may have already implemented skipping back or forwards one event, and this may be enough.
>* 3-D traces should be included in the visual reclassification.
>* A mechanism needs adding to deselect/weight out visually poor traces, rather than do this only at the event level. Those would then be removed from the corresponding tracesdf CSV file.
>* Do I need a stronger filter for visual classification?
>* Add option to replace full time window with the zoom in window, to sort-of autosplit.
>* It might be better to move the manual picking to MATLAB. That would make it easier to select zoom windows, signal onsets and offsets, pick phases and signal peaks, and de-select channels, as well as apply tools like noise suppression and polarization analysis. To apply polarization analysis, I would need to pick a source location for rotating seismograms. This could be based on travel-time location - if available - or on peak-amplitude time differences, or ASL.

* Choosing events:
>* It might be best to focus on events before the dome collapsing phase, as those are predominantly just earthquakes. However, we have only the ASN for that time period, and those data clip.

* Splitting events:
>* A separate process needs to be divised for splitting marked events. Run processWAV to get updated metrics.

Ensure I save the subclass models each time, so workflow could be:
* Choose number of events for model.
* Select next event. (PYTHON)
* Show waveform plots. Try noise suppression. (MATLAB)
* Show spectrogram. (Create PNG with Python to fixed path. Open in MATLAB).
* Show spectrum. (Create PNG with Python to fixed path. Open in MATLAB).
* Show polarization plot (spectrogram? MATLAB)
* Show any travel-time location, magnitude, phase picks. (MATLAB: get from eventdf/tracedf).
* Show metrics for each trace. (tracedf)
* Show location from ASL, and event magnitude. (Do we run these in real-time in Python after selecting traces?)
* Show guess classification from model. One per channel. (Python.)
* Show on/off times and phase times from network detection and phase picker. (on MATLAB waveform plots).
* Allow user to deselect channels (MATLAB waveform plots). This triggers those channels to be deleted from the trace metrics df.
* Allow user to define multiple event on/off times. (MATLAB waveform plots). This triggers old event to be ignored, and new events to be created, and added to the queue for computing metrics. Any phase picks, locations, magnitudes within timewindow of a new event need to be copied too.
* Allow user to pick phases (MATLAB waveform plots). This will positively identify as earthquake, not rockfall.


