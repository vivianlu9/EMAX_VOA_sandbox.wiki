## Your ICAL is finished running, now what?
As soon as your ICAL levels are finished running, you can start processing. If you're really good at processing ICALs, you can even finish before the ICV runs. You want to process the ICAL as soon as possible so you can check whether any levels or the ICV need to be rerun. You don't have to finalize the ICAL just yet; you just want to check it to make sure the calibration curve doesn't have any outliers so you can redo those levels. We are allowed to rerun *one* level within 24 hours (not sure if it's 24 hours from the first tune check or the first ICAL level). We're also allowed to delete *one* level if there is a specific reason for needing to do so (bad spike usually).

## ChemStation vs. Agilent
Processing ICALs on ChemStation and Agilent is largely the same; the only differences are in what causes the update time to change and saving progress when editing compounds. If you know how to process an ICAL in ChemStation, it's not much of a jump going to Agilent.

### ChemStation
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

> You want the %RSD to be under 15% when using `average response factors` as the curve fit type. You need a minimum of *five* points for the curve and at least one point needs to be *before* and *after* the midpoint.

![avg window](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/e06ec23e-17ac-4656-b8af-76f9aea0a57f)

> If you can't get the curve to pass no matter what you delete, you can use a `Linear Regression` curve with `Inverse of conc` weight if the CCF is **0.995 or higher**. It follows the same point rules as average response factors.

![linear window](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/70bbc002-078e-4df9-9e74-39722dfc6d65)

> If a linear curve is failing, then you can use a `Quadratic Regression` curve with `Inverse of conc` weight if the CCF^2 is **0.990** or higher. You need a minimum of *six* points to use a quadratic curve, with at least one point *before* and *after* the midpoint.

![quadratic window](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/ee99fe08-4b4e-4ec9-b206-d0748455f559)

11. Go back to each level and check that the qualifier ions are passing for each compound. If a qualifier ion is failing (it'll have a # sign next to it), delete that level from the ICAL *unless* it's LOQ. If it is, ask Diem to check if she can fix it.