# Your ICAL is finished running, now what?
As soon as your ICAL levels are finished running, you can start processing. You want to process the ICAL as soon as possible so you can check whether any levels or the ICV need to be rerun. You don't have to finalize the ICAL just yet; you just want to check it to make sure the calibration curve doesn't have any outliers so you can redo those levels. We are allowed to rerun *one* level within 24 hours (not sure if it's 24 hours from the first tune check or the first ICAL level). We're also allowed to delete *one* level if there is a specific reason for needing to do so (bad spike usually).

Note: I might use responses and levels interchangeably in this page. They mean the same thing. Also make sure to save often so you don't lose progress.

# Processing ICAL
[ChemStation](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/Processing-ICAL/#chemstation)

[Agilent](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/Processing-ICAL/#agilent)

***

## ChemStation
1. Pull up the sequence for your ICAL. Recalculate all levels (`Quant > Calculate/Generate Report`).
2. Check the integration for all compounds in all levels to see if the integrations need to be adjusted. Adjust as needed.
> [**How to fix integrations**](https://github.com/vivianlu9/EMAX_VOA/wiki/Compound-Integrations)
3. Go to `InitCal > Global Update > Set Curve Fit Type > Average Response Factors`.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/07f482cf-9667-4619-8a4d-55c657eaf07e)

4. Go to `InitCal > Clear All Calibration Responses`. Click Yes.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/a8f68062-89d8-4b01-bdc0-8be9f1aa1386)

5. Load the data file for the ICAL level. We usually go from lowest > highest, but technically you can do these in any order (lowest > highest is less jumping around though).

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/1c9553ba-a702-4734-8ed8-eb8974b2a174)

6. Go to `InitCal > Update Levels`.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/4a182b80-c8a7-4545-89b6-9d77cc00dccf)

7. Select `Recalibrate`, set the calibration level ID to the ICAL level (in this example it's 0.3), and select `Replace` in the dropdown under `Responses`. **Repeat this process for all levels.**

> The dropdown under `Retention Times` should be set to `No Update` and the box next to `Replace Qualifier Ion Relative Responses` should be unchecked.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/2cf3edbe-2485-46d5-9948-7aac089051c6)

8. Reload to the midpoint level.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/56874666-c165-4f12-ae22-8aa104b26095)

9. Update the retention times, qualifier ions, reference spectra, and continuing ISTD responses.

> Make sure you select your ICAL midpoint level ID when replacing the retention times and qualifier ions. In my experience, you need to update the qualifier ions multiple times because for some reason some compounds don't always update the first or second time.

![New Project](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/2bfd53b0-d459-4177-b270-8b5555f99179)

10. Go to `InitCal > Edit Compounds` and delete responses from each compound if needed to improve the calibration curve. If none of the curve fit types are passing, troubleshoot and rerun ICAL if needed.

> You want the %RSD to be **15% or lower** when using `average response factors` as the curve fit type. You need a minimum of *five* points for the curve and at least one point needs to be *before* and *after* the midpoint.

![avg window](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/e06ec23e-17ac-4656-b8af-76f9aea0a57f)

> If you can't get the curve to pass no matter what you delete, you can use a `Linear Regression` curve with `Inverse of conc` weight if the CCF is **0.995 or higher**. It follows the same point rules as average response factors.

![linear window](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/70bbc002-078e-4df9-9e74-39722dfc6d65)

> If a linear curve is failing, then you can use a `Quadratic Regression` curve with `Inverse of conc` weight if the CCF^2 is **0.990** or higher. You need a minimum of *six* points to use a quadratic curve, with at least one point *before* and *after* the midpoint.

![quadratic window](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/ee99fe08-4b4e-4ec9-b206-d0748455f559)

