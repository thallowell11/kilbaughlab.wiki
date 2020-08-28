This page details the processing of LabChart files to analyze hemodynamics and other metrics recorded during piglet procedures at CHOP. 

**I will be using Animal #2038 completed on 8/19/20 as an example for a full processing run on an individual animal.**

### Applications and Shared Drives
* [MATLAB](https://www.mathworks.com/products/matlab.html)
* [LabChart](https://www.adinstruments.com/support/software)
* [RescueNet Code Review](https://www.zoll.com/medical-products/data-management/rescue-net-fire-ems/code-review/code-review-files)
* [Berg Drive](https://github.com/thallowell11/kilbaughlab/wiki/LabChart-Processing#the-berg-drive)


## The Berg Drive

### Mapping the Berg Drive

If not already mapped to your CHOP computer, open `File Explorer` and right click `This PC`. Select `Map network drive` and a dialog box will appear requesting a Folder. Enter the folder below:

`\\ressmb01.research.chop.edu`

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

## LabChart Processing

Each procedure is divided up into distinct sections. Every procedure has a baseline during which 5 minutes of uninterrupted data is collected. This will also coincide with the baseline optics measurement. The baseline is always the first 5 minutes of the `_exp` file. After that, it will depend on the procedure which other sections are exported. For a cardiac arrest procedure, there will end up being a baseline, asphyxia, cpr, and postrosc txt file for each animal.

The first step in analyzing hemodynamics data is to export the LabChart data from specific sections of data as a text file. Begin by selecting the `_exp` file from the animal folder and opening in LabChart.

![Picture1](https://user-images.githubusercontent.com/29443630/91605318-426e7200-e93e-11ea-9a4b-67c6118e7b84.png)

Set time mode to show time from start of the block.

![Picture2](https://user-images.githubusercontent.com/29443630/91605509-8eb9b200-e93e-11ea-8ed0-db5ce5bb25d2.png)

Adjust the view to `500:1` on the bottom right corner of the screen to view the full 5 minutes of baseline data. Click and grab a section of data to select it. For the baseline period, start around the 5 minute mark (it is better to be over 5 minutes than under) and drag back to the start of the file. Alternatively, you can click either the start or end point and use `Shift+Click` to select a region of data.

![image](https://user-images.githubusercontent.com/29443630/91606087-76966280-e93f-11ea-943a-6d636973b196.png)

