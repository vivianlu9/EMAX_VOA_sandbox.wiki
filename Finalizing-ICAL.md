# Creating ICAL folder in directory
1. Copy `RR` files and `LIST.TXT` (can be found under the Method folder on your instrument; usually under `C:\HPCHEM\1\METHODS`).
> Make sure you also generated a `RR` file for the BFB tune.

> Only copy the `RR` files you need. Extra `RR` files will cause `VOF5F8` to fail.
2. Create new folder in the ICAL directory (`R:\CAL\8260\[YEAR]\[ICAL NAME]`).

# Preparing ICAL files for finalizing
3. Move `RR` files and `LIST.TXT` to ICAL folder.
> Important to copy the `LIST.TXT` file or else `VOF5F8` will fail.
4. Copy `[ICAL NAME].ICL` from the previous ICAL and rename it to the current ICAL.

> The file directory should look something like this:

![ical(1)](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/80ef1723-0626-4a03-890a-468e2c13dc78)

## Editing .ICL file
The `.ICL` file tells the program the amount of levels, concentrations, and special multipliers for the compounds in the ICAL. 

We generally assume the ICAL was run the same way every time, but if you ran the ICAL differently, you need to adjust the values in this file to reflect the differences in your ICAL.

> **Ex:** Instead of running ten levels, you're only reporting nine because one level was bad so you removed it. You have to go into the `.ICL` file and delete the corresponding level from the line specifying the concentrations and specify that the ICAL only has nine levels vs. ten.

The layout of the `.ICL` file is as follows:

