Data reduction is pretty straightforward. The two things you’re mostly checking for are a) retention time and b) qualifier ions. If the retention time and qualifier ions match, it’s likely a hit. If you’re not sure, just leave it in and the reviewers will tell you if you need to delete the compound from the data. It seems weird at first, but the more you do it the easier it gets. Data reduction is more difficult with highly saturated and matrix samples because they likely require manual integration.

# Manual Integration
Manual integration is done when compound peaks aren’t being identified properly. The integration might have the wrong baseline, retention time, or peak cutoff. 

[insert examples of each]

When manually integrating, you need to print out the graphics report before and after fixing the integration. 

To manually integrate a peak (while in `QEdit Quant Result`):
1. Go to `QEdit` > `Graphics Report to Printer` for the compound *before* you manually integrate the peak.
2. Zoom into the peak to see it better, then hold down the right-click button on the mouse and drag it. This sets the new baseline for integration. Try to make sure the baseline is straight.
3. Go to `QEdit` > `Graphics Report to Printer` for the compound *after* you manually integrate the peak. Make sure you can see the peak fully when you print the graphics report.
4. Stamp the manually integrated graphics report. Check the reason for manual integration and initial with the date.

Compounds that usually require manual integration in dirty samples (like 90% of the time it’s at least one of these):
* vinyl chloride
* 1,1-dichloroethene
* cis-1,2-dichloroethene
* benzene
* trichloroethene
* toluene
* ethylbenzene
* m,p-xylene
* o-xylene
* isopropylbenzene
* n-propylbenzene
* 1,3,5-trimethylbenzene
* 1,2,4-trimethylbenzene
* p-isopropyltoluene

# Non-integrated peaks
Some peaks are so saturated that they don’t get integrated at all when the data is initially calculated. Other times, the peak is next to an extremely saturated peak so the program fails to recognize the peak is there. Check the second page of the raw data to see if there are any extremely large unidentified peaks. Do a TIC search to identify the compound. To do so:
1. Right-click on the unknown peak. It should pull up a spectra for the specific scan. 
2. Right-click on the spectra. This should generate a screen showing compound identification.
* If the compound is in the compound list, manually integrate the peak.
* If the compound is not in the compound list, print the identification for that compound (we call this a TIC).