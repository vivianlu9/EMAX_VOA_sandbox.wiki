## When to do this?
Normally, you'd adjust integrations when processing ICAL because the ICAL is supposed to act as your baseline for identifying compounds. Over time, compound elution tends to shift and peak recovery can be affected as a result of instrument/component wear. Sometimes, this can cause peaks to split and as a result, the program only integrates a portion of a peak instead of the entire peak. 

For samples, you can manually integrate the peak but for QC we don't manually integrate the peaks because the QC is supposed to be a reference for how the compound recovery appears on the instrument that day. If the peak isn't integrating properly, then we need to troubleshoot - in theory anyway. **This is only meant to be used for ICAL/QC. If it's a sample, just manually integrate the peak (it's way easier).**

There are two ways to adjust compound integrations:
1. Adjusting retention time windows
2. Adjusting integration parameters

### Retention time windows
Sometimes compounds aren't integrating properly because the retention time window is either cutting off the peak or the compound is being misidentified as an adjacent peak (common with isomers). Adjusting the retention time window so it focuses on a specific peak within the time frame solves the issue with some caveats.

> Adjusting this **will** change the update time for your ICAL method. Back up your ICAL before you do this (if using for QC).
1. Go to `InitCal > Edit Compounds > [compound name]`.
2. Under "Extract signals from" adjust the retention time as needed. Save and close, but do **NOT** save method.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/600ce966-cdfa-46d7-be24-affe2699d8cd)

3. Requant the affected data to check whether the integration is correct now. Repeat as needed until the integration is correct.
> The update time will change after you do this. This is normal. Don't worry about that for now.
4. Reload the method (**DO NOT SAVE UNLESS YOU'RE DOING ICAL**). The retention time window and the update time will reset.
5. Requant the affected data to return to the original update time (not actually sure you need this step tbh, but I do it anyway to be safe).
6. Repeat steps 1 and 2. Do NOT repeat step 3.
7. Go to `Tools > DOLIST > Summary Quant w/ Calc` and select the affected data (do this the same way you print out raw data). Click OK.
> This will recalculate the data using the updated retention time window *without* changing the update time. If you requant this file later though, it'll revert to the original result.
8. Reload the method (**DO NOT SAVE**).

### Integration Parameters
This technique works better when the retention time window is correct, but the peak itself is splitting or not integrating completely. It also has its caveats, but it tends to be a lot easier to experiment with than the previous method.

> Adjusting the integration parameters won't change the update time for your ICAL method, but if multiple compounds share the same parameter file, the integration for those compounds will also be affected. This is why it's important to try not to reuse the same integration parameters for multiple compounds.

1. Go to `InitCal > Edit Compounds > [compound name]`. Switch to Page 3.
2. Check if there are any integration parameter files listed (see image). Write down (or memorize) the file name next to "Tgt" and close the window.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/4fac328c-94d4-4bd4-9905-d1cbd355aad3)

> If there aren't any, you'll need to do a mix of this and steps from the previous technique.

3. Go to `Int > Integration Parameters`.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/c98d8060-307f-45f4-8ebb-106e2cd4c3fd)

4. This is the integration parameter settings for the current parameter file. This file should be RTE.P for all instruments. **Do not touch this file.** Go to `Load > [int param name you wrote down before]`

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/e5ffd8cd-0e5b-4db0-9c9f-042a28dbbc5b)

5. *Write down* the Start/Stop threshold values, then you can fiddle with the settings in the red box. Usually I start by toggling `Smoothing` because that tends to do...something most of the time. If the peak is splitting or not picking up the correct peak, you can try fiddling with the Start/Stop thresholds to see if it helps. You need to requant the data for the integrations to update.

![image](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/f24488c2-3ae6-4cc5-aca6-c92e3ce3264f)