**Line 1:** ICAL file name (this should be changed to match the ICAL, but nothing happens if you don't).

![icl file method](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/5d1cd2b5-4c6a-4074-bcf5-32500474e53a)

**Line 2:** Specifies the expected values for the ICAL (this is what you would adjust if the actual values ≠ expected values).
<details><summary>Amount of levels in ICAL</summary>

![icl file lvl](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/8e7c47e1-3a4f-48d8-b12d-9d79eea6a124)</details>

<details><summary>Amount of compounds in list</summary>

![icl file cmpds](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/2b1e926a-e60a-4c56-aa2f-af60b9cf09e6)</details>

<details><summary>Special multipliers *</summary>

![icl file sp1](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/cf745e7b-9693-444a-aae1-caa134953761)</details> 

<details><summary>Special multipliers**</summary>

> *Special multipliers ** is always 0, not really sure what it refers to tbh*

![icl file sp 2](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/c1db3dd4-ec99-4807-9f53-d1a83aba646f)</details>

<details><summary>Concentration units</summary>

![icl file units](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/d9e3598b-423f-4f59-a887-4b4dabc98813)</details>

**Line 3:** Concentrations of each level in ICAL.
> This is what you delete/adjust if you end up not reporting a specific level.

![icl file lvl conc](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/cb64f4af-0d83-4a9e-a9f5-db41b3237c98)

**Line 4-onwards:** [compound number], [multiplier], ["compound name" (as spelled *exactly* in the List Compounds)].
> You don't usually need to touch this; it's very rarely that this section gets adjustments.

![icl file line 4](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/f111276d-37ea-40cf-b494-b276f93ea632)

# Generating .ICL form
5. Copy `levels.xslx` from previous ICAL (or open a new spreadsheet in Excel).
6. Label columns corresponding to levels where you deleted compounds.
7. In each column, type out the compound numbers that were deleted from the ICAL, then _SAVE_.
> Completed `levels.xslx`. The top row denotes the level number. The values below are the compound numbers being deleted from the ICAL.

![levels xslx](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/39ca4ce8-9e29-4fc0-9640-9cb0ce5e19cf)

8. Run `GCMSICL2`.
> Follow prompts. When it asks you which compounds you're deleting from a specific level, copy the corresponding column from the Excel sheet. Copy the cells EXACTLY (*if you copy any extra cells the program will automatically skip to the end*), right-click on the header in Command Prompt, then go to `Edit > Paste`

![copy(1)](https://github.com/vivianlu9/EMAX_VOA_sandbox/assets/153040655/ce14e169-745b-4166-8def-63d2cb9d5096)

9. Open the `[RR].ICL` file that was generated.
* You may need to change the name of the `.ICL` file to match the midpoint if you have an uneven amount of levels in your ICAL. If you do, also make sure to change the IC file name in the header of the `.ICL` file.
* If your ICAL levels were run out of order (ex: you reran a level at the end) then the beginning/end times at the header may also be incorrect. Make sure you adjust the times if needed. The beginning/end times are the times the first/last ICAL levels were ANALYZED, regardless of what order they are in the actual ICAL.
10. Check the `%RSD` and `AV_RRF` values to make sure they match the values generated in ChemStation.
* If the values don't match, that most likely means the responses inputted in the ICAL ≠ the responses generated in the RR files. Usually that occurs because you inputted the responses BEFORE you requanted the levels. Make sure you requant the levels before replacing the responses to reduce the likelihood of this happening.
* Go through the entire list before you go back to make adjustments. If only one or two compounds have incorrect values, I usually manually adjust those instead of clearing/replacing all of the responses.
* To manually adjust responses, I go to the specific compound entry on ChemStation, go to the responses page, then write down the responses for each level. Then I'll manually check the responses for that compound in each level to make sure the values are matching. If they don't match, I write down the new value next to the old one and replace them at the end. I only do this if it's maybe one or two mismatches out of the entire list. If more than three-four don't match, I'll clear the responses and redo everything.

# Generating .CCL form(s)
11. Run `GCMSCCL3`.
* Follow prompts as needed. Make sure to input ALL ICV files, if applicable. Any compounds that aren't being evaluated NEED to be deleted from the data before generating the `RR` file. 
* If you ran a second ICV to verify a specific compound(s), you need to delete ALL compounds from the analysis EXCEPT for the one(s) you're verifying.

## Generating .PER form
12. Run `DEMO2F`.
* This command throws an error message. This is normal.
13. Run `ICLRECN`.
* This generates a sheet calculating the percent recovery of all analytes in the ICAL. The percent recovery for ALL responses in the ICAL need to be 70-130 for a compound to qualify for 8260C. 
* It is possible for an ICAL to be invalid for 8260C for specific compounds only. Be careful when checking the target list for folders requiring 8260C if you know your ICAL isn't valid for every compound.
* Some compounds (ex: 1,4-dioxane, tert-butyl alcohol) don't calculate correctly when you generate the report. The percent recoveries also don't calculate correctly if the compound has a linear or quadratic curve. You need to manually calculate the recoveries in those situations.

# Generating ICALMAX form 
> ONLY for quadratic curves
14. Run `ICALMAX`. Follow prompts.
* The program is VERY specific when asking for the path. You NEED to add the \ at the end when specifying the path.
> Ex: `R:\CAL\8260\[YEAR]\[ICAL NAME]` will NOT work because you need the `\` at the end. The correct way to type it is `R:\CAL\8260\[YEAR]\[ICAL NAME]\`

# Generating F5.txt
15. Run `VOF5F8`.
* This will generate `Form 5` for your ICAL, which shows the BFB injection time, tune values, and the samples you ran using that BFB (aka your ICAL).
* The last line of `Form 5` will always copy the last ICAL level you ran.
> Ex: your last ICAL level was `VSTD100`, so the line for your ICV will also say `VSTD100`. 
* You need to manually adjust the value to match the concentration of the last run on the form. 
> If the ICV says `VSTD100`, you need to edit it to say `VSTD10`.

# Printing forms
16. Run `VSET`, set orientation to `P`, then set lines to `110-128`.
* Dependent on how many compounds are in your list and how many linear/quadratic compounds you have.
17. Run `VPRINT R*.ICL`
* Specifying the letter before `.ICL` will print only the midpoint `.ICL` file instead of both `.ICL` files.
* Try to get this to print on one sheet if possible. You may need to delete empty lines to squeeze everything down to one page.
18. Run `VPRINT *.CCL`.
19. Run `VPRINT *.PER`.
20. Run `VPRINT *.MAX` (if applicable).
* `.MAX` should be printed horizontally (set orientation to `L`, set lines to `70`). 
* Printing it vertically causes the lines to get cut off.

***

[**Preparing for ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Preparing-for-ICAL)

[**Running ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Running-ICAL)

[**Processing ICAL**](https://github.com/vivianlu9/EMAX_VOA/wiki/Processing-ICAL)