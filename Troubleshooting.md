Sometimes things just don't work in the lab. This page will (hopefully) document the most common problems I've seen in the lab and how to fix them.

# DCC is failing
When this happens, the easiest solution to try first is to change your standards. If all of the compounds are trending high, change your IS/SS. If specific compounds are trending low but the rest are fine, you may need to make other adjustments. 

If these compounds are low, change your KET-AA:
> * acrolein
> * acrylonitrile
> * acetone
> * 2-butanone
> * 4-methyl-2-pentanone
> * 2-hexanone

If these compounds are low, change your GAS:
> * dichlorodifluoromethane
> * chloromethane
> * vinyl chloride
> * bromomethane
> * chloroethane
> * trichlorofluoromethane
> * vinyl acetate

If this compound is low, change your CS2:
> * carbon disulfide

If these compounds are low, change your 4 ADD:
> * methyl acetate
> * cyclohexane
> * methylcyclohexane
> * 2-butanol

If these compounds are low even after changing standards:
> * acrolein 
> * 2-chloroethyl vinyl ether (2-cleve)
> * methyl tert-butyl ether (MTBE)
> * ethyl tert-butyl ether (ETBE)
> * isopropyl ether (DIPE)
> * tert-amyl methyl ether (TAME)
> * tert-butyl alcohol (TBA)
> * ethyl methacrylate
> * trans-1,4-dichloro-2-butene
> * napthalene

1. Change the trap (use a new trap)
2. Change the water management
3. Change the transfer line (most likely need to ask Diem or Robert to help you with this)

Usually the first will work for the oxygenates (the ethers and TBA). Changing the trap and water management might help with acrolein, trans-1,4 and 2-cleve recovery, but if that doesn't work the most likely solution is to change the transfer line (very much a last resort).

## Other Adjustments
I don't like doing this because doing this makes it harder for other people to prep QC for your instrument, but if all of the above doesn't work, it is possible to adjust the spiking ratios of your standards to make the DCC pass. 

> Ex: Vinyl chloride is failing low, so instead of spiking 1.0μL of GAS std, you can try spiking 1.1μL and vice versa.

# I tried running a sample and I don't see any data?
First, check that you input the correct data path when you started the sequence. It's possible you forgot to change the data folder before running the sequence (this happens a lot when you're setting up your sequence for the day and you overlooked that). 

## The folder is correct, but there's still nothing?
Check the run log in Instrument Control. If it says any error along the lines of `No emission current at [x] minutes`, that means the filament in the ion source burnt out. When the filament burns out, it's completely unusable and you have to either switch to the other filament or open the MS to replace it.

