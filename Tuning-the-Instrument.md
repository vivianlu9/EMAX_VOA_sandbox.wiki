# Chemstation

1. Check the name of the tune file you're currently using. Go to `Instrument Control` and click on the box labeled `MS`. You can select either of the highlighted options.

![instrument control](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/12f702a7-1bf0-45a0-9517-e84d49dba452)

<details><summary>Selecting `Edit MS SIM/Scan` pulls up the following screen. The tune file name is highlighted.</summary>

![tune file](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/1c64aab8-365e-4e53-b4ed-e8c5267b1467)</details>

<details><summary>Selecting `Select MS Tune File` pulls up the following screen. The file name shown is the current tune file being used.</summary>

![bfb screen](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/19e16543-9d23-40d5-9b24-bdaf4dbb89a5)</details>

2. Go to `Instrument Control` > `Tune`.
3. Load the tune file you're currently using and save under a different name (ex: save `BFB3` as `BFB1`). 
> Personally, I try to stick to using `BFB`, `BFB1` and `BFB2` because having too many BFB files gets confusing and messy to track.
4. Go to `File` > `Reset to defaults`.
5. Go to `Tune` > `Maximum Sensitivity Autotune`.
> Do NOT retune using the original tune file *unless* you're not going to use it anymore. If you retune using the original tune file, it *will* get overwritten even if you don't save the new tune.
6. Save the tune when it finishes. Keep the BFB printout for the tune.
7. If needed, switch the method's tune file to the new tune and save the method.
> Sometimes we retune the instrument but we don't use the new tune because the new tune may cause the responses to be drastically different from the original tune.
8. Test the new tune to see if it works. If it works, put the BFB printout in the instrument's tune folder.

# Agilent
1. From `Instrument Control`, go to `View` > `Tune and Vacuum Control`.
2. Save the current BFB tune under a different name if you want to use it for other methods.
> Unlike with ChemStation, there's only one BFB tune file so retuning the instrument will always overwrite `BFB.U`.
3. Select `BFB Tune (BFB.U)`.
4. Save the tune when it finishes. Keep the sheet that printed after retuning.
5. Test the new tune to see if it works. If it works, put the BFB printout in the instrument's tune folder.
