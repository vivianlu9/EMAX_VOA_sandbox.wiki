## How does ICAL work?

For most ICALs, we spike standards into water at ten different concentrations (levels). The minimum amount of levels you need for an ICAL is five (six if you're using a quadratic curve), and you need *at least* one level before and after your midpoint. The level concentrations are the same for every instrument that runs the specific method. These concentrations are selected based on quarterly verification requirements as well as project-specific requirements at the time of running the calibration.

After we run the ICAL, we run an initial calibration verification (ICV) to confirm that the compound responses from the initial calibration are accurate. This is why it's important to test the standards before running the ICAL; this ensures that standards can be remade before calibration if needed. 

If a compound fails the ICV, that compound is considered "not evaluated" and the ICAL cannot be used to report any samples that require that compound until the verification passes.

## Setting up the ICAL method on the computer

### Regular methods (8260, 524.2, etc.)

When you finish testing the tune and have all the settings saved, save the current method using the month/day you're running the ICAL.

> **Ex:** Old method is `VO67G25` and ICAL is being run on 09/15; new method would be saved as `VO67I15`.

### 8260 supplementary methods (APP IX mostly)

Setting up APP IX is a bit different because APP IX is still analyzed under the current 8260 method, but it's *processed* using a different method. 

In other words, when you run APP IX ICAL, you don't change the method name to the current month/day when you collect the data points, but you DO save the actual calibration method in Environmental Data Analysis using the conventional method.

> **Ex:** You're running APP IX ICAL. The date is 10/12. 

Your 8260 ICAL was run under method `VO06J01`. Your previous APP IX method was named `VO06H16`. 

When setting up the ICAL sequence in MSTOP, the DataAcq method should be the same as your current 8260 ICAL (in this example it's `VO06J01`).

To set up the APP IX method in Data Analysis, load the previous APP IX method (VO06H16) and save THAT method as the current method (`VO06J12`).
> Do NOT use `VO06J01` to set up your APP IX method because that will copy the compound list from 8260, NOT APP IX.

[picture of correctly formatted APP IX ICAL sequence]

### SIM methods (8260SIM, 1,4-dioxane, 1,2,3-TCPSIM)

These methods are saved in the same way as normal methods, but there's one extra step. Because the SIM method is set to scan for very specific ions, using the regular SIM method would NOT visualize BFB because BFB is not the target ion being scanned for. You need to save a second method specifically set to Scan and use that *only* for evaluating BFB.

> **Ex:** Your SIM method is saved as `VOF5J06`. The Scan method you use to evaluate your tune check should be saved as `VOF5J06A`.

**Note:** Be careful when making changes to SIM ICALs. Normally, we save modifications to a method with `A` appended to the method name, but doing so for SIM would overwrite the Scan method for that ICAL. _Never_ save SIM ICALs with an `A` at the end.

## How to prepare levels

Generally, we'll grab the previous ICAL's run log and use that as a reference for the amount of standard to spike for each level. Be careful when referencing previous ICALs though, because:

a) the concentrations being used might differ, and 

b) sometimes ICAL levels are spiked at different concentrations than expected.

The run log should have either one or two columns with numbers written down in each line. These numbers are the amount of standard spiked (in μL) for each level. A / B columns mean there were two different amounts spiked depending on the standard concentration. A / B should be defined somewhere on the run log.

For all ICALs *except* 8260SIM we use SmartWater to prepare the levels because compound degradation is slower with this water vs. DI water (I assume because it's distilled vs. deionized). We don't use SmartWater for 8260SIM because m,p-xylenes recovery is negatively affected (apparently).

## When to prepare each level

I usually prepare levels in sets of two. For example, I prepare levels 3 and 4 when the second level is purging. You can also do it one at a time, but I prefer doing them in sets to minimize the amount of times I need to get up. Don't prepare all of the levels at once unless you're running the ICAL overnight because some compounds (vinyl acetate, 2,2-dichloropropane) degrade over time.

For some methods (524.2, APP IX, and 8260 sodium bisulfate) however, this is not possible because certain compounds (styrene, methyl/vinyl acetate, pentachloroethane) will degrade if prepared too early. For those methods, it's better to prepare each level as late as possible so it can be purged and analyzed immediately after preparation.

***

[**Preparing for ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Preparing-for-ICAL)

[**Processing ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Processing-ICAL)

[**Finalizing ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Finalizing-ICAL)