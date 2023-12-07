This is mostly the same on ChemStation and Agilent, with minor tweaks.

## Chemstation

1. Check the name of the tune file you're currently using.
2. Go to Tune
3. Load the tune file you're currently using and save under a different name (ex: save BFB3 as BFB1). 
* Personally, I try to stick to using BFB, BFB1 and BFB2 because having too many BFB files gets confusing and messy to track.
4. Reset to defaults
5. Select Maximum Sensitivity Autotune
* Do NOT retune using the original tune file _unless_ you're not going to use it anymore. If you retune using the original tune file, it _will_ get overwritten even if you don't save the new tune.
6. Save the tune when it finishes.
7. If needed, switch the method's tune file to the new tune and save.
* Sometimes we retune the instrument but we don't use the new tune because the new tune may cause the responses to be drastically different from the original tune.
8. Test the new tune to see if it works.

## Agilent
1. Go to Tune
2. Save the current BFB tune under a different name if you want to use it for other methods.
* Unlike with ChemStation, there's only one BFB tune file so retuning the instrument will always overwrite BFB.U
3. Select BFB Tune (BFB.U)
4. Save the tune when it finishes.
5. Test the new tune to see if it works.
