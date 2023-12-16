# Overview
524.2 is a modified 8260 method specifically for analyzing drinking water. It shares a lot of commonalities with 8260, but the QC requirements are slightly different and in some ways stricter than 8260. When it comes to running 524.2, it's prepared in largely the same way as 8260 but the IS/SS used is different. The desorb time and amount of BFB spiked in the tune check are also different. The biggest difference is in how the QC is evaluated. Unlike with 8260, the area recovery relative to the ICAL actually matters so you have to manually check that as well.

There is a separate SOP specifically for 524.2, so make sure you read that before starting this analysis. You also need to run IDOC (4 LCS) for 524.2 because it's a new method.

# Running 524.2 QC
You need to use **HCl water** to prepare the QC and ICAL for 524.2. We keep boxes of HCl vials in the lab (the same vials Ethan uses for preparing trip blanks). Either grab one of those boxes or take some vials from the box on top of my workstation. The box has a sticker on top with the lot number for the HCl; you need that information when filling out the run log later.

## Before starting
For 524.2, we spike ***0.5uL of BFB*** into 25mL of water instead of 1.0uL like with 8260. 

We also set the desorb time on the concentrator and the autosampler to ***4 minutes*** instead of 2. It's more important to set the concentrator desorb time than the autosampler, but set both for consistency. 

Also make sure to change the DataAcq method in the sequence before starting (*don't run this under the 8260 method*).

> I don't use HCl water for the BFB because I don't think it makes a difference in the results and I never found anything specifically saying you had to in the SOP, but you can use HCl water if you want.

## Standards
The standards for 524.2 are the same as the 8260 standards except for the IS/SS. We keep the IS/SS standards for 524.2 in a separate box on the third shelf in the standards freezer (it's in the same box as the 624 standards).

I only prepare 2.0mL at a time because it's not used frequently and the IS/SS tends to perform worse the older it is, so only prepare it if you need it immediately. 

To prepare IS/SS (50ppm):

| Std | Conc (ppm) | Amt (uL) |
| :---: | :---: | :---: |
| fluorobenzene mix | 2000 | 50 |
| 524.2 surr std mix | 2000 | 50 |

The standard amounts spiked for 524.2 the same as 8260. To spike QC (assuming usual concentrations):

| Std | Conc (ppm) | Amt (uL) |
| :---: | :---: | :---: |
| IS/SS (524.2) | 50 | 5.0 |
| 8260 (1°, 2°) | 50/1250 | 5.0 |
| KET-AA (1°, 2°) | 250 | 5.0 |
| GAS (1°, 2°) | 250 | 1.0 |
| CS2 (1°, 2°) | 250 | 1.0 |

> The compound list for 524.2 is a lot shorter than 8260 (73 compounds) so you don't need to spike any other standards when running this method. This includes 4 ADD, FREON, FREON114, and TAA-224.

## Prepping QC
I try not to prepare the QC too early if ***styrene*** is a target analyte because styrene degrades in HCl so the recovery will be extremely low if it sits for too long. When preparing ICAL levels, I only prepare one level at a time and try to time it to be as close to purging as possible. Check the ICAL as you go to make sure styrene recoveries don't throw off the calibration curve.

Sometimes, folders also require a **MRL** (Minimum Reporting Limit Verification). This is only required when *trihalomethanes* (THMs) are target analytes but I tend to run them even if they're not because it basically acts as a rinse after the L/C anyway.

THM compounds are:
* chloroform
* bromodichloromethane
* dibromochloromethane
* bromoform

> Highlighted compounds are THMs

![524 2_20231214_093143(2)](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/98236e1e-2299-4fc7-99bc-36ece23294e4)

MRL should be spiked at the reporting limit (aka LOQ) for the folder. Usually this will be either 0.5ppb (regular folders) or 1.0ppb (purple folders). We don't care about the recoveries of any other analytes in MRL, which is why I run it after the L/C in lieu of a rinse.

Usually the folders don't ask for a closing DCC, but I run the closing anyway because I've had projects where they don't usually ask for it but then suddenly they do so it's less hassle in the long run to analyze a closing DCC.

> A typical 524.2 sequence. The highlighted section is how I arrange the QC sequence each day.

![524 sequence](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/13578392-2576-4b44-b35e-b5dac2824adc)

# Evaluating Data
The main thing to remember is that most projects requiring 524.2 have seemingly lax requirements since the recoveries only need to be within 70-130. However, this 70-130 is a *hard* requirement. We can't just say "oh, there were no hits so it's ok that this compound recovery was high". The QC HAS to pass 70-130 for all target analytes to be considered valid. Some projects will have DoD requirements (Na Alii specifically comes to mind) so check the folder when you get it to be sure.

Additionally, the area recovery for the IS and SS MUST be within 50% of the area recoveries from the ICAL midpoint, OR within 30% of the area recoveries from the DCC. It doesn't matter that the surrogate recovery is passing in the QA report; you need to check the area recoveries as well to make sure they're passing (yes this has happened to me before and it's really bad if you miss this).

>Check the highlighted values for all QC/samples.

![524 2 surr](https://github.com/vivianlu9/EMAX_VOA/assets/153040655/6d72dfe1-b2c5-4ab8-9c7d-0b7bd0987595)

When a folder requires MRL, the percent recoveries for THMs should be within 50% of the expected value. In my experience, bromoform specifically tends to have extremely low recovery when spiking MRL, so keep an eye on that compound.

Other than these things, data evaluation is the same as 8260. You still put the report together the same way except for the MRL (if needed). If you need to report the MRL, make sure you change the calibration level ID to the spike amount and print the same report as you do for DCC (calculated concentration, relative response factor, summary) then attach it behind the DCC.

# Quarterly MDL Verification
As with all methods, we have to run MDL every quarter to verify LOD/LOQ recoveries. Unlike with 8260, a lot of the analytes have LOQ at 0.5ppb (except for 1,2-dibromo-3-chloropropane). The LOD/LOQ values for 524.2 tend to be lower than that of 8260, so don't assume they're all the same. LOQ recoveries for all compounds should be within 70-130.