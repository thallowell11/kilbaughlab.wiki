This page details the processing of LabChart files to analyze hemodynamics and other metrics recorded during piglet procedures at CHOP. 

**I will be using Animal #2038 completed on 8/19/20 as an example for a full processing run on an individual animal.**

### Applications and Shared Drives
* [MATLAB](https://www.mathworks.com/products/matlab.html)
* [LabChart](https://www.adinstruments.com/support/software)
* [RescueNet Code Review](https://www.zoll.com/medical-products/data-management/rescue-net-fire-ems/code-review/code-review-files)
* [Berg Drive](https://github.com/thallowell11/kilbaughlab/wiki/LabChart-Processing#the-berg-drive)


## The Berg Drive

### Mapping the Berg Drive

If not already mapped to your CHOP computer, open `File Explorer` and right click `This PC`. Select `Map network drive` and a dialog box will appear requesting a drive and Folder. Map the Berg drive to `:Z` and enter the folder below:

`\\ressmb01.research.chop.edu`

Click `Browse` then the drop down. `Berg_Lab` will be the first option. Click this and click `Ok`.

You will now have access to the Berg Drive, the primary shared drive for data files and animal tracking in the Kilbaugh Lab

### Orienting to the Berg Drive

**Large Animal Experiments and Data**

This is the primary storage folder for all large animal cohort data, including: MATLAB processing files, REDCap export files, LabChart files, raw MRI images, all document scans for each animal, and any requisite information for each animal (necropsy photos, binder scans, etc.). The folder is organized by Type of Experiment, Cohort, and finally each animal has a folder for all relevant information.

Each type of study is listed below and contains all relevant cohorts within. 
* Angio Development
* Bypass
* Carbon Monoxide
* Cardiac Arrest
* DoD
* GlycoCheck
* Hydrocephalous

Within each cohort folder is an individual folder for each animal that was a part of that cohort. Nomenclature is important for the MATLAB code, so each animal folder is labeled `annum_date` where `annum` is the 3 or 4 digit animal ear tag and date is `YYMMDD`. Following a procedure, each animal folder will contain 2 LabChart files: `date_annum_pre.adicht` and `date_annum_exp.adicht`. These are saved directly into the Berg drive on the day of the experiment. If the animal received CPR, the folder will also contain a Zoll file: e.g. `20200819092545.FUL` which is also saved into the folder on the day of the procedure.

In summary, a newly completed animal folder will appear as follows:

**Folder name:** 2038_200819

Files:
* 200819_2038_pre.adicht
* 200819_2038_exp.adicht
* 200819_2038_scan.pdf
* 20200819092545.FUL

### Preparing Zoll File for Processing

For animals that undergo CPR, the CPR metrics must be processed in RescueNet in order to import the compression data into MATLAB.

Open RescueNet Code Review. Use `File > Open` and navigate to the Zoll file you are trying to process. **Note:** you cannot open the file directly from the Berg Drive. (I'm not sure why I know it's annoying).

Once the .FUL file has loaded into RescueNet, simply use `File > Export` and select the `CPR Performance Summary Data, XML (.xml)` option. This will prompt you to save the file as an xml. Ensure that the file is being saved in the correct animal folder and save as `annum_date_zoll.xml`. For our example, we will save as `200819_2038_zoll.xml`.

### REDCap Export

Before processing the actual animal file, it is crucial that the REDCap export file (located in `Large Animal Experiments and Data > _REDCap Export File` contains your animal information. Ideally, the REDCap will be completed during the procedure, however if more information is needed see [REDCap Data Entry](https://github.com/thallowell11/kilbaughlab/wiki/REDCap-Data-Entry) for details about completing a REDCap entry. 

To update a REDCap Data Export File (e.g. `KilbaughPigREDcap_DATA_2020-08-26_1323.csv`) see [REDCAP Data Export](https://github.com/thallowell11/kilbaughlab/wiki/REDCap-Data-Entry#redcap-data-export).

## LabChart Export

Each procedure is divided up into distinct sections. Every procedure has a baseline during which 5 minutes of uninterrupted data is collected. This will also coincide with the baseline optics measurement. The baseline is always the first 5 minutes of the `_exp` file. After that, it will depend on the procedure which other sections are exported. For a cardiac arrest procedure, there will end up being a baseline, asphyxia, cpr, and postrosc txt file for each animal.

The first step in analyzing hemodynamics data is to export the LabChart data from specific sections of data as a text file. Begin by selecting the `_exp` file from the animal folder and opening in LabChart.

Set the time mode to show time from start of the block.

![Picture2](https://user-images.githubusercontent.com/29443630/91605509-8eb9b200-e93e-11ea-8ed0-db5ce5bb25d2.png)

### Exporting the Baseline data

Adjust the view to `200:1` on the bottom right corner of the screen to view the full 5 minutes of baseline data. Click and grab a section of data to select it. For the baseline period, start around the 5 minute mark (it is better to be over 5 minutes than under) and drag back to the start of the file. Alternatively, you can click either the start or end point and use `Shift+Click` to select a region of data.

![image](https://user-images.githubusercontent.com/29443630/91606087-76966280-e93f-11ea-943a-6d636973b196.png)

**Export Data to Text File**

Export the data using `File > Export`. This will prompt you to save the file. Save as `date_annum_baseline`. Ensure that the file is being saved in the correct animal folder.

LabChart will then open a dialog box to adjust the export parameters. It will default to exporting the `Whole file` and only a specific number of channels. These must all be changed to ensure proper export. The downsample rate will change depending on the cohort, section, etc of what we are exporting. See __________ for downsampling rates.

![Picture3](https://user-images.githubusercontent.com/29443630/91606755-a98d2600-e940-11ea-829f-5f46698b3cb5.png)

### Exporting Asphyxia Data

This example uses a cardiac arrest animal, but the subsequent sections may vary depending on cohort.

To make it easier to view the whole asphyxial period, set the view to 500:1. The asphyxia period begins at the clamping of the endotracheal tube. This is easiest to observe on the ETCO2 waveform. Select the start of the asphyxia when the capnograph waveform shows a clamp. Asphyxia ends when ventricular fibrillation is induced. This can be seen best in the EKG waveform (loss of normal heart rhythm spikes.)

![Picture4](https://user-images.githubusercontent.com/29443630/91607281-a2b2e300-e941-11ea-8c50-6641995b9ffb.png)

**Export Data to Text File**

Similar to exporting the baseline, save the asphyxia `.txt.` as `date_annum_asphyxia.txt` in the correct animal folder. The export parameters will also remain the same.

### Exporting CPR Data

Begin by selecting the start of CPR. This is easily seen on the arterial waveform as the first compression will initiate the first arterial pulse. The end of CPR is signified by the achievement of ROSC or the end of compressions. Do your best to not include the shock (see on EKG) in the export.

![Picture5](https://user-images.githubusercontent.com/29443630/91607797-806d9500-e942-11ea-9404-db3dc2dd4851.png)

**Export Data to Text File**

Similar to exporting the baseline, save the cpr `.txt.` as `date_annum_cpr.txt` in the correct animal folder. The export parameters will also remain the same.

### Exporting Post-ROSC Data

Begin by selecting the start of ROSC using the arterial waveform. Identify the end of ROSC by when femoral lines are removed (and pressures are no longer being recorded. **Note: if animal does not achieve ROSC, no post-ROSC txt file will be exported.**

![Picture6](https://user-images.githubusercontent.com/29443630/91608549-c545fb80-e943-11ea-964f-3b206e5d657c.png)

**Export Data to Text File**

Similar to exporting the baseline, save the postrosc `.txt.` as `date_annum_postrosc.txt` in the correct animal folder. The export parameters will remain mostly the same, but downsample rate may change depending on the cohort!

** Sampling Rates**

Cohort | Start Date | End Date | Sampling Frequency | Downsample By
-- | -- | -- | -- | --
Morgan PiCASO F/R01 | Nov 2019 |   | 100 Hz | 10
Slovis ECPR | July   2018 | Mar 2020 | 5 Hz | 200
Kilbaugh CMX | Oct 2019 | Nov 2019 | 5 Hz | 200
Heye DMF | Jan 2019 | Oct 2019 | 5 Hz | 200
Hwang   Microbubbles | Mar   2019 | Sep   2019 | 5 Hz | 200
Morgan   LPS 10 kg | Apr   2018 | Sep 2018 | 100 Hz | 10
Marquez 21 vs 100 | Nov   2017 | Mar 2018 | 100 Hz | 10

After the Export, the animal folder should now contain:
* 200825_2038_exp.adicht
* 200825_2038_pre.adicht
* 200825_2038_scan.pdf
* 200825_2038_baseline.txt
* 200825_2038_asphyxia.txt
* 200825_2038_cpr.txt
* 200825_2038_postrosc.txt

## MATLAB Processing

Begin by opening MATLAB and change your folder to `> :Z > Large Animal Experiments and Data > _Processing Files`. Open `Data Processing.m`

By clicking `Run`, you will initiate the function. The program will then prompt you to answer a number of questions regarding the location of your file, type of experiment, cohort, animal number, etc. These inputs will change the folder directory and identify which components of a study will be included in the analysis. **Note:** this is why naming conventions are important when saving files in the Berg Drive.

![picture7](https://user-images.githubusercontent.com/29443630/91737881-b21e7000-eb7d-11ea-8483-28afbf9713e5.PNG)

You do have the option of moving files to your computer and running the processing locally, but will need to ensure that the folder paths match the Berg Drive exactly.

Once you have selected the animal you wish to process, `DataProcessing.m` will run on its own, outputting figures for different segments of the procedure, compiling REDCap data, creating a data structure, and adding the animal to the database. All of this should occur automatically. 

### Cleaning the Hemodynamics Data

Since we selected All Channels to be exported from LabChart, there are instances where specific data streams may not be included in the final analysis (e.g. if we do not have Periflux in, the values will still be exported and processed, but are not usable in the hemodynamics folder). Also, like any biomedical equipment, there can be lapses in data or drift may occur. As a result, we need to look through all the excel outputs from MATLAB (they should now populate in the animal folder) and remove any bad data.

Begin by opening `annum_hemodynamics.xlsx`