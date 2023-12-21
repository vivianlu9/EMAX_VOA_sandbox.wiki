When preparing samples, we want to prepare them as quickly as possible *while they're cold* to minimize evaporation (since the target compounds are volatiles). When we analyze the samples however, they should be at *room temperature* when they’re purged. If the samples are still cold when they’re purged, the surrogate recovery will be low (likely failing). This applies to all water and soil samples, regardless of method.

**[Water](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/#water)**

**[Soil](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/#soil)**

**[Liquid/Sludge](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/#liquidsludge)**

**[Product](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/#sludge)**

***

# Water
Water samples are analyzed based on the method. Follow the method’s SOP to prepare samples.

## Foaming/slimy samples
### How to check if sample is foaming/slimy?

If you shake the sample and there are massive bubbles that linger (think soapy water bubbles), the sample is most likely foaming. If you're not sure whether a sample is foaming or not, you can show Diem and ask _before_ you purge it.

Running a foaming sample can sometimes contaminate the trap/water management/GC. If the sample is too foamy to run safely, the instrument will halt the run and pop an error code in the instrument log. Usually the data will look like a complete mess with extremely large peaks and significantly shifted retention times.

[example of foaming sample data]

Slimy samples can be treated the same way as foaming ones. The slimy samples I've seen tend to be extremely opaquely white. These samples tend to have extremely low IS responses due to matrix interference and need to be run at a dilution for the data to be reportable.

### How to prepare a foaming/slimy sample?

Foaming samples cannot be prepared at 1x (25mL) because they'll contaminate the instrument and possibly damage it. When we prepare these, we usually start at 5x (5.0mL) and shake it to see if it's still foaming. If it is, we prepare at 10x (2.5mL) and so on until the sample is no longer significantly bubbly (a few lingering bubbles are ok). Keep an eye on the sample when it's purging - the bubbles that form shouldn't reach the top of the vial. If they do, stop the autosampler and bake out the concentrator.

Slimy samples mostly follow the same logic as foaming ones. We prepare at 5x (5.0mL) first and analyze it to see if the IS responses are passing. If it still fails, we prepare at 10x (2.5mL) and so on until the IS responses are passing.

### Notes
* If a sample is foaming or slimy, ALWAYS make a note of it in the case narrative. Take note of physical characteristics of the sample, if possible (ex: cloudy white sample, slimy).
* You don't have to start at 5x and work your way down when running dilutions. If you prepare it at 5x and the sample is still very bubbly even before purging, don't run it because it'll damage/contaminate the instrument. Use your best judgement when running the samples and always ask if you're not sure.
* The sample is being run at a dilution factor, but we don't report this as a dilution. We report this as an initial run.

## Dirty Samples
Sometimes, water samples are *extremely* concentrated and analyzing the sample at full volume will contaminate the instrument. For those samples, the initial run will be reported at a dilution factor. This only applies if we haven’t already analyzed the sample at full volume. If the sample was already analyzed at full volume and *the* data is reportable, report the initial run.

We cannot determine whether a sample’s initial run will be reported at a dilution factor until we have dilution data that is within the method’s initial calibration range. When we have the data:
1. Take the highest target compound recovery value and multiply it by the dilution factor.
2. If the value is over 100x the highest ICAL level, we do not analyze the initial run at full volume. We analyze at the next lowest dilution factor. Repeat until the value is within range.

**Ex 1:** The highest compound value for a water sample is 49.52ppb at a 250x dilution factor (assuming highest ICAL level is 100). 
> 49.52ppb x 250 = 12,380ppb

For this sample, we would analyze the initial run at 5x because 100ppb x 100 = 10,000ppb and the highest compound value exceeds this.

**Ex 2:** The highest compound value for a water sample is 59.04ppb at a 2500x dilution factor.
> 59.04ppb x 2500 = 147,600ppb

For this sample, we would analyze the initial run at 25x. At 5x the value would be 29,520ppb and at 10x the value would be 14,760ppb (both over 10,000ppb).

## Screenings
Some projects are known to be extremely dirty, or are found to be extremely dirty when analyzed. We run screenings on those projects to save time and minimize reruns/downtime from instrument contamination. 

For screening, we analyze all samples at 50x on any working instrument. No QC is required for screening data, so we tend to run the samples on instruments that need to be flushed, instruments that cannot pass QC requirements for the project, or at the end of the sequence on an active instrument. 

We then take a sheet to write down the calculated recoveries for each sample at 1x. From here, we calculate what dilution factors to run each sample at.

> Screening requires us to use one of the provided vials for analysis, meaning we only have two vials left for actual analysis. When picking vials for screening, try to use the vials with the largest bubbles (>6mm). We only use the screening vial for analysis as a last resort.

# Soil
Analyzing soil samples is a bit different from water because they need to be weighed before analysis and there are only two vials vs three for water, so you don’t have many chances when analyzing soil. If a soil sample needs a dilution, the dilution has to be analyzed in methanol. The way soil samples are collected means it’s impossible to dilute the sample collected for the initial run without significantly altering the results since the calculations are based on weight. **Make sure soil samples have a weight log before analysis.**

Usually, soil samples come as a set of two soil vials and a methanol vial. Sometimes, the vials will leak during transit so they’re dry by the time we receive them. If vials arrive dry, it’s impossible to analyze them. Inform the supervisor if a vial is completely dry so they can discuss corrective action with the PM.

Analyzing soil samples follows the same general procedure as water samples. The only difference is what vials you need to use for analyzing QC. If running sodium bisulfate samples (NaHSO4), you need to analyze DCC/LCS in 5.0g of NaHSO4 with a stir bar (Imelda keeps a box of them at her workstation). Methanol requires that you add 100uL of methanol to the DCC/LCS/instrument blank. Reviewing QC and data follows the same procedure outlined in [EMAX 8260B/C](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/EMAX%E2%80%908260-(Rev.No.-10)-EMAX%E2%80%908260C-(Rev.No.-1)).

# Liquid/Sludge
Liquid/sludge samples are usually analyzed as 8260 5.0g/5.0mL soil, but depending on the appearance of the sample, we may analyze it as methanol first to make sure it’s clean. Ask the sample custodian to prepare the sample, or do it yourself if you know how. Make sure the scales were calibrated *before* preparing the sample(s).

If unsure, ask the supervisor for guidance. Sometimes the matrix classification changes if the sample looks different than expected.

# Product
Product samples are prepared and analyzed as methanol. Usually you need to ask the sample custodian to prepare the sample as product, or you can do it yourself if you know how. Make sure the scales were calibrated *before* preparing the sample(s).

When analyzing product, start at 50x (2.0uL sample, 100uL MeOH, 10mL or 15mL of water depending on the instrument). Do *not* run the product at 1x until you know it’s clean. Product samples tend to be extremely dirty and will likely contaminate the instrument if analyzed at full volume (me writing this during day 2 of rinsing the instrument after running 100uL of product because I forgot this smh).