[Checking filaments](https://github.com/vivianlu9/EMAX_VOA/wiki/Checking-filaments)

[Opening the MS](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/Opening-the-Instrument)

## The filament is fine, but the data looks weird?
Sometimes, the computer will collect data but the data is blank or the responses look significantly lower than usual. This usually indicates an issue when purging the sample (didn't purge, needle plugged, foaming sample, etc).

### No peaks?
Sometimes the autosampler will move the vial to the soil cup but there was a problem in the process (it dropped the vial, the elevator jammed when raising the vial up, etc). Check the septa for the sample that had issues to see if there's a puncture. If there isn't one, then the autosampler didn't purge the sample at all. If possible, try to watch the autosampler while it moves the vial to see if you can spot a specific issue with the movements. If it's a consistent issue, let Diem know so she can schedule a repair.

### Low responses?
If the responses are significantly lower than usual, it's most likely one of three possibilities:
1. Bad IS/SS spike
2. [Low purge flow](https://github.com/vivianlu9/EMAX_VOA/wiki/Purge-Flow)
3. [Foaming sample or matrix interference](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/Sample-Preparation#foamingslimy-samples)

These are less common, but may also happen:

4. Concentrator isn't heating up (likely a fuse or electrical issue)
5. Column is broken (big big problem if it happens, but exceptionally rare)

# The tune check keeps failing
Fixing this depends on what is is failing specifically. Most of the time, [retuning](https://github.com/vivianlu9/EMAX_VOA/wiki/Tuning-the-Instrument) the instrument will solve the problem. On instruments running Agilent software, you can fine-tune the dynamically ramped parameters to adjust specific ions. 

## Dynamically ramped parameters
> This works when the highlighted ion is failing high/low.

![BFB](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/5d257a1a-0d64-4a7e-bb91-351fc6b0ec0b)

1. Go to `View` > `Tune and Vacuum Control` > `Parameters` > `Edit Dynamically Ramped Parameters`.
2. Adjust the value of `Mass 219` up/down by `0.2` (Up if failing low, down if failing high).

![DYNAMIC](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/9995aa1e-e99b-46e6-aaa9-590a91bb049f)

3. Click `Send Values Now` before closing the screen and returning to `Instrument Control`. You do not need to save the BFB.

![DYNAMIC1](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/6b417eae-fc80-4354-afc0-a807c845ba9b)

4. Rerun tune check to see if it passes. Adjust as needed.

## Repeller
> This works when the highlighted ion is failing high/low (usually high). This is especially common on `J1`.

![BFB repeller](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/90621961-486b-4c56-9fbc-33bec071244f)

1. Go to `View` > `Tune and Vacuum Control` > `Parameters` > `Edit MS Parameters`.
2. Adjust the `Repeller` value up/down by about `2.0-3.0` (up if low, down if high).

![repeller1](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/786f9c26-cb5c-4eb8-97ac-3052901207eb)

3. Save `BFB.U` and return to `Instrument Control`.
4. Rerun tune check to see if it passes. Adjust as needed.

# The update time on the ICAL is wrong

## ChemStation
In my experience, usually the issue is that the update time when you generate the List Compounds and Response Factors are different from the time shown when you calculate/generate a quantitation report. To fix this:

1. Go to `File > Edit Method`.
2. Run through the prompts. `Calculate/Generate Report` should be checked and `Summary to Screen` should be unchecked (unless you want to close a bunch of windows every day I guess).
3. Click `Save Method`. This will not change the update time permanently, but it will correct the update time on the Response Factors sheet, the List Compounds, and the ConCal sheet showing percent recoveries and RRF.

## Agilent
Sometimes, the update time gets "stuck" and the update time shown when the data is collected is different from the update time shown when you recalculate the data. 

When this happens, you just have to remember to recalculate all the data before you proceed with data reduction. There's no permanent fix for this unfortunately, but on the bright(?) side this problem usually resolves itself the next time you process an ICAL for that method. 

If it helps you to remember, you can write down the correct update time/date for that ICAL on a sticky note and leave it on the monitor as a reminder to check.

# Instrument Blank Contamination?
* If you see chloroform, the water filter probably needs to be changed. Inform the supervisor so they can arrange a filter replacement.
* If you see styrene and the vials are from a brand new shipment, the vials need to be baked before using. Inform the supervisor so they can tell the sample custodian to bake the vials.
* If you see anything else and the samples from the previous day had extremely high responses for that analyte, the instrument itself is contaminated and you need to run rinses to flush out the contamination. In extreme cases, you may even need to change the trap and transfer line. **Do not analyze samples until the contamination is gone.**
> Adding 100uL of methanol to the rinse helps with cleaning up the instrument faster. Do not add more than 100uL; it will cause the instrument to stop running.

# Compound peaks look weird
* The trap probably needs to be changed if the peaks are splitting (especially common with trichlorofluoromethane).
* If the alcohol peaks are dragging and you ran a foaming sample, change the water management.
* If the peaks look fine but the retention time is shifted significantly (>0.16min), run the sample at a dilution factor (start at 5x). The sample probably has matrix interference that’s causing the retention time to shift.