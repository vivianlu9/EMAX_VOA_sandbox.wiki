Sometimes things just don't work in the lab. This page will (hopefully) document the most common problems I've seen in the lab and how to fix them.

## DCC is failing
When this happens, the easiest solution to try first is to change your standards. If all of the compounds are trending high, change your IS/SS. If specific compounds are trending low but the rest are fine, you may need to make other adjustments. 

If these compounds are low, change your KET-AA:
> Acrolein, Acrylonitrile, Acetone, 2-Butanone, 4-Methyl-2-Pentanone, 2-Hexanone

If these compounds are low, change your GAS:
> Dichlorodifluoromethane, Chloromethane, Vinyl chloride, Bromomethane, Chloroethane, Trichlorofluoromethane, Vinyl acetate

If this compound is low, change your CS2:
> Carbon disulfide

If these compounds are low, change your 4 ADD:
> Methyl acetate, Cyclohexane, Methylcyclohexane, 2-Butanol

If these compounds are low:
> Acrolein, 2-chloroethyl vinyl ether (2-cleve), Methyl tert-butyl ether (MTBE), Ethyl tert-butyl ether (ETBE), Isopropyl ether (DIPE), Tert-amyl methyl ether (TAME), Tert-butyl alcohol (TBA), Ethyl methacrylate, Trans-1,4-dichloro-2-butene

1. Change your standard
2. Change the trap (use a new trap)
3. Change the water management
4. Change the transfer line (most likely need to ask Diem or Robert to help you with this)

Usually the first two will work for the oxygenates (the ethers and TBA) but not always. Changing the trap and water management might help with acrolein, trans-1,4 and 2-cleve recovery, but if that doesn't work the most likely solution is to change the transfer line. We try not to change the transfer line too often because that part's expensive, but if we really need those analytes for a project then we don't have a choice.

### Other Adjustments
I don't like doing this because doing this makes it harder for other people to prep QC for your instrument, but if all of the above doesn't work, it is possible to adjust the spiking ratios of your standards to make the DCC pass. 

Ex: Vinyl chloride is failing low, so instead of spiking 1.0μL of GAS std, you can try spiking 1.1μL and vice versa.

## I tried running a sample and I don't see any data?
First, check that you input the correct data path when you started the sequence. It's possible you forgot to change the data folder before running the sequence (this happens a lot when you're setting up your sequence for the day and you overlooked that). 

### The folder is correct, but there's still nothing?
Check the run log in Instrument Control. If it says any error along the lines of "No emission current at [x] minutes", that means the filament in the ion source burnt out. When the filament burns out, it's completely unusable and you have to either switch to the other filament or open the MS to replace it.

[Checking filaments](https://github.com/vivianlu9/EMAX_VOA/wiki/Checking-filaments)

[Opening the MS]

### The filament is fine, but the data looks weird?
Sometimes, the computer will collect data but the data is blank or the responses look significantly lower than usual. This usually indicates an issue when purging the sample (didn't purge, needle plugged, foaming sample, etc).

**No peaks?**

Sometimes the autosampler will move the vial to the soil cup but there was a problem in the process (it dropped the vial, the elevator jammed when raising the vial up, etc). Check the septa for the sample that had issues to see if there's a puncture. If there isn't one, then the autosampler didn't purge the sample at all. If possible, try to watch the autosampler while it moves the vial to see if you can spot a specific issue with the movements. If it's a consistent issue, let Diem know so she can schedule a repair.

**Low responses?**

If the responses are significantly lower than usual, it's most likely one of three possibilities:
1. Bad IS/SS spike
2. Plugged needle
3. Foaming sample or matrix interference

To determine which one is the problem, check the sample itself. If you shake the sample and there are massive bubbles that linger (think soapy water bubbles), the sample is most likely foaming. If you're not sure whether a sample is foaming or not, you can show Diem and ask. Running a foaming sample can sometimes contaminate the trap/water management/GC. If the sample is too foamy to run safely, the instrument will halt the run and pop an error code in the instrument log. Usually the data will look like a complete mess with extremely large peaks and significantly shifted retention times.

[example of foaming sample data]

If the sample itself looks clean but the IS responses are failing, it's likely because the autosampler needle is plugged. This can happen for a variety of reasons (usually because the samples being purged had sediment at the bottom that clogged the needle). To determine whether this is the case, get the [flowmeter] and purge any vial (I usually test this with a BFB vial). You do not need to bake the trap out before testing this, because you'll have to bake it out after purging the test anyway.