11. Go back to each level and check that the qualifier ions are passing for each compound. If a qualifier ion is failing (it'll have a `#` sign next to it), delete that level from the ICAL *unless* it's LOQ. If it is, ask Diem to check if she can fix it. 

12. Check compound recoveries for each level to see if they're within 70-130 (*for 8260C*). To check, go to `ConCal > Edit Continuing Calibration Criteria` and set the `Calibration Level ID` to the level you're currently checking. 

![cal lvl id](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/f4f99625-75f9-4acc-950f-90e542ee4836)

After that, go to `ConCal > Evaluate Data File as Continuing Cal to Screen` to check recoveries. *If possible*, delete any compound responses that fail 70-130.

13. Check the percent recoveries for the highest ICAL levels **for each compound**. They should be within 80-120%. Low recoveries are indicative of peak saturation (flat peaks) and should be removed from the ICAL.

> Examples of saturated peaks and low recoveries (at 100ppb). These levels should be deleted from the ICAL.

![peaks](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/18dfea25-32e3-4ff0-9b1b-44aac0e34755)

> The highlighted values should be within 80-120 because they are the *highest* ICAL levels for those compounds. These levels *need* to have 80-120 recovery, regardless of whether it's 8260B or 8260C.

![per](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/63cb57f0-5340-4ab6-ba96-920590562450)

13. When finished with checking all levels, recalculate and evaluate the ICV to see if it needs to be rerun. The recovery needs to be within 80-120% for the ICV to be considered valid for a compound. If a compound fails, rerun the ICV or delete the compound from the ICAL.

14. Print out the response factors sheet by going to `InitCal > Response Factors to Printer`. The update time at the top of the sheet should match the update time you see when you recalculate each ICAL level. See [Troubleshooting](https://github.com/vivianlu9/EMAX_VOA_sandbox/wiki/Troubleshooting#chemstation) if it's not matching. 

15. Generate the `List Compounds` file to screen (printing it out now is optional, but I don't usually print it until the ICAL is finalized).

## Agilent
1. Pull up the sequence for your ICAL. Recalculate all levels (`Quantitation > Calculate/Generate Report`). 
> Alternatively, click this icon ![calc](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/4039b27a-c5de-4e32-ba6c-f2792db2eabf) to calculate to screen. 
2. Check the integration for all compounds in all levels to see if the integrations need to be adjusted. Adjust as needed.
> [**How to fix integrations**](https://github.com/vivianlu9/EMAX_VOA/wiki/Compound-Integrations)
3. Go to `Initial Calibration > Global Update > Set Curve Fit Type > Average Response Factors`.
4. Go to `Initial Calibration > Clear All Calibration Responses`. Click Yes.
5. Load the data file for the ICAL level. 
6. Go to `Initial Calibration > Update Levels`.
7. Select `Recalibrate`, set the calibration level ID to the ICAL level, and check `Replace`. **Repeat this process for all levels.**
> When you reach the midpoint level, also check `Update Retention Time` and `Replace Qualifier Ion Relative Responses`. Like with ChemStation, it might take a few tries for the qualifier ions to update properly.

![updatelvls](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/6e488984-7be6-4b4b-aee8-65220f7e446a)

8. Update the reference spectra and continuing ISTD responses.
9. Go to `Initial Calibration > Edit Compounds` and delete responses from each compound if needed to improve the calibration curve. If none of the curve fit types are passing, troubleshoot and rerun ICAL if needed. 
> Unlike with ChemStation, the software DOES NOT save your progress after each compound; it only saves when you click OK. Make sure you save often or else you'll have to restart from the last save point.

![cmpd3](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/155de2d9-5269-4205-b508-69753aa9c3b1)


10. Go back to each level and check that the qualifier ions are passing for each compound. If a qualifier ion is failing (it'll have a `#` sign next to it), delete that level from the ICAL *unless* it's LOQ. If it is, ask Diem to check if she can fix it. 
11. Check compound recoveries for each level to see if they're within 70-130 (*for 8260C*). To check, go to `ConCal > Edit Continuing Calibration Criteria` and set the `Calibration Level ID` to the level you're currently checking. 

After that, go to `ConCal > Evaluate Data File as Continuing Cal to Screen` to check recoveries. *If possible*, delete any compound responses that fail 70-130.

12. Check the percent recoveries for the highest ICAL levels **for each compound**. They should be within 80-120%. Low recoveries are indicative of peak saturation (flat peaks) and should be removed from the ICAL.

13. When finished with checking all levels, recalculate and evaluate the ICV to see if it needs to be rerun. The recovery needs to be within 80-120% for the ICV to be considered valid for a compound. If a compound fails, rerun the ICV or delete the compound from the ICAL.

14. Print out the response factors sheet by going to `InitCal > Response Factors to Printer`. The update time at the top of the sheet should match the update time you see when you recalculate each ICAL level.

15. Generate the `List Compounds` file to screen.

***

[**Preparing for ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Preparing-for-ICAL)

[**Running ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Running-ICAL)

[**Finalizing ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Finalizing-ICAL)