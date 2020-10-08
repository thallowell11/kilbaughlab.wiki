ACMU MATLAB DataProcessing
==========================

-   **Code Directory:
    \"Z:\\PigletData\\PigLabData\\LargeAnimalCohorts\\\_src\"**

-   **Functions Directory:
    \"Z:\\PigletData\\PigLabData\\LargeAnimalCohorts\\\_src\\Functions\"**

-   **RedCap Directory: 
    \"Z:\\PigletData\\PigLabData\\LargeAnimalCohorts\\\_reports\"**

-   **Main Processing Script: \"DataProcessing.m\"**

-   **Multi-Subject Processing Script: \"MultiDataProcessing.m\" → calls
    \"DataProcessingFunction.m\"**

Code Outline for ARCUS_DataProcessing.m
---------------------------------------

1.  Select main project directory to work from (ExperimentType)

2.  Pull in RedCap Data for later use

3.  Select the Cohort Folder

    1.  Cohort Directory used later for files such as microdialysis

4.  Select \"raw\", \"interim\" or \"endpoints\" data processing

    1.  Currently only raw processing (2020-09-13)

    2.  If raw, default to *interimFlag = 0, endpointsFlag = 0;*

5.  (if \*raw\* or \*interim\*)

    1.  Select Animal

    2.  Locate LabChart text files associated with this animal

        1.  delimit by \'\_\' and require 3 parts
            (YYMMDD_ANUM_period.txt)

    3.  Check if files found, ERROR if not.

    4.  Detect animal number and date from LabChart text files

    5.  Detect if animal achieved ROSC from period names. (search for
        \'rosc\')

6.  Check for pre-existing MATLAB data
    structure: *dir(\'\*data\*.mat\');*

    1.  Preserve directory meta data entered by user above 

    2.  Load previous MATLAB data structure

    3.  Transfer directory meta data to data structire

    4.  Check for presence of \"Optics_Guide\" column in the hemo file.
        Older processing scripts did not write this to the hemo file or
        data structure and will need to be updated.

        1.  If not present, run *UpdateRawData()* to add optics LabChart
            data.

7.  Check to see if \"\_hemodynamics\*.xlsx\" file exists for
    review: *dir(\'\*hemo\*.xlsx\')*.

    1.  If both previous MATLAB structure and hemodynamics files found,
        loop through hemo files in directory:

        1.  Ask user if LabChart data should be re-loaded. This will
            wipe out data quality reviews on the hemo file, but the old
            file will be archived before being overwritten.

        2.  If LabChart data does not need to be re-loaded, check if
            \"\_raw\" still exists in the filename.

            1.  If \"\_raw\" does NOT appear in the filename, ask user
                if data quality review has been completed.

                1.  If data quality review is complete:

                    1.  Set *interimFlag = 1*. This enables saving to
                        the interim folder.

                    2.  Catalogue \"bad data\" periods in the hemo
                        files.

                    3.  Apply these bad data filters back to the raw
                        (*animal.period.raw*), and epoch data
                        (*animal.output*)

    2.  If \"\_hemodynamics\*.xlsx\" does not exist but the MATLAB data
        structure does, ask user if LabChart .txt. files needs to be
        reloaded.

8.  If a previous MATLAB file does not exists, or LabChart data needs to
    be re-loaded, run LabChart data processing.

    1.  Different processing functions are used depending on the period.

        1.  If the period includes CPR, use *ARCUS_CprCalcs()*. This
            specifically reads in zoll data.

        2.  If the period includes ecmo, pby (post-bypass) or \'rosc\'
            (but not \'postrosc\') use* ARCUS_HourCalcs()*

        3.  Otherwise, use *ARCUS_NotCprCalcs()*

    2.  These functions will read-in the data from the LabChart text
        files: *DataRead(animal, period);*

    3.  Remove data if RemoveDataChart() has been run.

    4.  Calculate Systolic AoP, RaP, PaP: *CPRSystolicFinder(animal,
        period, pauseThresh);*

    5.  Find pauses: *NoFlow(animal, period, pauseThresh);*

    6.  Calculate Diastolic AoP, RaP, PaP:\[animal\] =
        DiastolicRegularFinder(animal, period);

    7.  Calculate EtCO2: *EndTidalPeaks(animal, period, periodLength)*;

9.  Check for optics data, if LabChart data quality review has been
    completed (*interimFlag == 1*). Optics data will be located in the
    subject\'s interim folder (*animal.interimDir*). Filename syntax is
    *YYMMDD_ANUM_optics.mat.* If found:

    1.  Import *timing*, *raw_optics*, and *interim_optics* (data
        quality reviewed optics data).\\

    2.  Sync optics data to LabChart data using sync pulse sent during
        each mark (Note: there\'s a bug in this code).

        1.  If sync pulse does not align, use the start of the second
            period to align to t=0.  (first period is always baseline)

            1.  Cardiac Arrest → CPR

            2.  CPB → Bypass

    3.  Refresh 15s epoch data (*\[animal\] = EpochReport(animal,
        animal.periods{p, 1});*)

    4.  Refresh removal of \"bad data\" (*animal = RemoveData(animal,
        period);*)

10. Calculate relative % baseline:  *\[animal\] =
    PercentBaseline(animal)*

    1.  Calculate new field *animal.output.percBase*, all post baseline
        fields as a percentage of the mean of the baseline period

11. Check for RedCap data for current animal

12. Check data/interim for cohort-level files for MicroDialysis, Mito,
    etc

    1.  Currently only microdialysis supported (*animal =
        MicrodialysisProcessing(animal, microdialysisData);*)

    2.  Mito processing module (in development). Plan:\
        \* find raw mito for this event in directory\
        \* make calculations\
        \* add to animal structure

13. Output processed data: hemo file, and intermittent data files \
    (*\[animal\] = ARCUS_OutputData(animal, redCapFlag, ecmoFlag,
    interimFlag, endpointsFlag);*)

14. Output MATLAB data structure

    1.  If LabChart data has not been quality reviewed, save as
        (\'\*\_dataStructure_raw.mat\') in the \"raw\" subject labchart
        directory

    2.  Else, save as \'\*\_dataStructure.mat\' in the interim subject
        directory.

15. Upload to MATLAB database (data/endpoints)

Period-Specific LabChart Data Export
------------------------------------

-   The experiment file is opened in LabChart and manual exported into
    period-specific txt files with 100Hz sampling. 

-   Periods

    -   Cardiac Arrest

        -   baseline

        -   asphyxia

        -   cpr

        -   postrosc

    -   CO

        -   baseline

        -   co

        -   reoxy

-   Format: \"\<day\>\_\<anum\>\_\<period\>.txt\"

    -   \<day\> = yymmdd of experiment day

    -   \<anum\> = animal number

    -   \<period\> = lowercase period name

Import of .txt Files: \"Functions/DataRead.m\"
----------------------------------------------

Data headers are specified on Line 146:

animal.(period).raw.headers =

25×1 cell array

{\'Time\' }\
{\'EKG\' }\
{\'SpO2\' }\
{\'EtCO2\' }\
{\'Temp\' }\
{\'NasalTemp\' }\
{\'AoP\' }\
{\'RaP\' }\
{\'PaP\' }\
{\'PbtO2\' }\
{\'BrainTemp\' }\
{\'ICP1\' }\
{\'ICP2\' }\
{\'Periflux\' }\
{\'SBP_Labchart\' }\
{\'DBP_Labchart\' }\
{\'EtCO2_Labchart\'}\
{\'HR_Labchart\' }\
{\'Hemedex\' }\
{\'Optics_Guide\' }\
{\'DCS_Labchart\' }\
{\'HbO2_Labchart\' }\
{\'Hb_Labchart\' }\
{\'StO2_Labchart\' }\
{\'THC_Labchart\' }

If additional analog channels are added into LabChart, this needs to be
updated.

To see the raw data headers, insert breakpoint at Line 157:

animal.(period).importData.headers\'

ans =

34×1 cell array

{\'ChannelTitle\_\' }\
{\'HRPowerlab\' }\
{\'RectalTemp\' }\
{\'Pleth\' }\
{\'OpticsTimeSync\'}\
{\'AoP\' }\
{\'RaP\' }\
{\'EKG\' }\
{\'PAP\' }\
{\'ICP\' }\
{\'SpO2\' }\
{\'EtCO2\' }\
{\'HR_Nico\_\' }\
{\'Channel13\' }\
{\'Channel14\' }\
{\'AoP_1\' }\
{\'AoP_2\' }\
{\'O2_Licox\_\' }\
{\'Temp_Licox\_\' }\
{\'OpticsGuide\' }\
{\'Channel20\' }\
{\'Periflux\' }\
{\'DCS\' }\
{\'HbO2\' }\
{\'Hb\' }\
{\'CPPDiastolic\' }\
{\'SystolicBP\' }\
{\'DiastolicBP\' }\
{\'RAPSystolic\' }\
{\'RAPDiastolic\' }\
{\'StO2\' }\
{\'THC\' }\
{\'Channel32\' }\
{\'Var34\' }

Next the raw headers need to be mapped to the desired data headers.

for i = 1:length(animal.(period).importData.headers)\
header = animal.(period).importData.headers(i);

if strcmpi(header, \'ekg\')\
data(:, 2) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'spo2\')\
data(:, 3) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'etco2\')\
data(:, 4) = rawData(:, i+columnShift);\
ETCO2flag = 1;\
elseif strcmpi(header, \'capnogram\')\
if ETCO2flag == 0\
data(:, 4) = rawData(:, i+columnShift);\
end\
elseif strcmpi(header, \'rectaltemp\')\
data(:, 5) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'nasaltemp\')\
data(:, 6) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'aop\')\
data(:, 7) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'rap\')\
data(:, 8) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'pap\') \|\| strcmpi(header, \'pa\')\
data(:, 9) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'o2_licox\_\')\
data(:, 10) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'temp_licox\_\')\
data(:, 11) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'icp\') \|\| strcmpi(header, \'raumedic_icp\')
\|\| strcmpi(header, \'m_ICP_Millar\_\') \|\| strcmpi(header,
\'millarICP\')\
data(:, 12) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'icp_fluid\_\') \|\| strcmpi(header,
\'f_ICP_FluidFill\_\') \|\| strcmpi(header, \'fluidFilledICP\')\
data(:, 13) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'periflux\')\
data(:, 14) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'systolicbp\')\
data(:, 15) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'diastolicbp\')\
data(:, 16) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'endtidalmax\')\
data(:, 17) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'hrpowerlab\')\
data(:, 18) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'cbf_hemedex\_\')\
data(:, 19) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'opticsguide\') % subject to change for optics
channels\
data(:, 20) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'dcs\')\
data(:, 21) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'hbo2\')\
data(:, 22) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'hb\')\
data(:, 23) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'sto2\')\
data(:, 24) = rawData(:, i+columnShift);\
elseif strcmpi(header, \'thc\')\
data(:, 25) = rawData(:, i+columnShift);\
end

end

Calculated Variables: NotCprCalcs.m, CprCalcs.m
-----------------------------------------------

**function \[animal\] = NotCprCalcs(animal, period)**

**function \[animal\] = CprCalcs(animal, period)**

-   \[animal\] = DataRead(animal, period);

-   if isfield(animal, \'review\')\
         animal = RemoveData(animal, period);\
    end

-   pauseThresh = 1;\
    \[animal\] = CPRSystolicFinder(animal, period, pauseThresh);

-   \[animal\] = NoFlow(animal, period, pauseThresh);

-   \[animal\] = DiastolicRegularFinder(animal, period);

-   periodLength = 6;\
    \[animal\] = EndTidalPeaks(animal, period, periodLength);

-   \% plot legend\
    legend(\'AoP\', \'RaP\', \'EtCO2\', \'Periflux\', \'SBP\', \'DBP\',
    \'CoPP\',\...\
    \'Peak EtCO2\', \'Location\', \'Northwest\');\
    \
    save figure\
    savefig(strcat(num2str(animal.date), \'\_\',
    num2str(animal.animalNum), \'\_\', period, \'.fig\'));

Continuous to Epoch Data for \*\_hemodynamics.xlsx Export
---------------------------------------------------------

At the end of both CprCalcs and NotCprCalcs, EpochReport() is run in
order to break continuous data up into epochs, index and length
specificed in ARCUS_DataProcessing() by: 

*animal.periods{period, 2} = 15;*\
*animal.periods{period, 3} = 2;*

**function \[animal\] = EpochReport(animal, period,
turnOffReviewCalcs)**

Get the \<startTime\> and \<stopTime\> of data in that period from
*animal.(period).raw.data*, Col 1 (the time column).

\<data\> is a cell array that assembles all raw and calculated data
streams

-   data(1) = raw LabChart data

    -   *data{1} = animal.(period).raw.data;*

-   data(2:end) = calculated fields (these are pulled from fieldnames of
    *animal.(period).calculated*, e.g. :

    -   {\'systole\' }\
        {\'diastole\'}\
        {\'endTidal\'}\
        {\'zoll\' }\
        {\'DCS\' }\
        {\'StO2\' }\
        {\'THC\' }\
        {\'Hb\' }\
        {\'HbO2\' }

\<params\> is a constructed \<\#ofepochs\>x4 array that is saved in
*animal.(period).epochsParams* and stores the:

-   Col1: Epoch Index

-   Col2: Epoch start time

-   Col3: Epoch end time

-   Col4: Epoch duration

*animal.(period).epochsParams.headers = {\'Epoch Number\',\'Epoch Start
Time\', \'Epoch Stop Time\', \'Epoch Length (seconds)\',\'Number of
Beats/Compressions\', \'Pause Time\'};*

*animal.(period).epochsParams.data = params;*

A for-loop through \<data\> is used to populate \<epochData\>. Note: the
first column of all \<data\> cells elements is always the time
column.* times = data{n}(:, 1);*

Data Quality Review using \"\*\_hemodynamics.xlsx\"
---------------------------------------------------

If the user indicates that the \*\_hemodynamics_raw.xls\" file has been
quality reviewed, the following functions are used to find the removed
data and propagate it within the MATLAB structure. 

**function \[animal\] = RemoveDataChart(animal, hemodynamics,
inputHeaders)**

Creates a list of all removed data: *animal.review.cutPoints*

animal.review.cutPoints = \\{number of cuts}×8 cell array

-   Col 1: period name (e.g., \"baseline\")

-   Col 2: period number inside an array (e.g., \"\\\[1\]\")

-   Col 3: period-specific start time 

-   Col 4: period-specific end time

-   Col 5: channel name

-   Col 6: channel type (i.e., used for type-specific processing of data
    quality)

-   Col 7: period-specific start epoch

-   Col 8: period-specific end epoch

**function \[animal\] = RemoveData(animal, currentPeriod)**

These identified cutPoints are then applied to the \<animal\> structure
using \"RemoveData.m\"

Import of RedCap Data
---------------------

The RedCap directory specified at the top of the script will be searched
for an .xlsx file. This needs to be converted from .csv, the default
format of the export out of RedCap.

The lines of RedCap data matching the animal number will be assigned in
\"ARCUS_DataProcessing.m\", Line 653-668, to \<animalRedCap\>. 

The \<animal\> variable will then be updated with RedCap data after
being passed to \"RedCapProcessing.m\"

**\[animal, ecmoFlag\] = RedCapProcessing(animal, animalRedCap);**

-   Generate *periodList*: list of period names will be imported
    from *animal.periods.* Note: This is pulled from the original export
    of LabChart data .txt filenames. **RedCap entries must match these
    periods.**

-   Check for intra-arrest vasopressors. This is always within the first
    row of RedCap data.

    -   *VasoPressorTypeColString = \'DI\';* is the column label in
        excel of the first vasopressorType column, named \"vaso_1\" in
        the redcap .xlsx. Update this if the format of the redcap
        database changes.

    -   *VasoPressorTypeCol = letter2number(VasoPressorTypeColString);*
        will convert the column label to the column index as an integer.

    -   The script will then match the vasopressor type and time column
        for all entries until no more data is read in.

        -   Note: The RedCap database currently supports up to 65
            vasopressors entries.

    -   The data is saved within *animal.cpr.pressors.data*

    -   *animal.cpr.pressors.headers = {\'PressorType\',
        \'Minutes\',\'Seconds\'};*

-   Check for blood gas data. Only exists if there is greater than 1 row
    of RedCap data.

    -    *BGtimeColString = \'LR\'; * corresponds to .xlsx header
        \"time_point_bg\".

    -   Only examine rows of RedCap data where \"blood_gas\" is
        specified for the column titled \"redcap_repeat_instrument\"
        (this is hardcoded to be the second column. UPDATE if this
        changes).

    -   Match the period name and timepoint. *strcmpi(periodList{j,
        1}(1:3), C{1}(1:3))*

        -   Note there\'s separate logic for \"co\" because it only has
            2 letters. Also anything starting with \'pos\' is
            automatically designated for period 4.

    -   Align data with headers\
        *animal.(period).bloodgas.headers = {\'Hours\', \'Minutes\',
        \'A-pH\',\...*\
        *\'A-pCO2\', \'A-pO2\', \'A-Sodium\', \'A-Potassium\',
        \'A-Calcium\',\...*\
        *\'A-Glucose\', \'A-Lactate\', \'A-Hematocrit\',
        \'A-Bicarbonate\',\...*\
        *\'A-BaseExcess\', \'V-pH\', \'V-pCO2\', \'V-pO2\',
        \'V-Sodium\',\...*\
        *\'V-Potassium\', \'V-Calcium\', \'V-Glucose\',
        \'V-Lactate\',\...*\
        *\'V-Hematocrit\', \'V-Bicarbonate\', \'V-BaseExcess\',
        \'V-O2Sat\'};*

    -   Data saved to *animal.(period).bloodgas.data*

-   Check for CardiacOuput data

    -   *CardiacOutTimeColString = \'MR\';* corresponds to .xlsx header
        \"time_point_co\"

    -   *animal.(period).cardiacoutput.headers = {\'Hours\',
        \'Minutes\',\...*\
        *\'Wedge\', \'DocumentedMeanPA\',\...*\
        *\'CA-1\', \'HR-1\', \'CA-2\', \'HR-2\',\...*\
        *\'CA-3\', \'HR-3\', \'CA-4\', \'HR-4\'};*

    -   *animal.(period).cardiacoutput.data*

-   Check for ECMO drugs and infusions

    -   *ECMOtimeColString = \'ND\'*; corresponds to .xslx header
        \"time\" (Note, we should update this to \"ecmo_time\")

    -   *animal.ecmo.summary.headers = {\'ECMO Hour\',\...*\
        *\'Heparin Infusion\', \'Heparin Change To\',\...*\
        *\'Dex Infusion\', \'Dex Change To\',\...*\
        *\'Ketamine Infusion\', \'Ketamine Change To\',\...*\
        *\'Nicardipine Infusion\', \'Nicardipine Change To\',\...*\
        *\'Epi Infusion\', \'Epi Change To\',\...*\
        *\'Circuit Flow Rate\', \'Circuit RPM\', \'Circuit
        Sweep\',\...*\
        *\'Circuit FiO2\', \'Circuit Pre Pressure\', \'Circuit Post
        Pressure\',\...*\
        *\'Circuit Transmembrance Pressure\', \'Circuit Venous
        Pressure\',\...*\
        *\'Urine Output Volume\', \'Vent Tidal Volume\', \'Vent Peak
        Insp Pressure\',\...*\
        *\'FiO2 Change\', \'Sweep Change\', \'Bicarb Given\',\...*\
        *\'Potassium Given\', \'Calcium Given\', \'Furosemide
        Given\',\...*\
        *\'Dextrose 5% Given\', \'Dextrose 10% Given\', \'Whole Blood
        Given\',\...*\
        *\'Normal Saline Given\',\...*\
        *\'Buprenorphone Given\', \'Cefazolin Given\', \'Microdialysis
        switched\',\...*\
        *\'Whole Blood Drawn\'};*

-   If data is detected for period-specific data (eg. Cardiac Output,
    Blood Gas) but no label is detected, the default label
    \"unlabeled_00:00\" will be assigned.

-   If there are columns that are unaccounted for, the program will
    display a warning: \"Has RedCap format changed?\"

Import of Optics Data
---------------------

If the user designates that the data has been quality reviewed, program
searches for YYMMDD_ANUM_optics.mat in the interim folder.

The optics MATLAB file contains several variable to permit selective
loading of different data streams: optics, moberg, aux_inputs.

-   optics cover all DOS and DCS data streams

-   moberg covers all instruments connected to the Moberg: EEG, Licox,
    Carescape, Hemedex

-   aux_inputs covers all analog and digital inputs to our DOS/DCS
    computers: bypass flowmeter, periflux, in-line blood gas

### Detailed structure of available contents to load:

-   modified: timestamp of when this data structure was last modified

-   SID: optics study ID, e.g. PFR014

-   exp_date: injury date (YYMMDD)

-   timing: timing data to sync optics and labchart, e.g.

    -   t0_optics: \'12-17-2019 10:47:10.867\' → system time of t=0 for
        all optics timestreams

    -   t0_labchart: \'12-17-2019 10:47:09.627\' → labchart system time
        of t=0 for all optics timestreams

    -   t0_opticsmark: 49 → the optics mark for t=0

    -   **markdata: \[1×1 struct\] → list of all marks recorded during
        case, future use to pull exact timing of drug changes**

    -   syncmark: 16

    -   baselinemarks: \[43 44\]

    -   CLAMPmark: 49

    -   CPRmark: 59

    -   ROSCmark: 78

    -   endmark: 172

    -   vitals_syncmark: 37

    -   vitals_endmark: 154

-   optics: struct with fields:

    -   meta: \[1×1 struct\] (NOT IMPLEMENTED)

        -   instrument

        -   probe

    -   raw: \[1×1 struct\] with fields:

        -   fields: {1×5 cell} → matched the fieldname within
            *optics.raw.data*

        -   data: \[1×1 struct\] with fields:

            -   StO2: \[1×1 struct\]

> THC: \[1×1 struct\]\
> HbO2: \[1×1 struct\]\
> Hb: \[1×1 struct\]\
> DCS: \[1×1 struct\]

-   interim: \[1×1 struct\] with fields:

    -   data: \[14862×6 double\] → data column matches data stream index
        of *optics.interim.fields*

    -   fields: {1×6 cell}

```{=html}
<!-- -->
```
-   moberg: struct with fields:

    -   meta: \[1×1 struct\] (NOT IMPLEMENTED)

    -   raw: \[1×1 struct\] with fields:

        -   fields: {1×7 cell} → matched the fieldname within
            *moberg.raw.data*

        -   data: \[1×1 struct\] with fields:

            -   EEG_Composite_Impedance: \[1×1 struct\]

> EEG_Composite_SampleSeries: \[1×1 struct\]\
> HR: \[1×1 struct\]\
> ICT: \[1×1 struct\]\
> PLETH: \[1×1 struct\]\
> PbtO2: \[1×1 struct\]\
> SpO2: \[1×1 struct\]

-   interim: \[1×1 struct\] with fields:

    -   data: \[14862×4 double\]

    -   fields: {1×4 cell}

        -   {\'Time\' }\
            {\'ICT\' }\
            {\'PbtO2\'}\
            {\'SpO2\' }

```{=html}
<!-- -->
```
-   aux_inputs: struct with fields:

    -   meta: \[1×1 struct\] (NOT IMPLEMENTED)

    -   raw: \[1×1 struct\] with fields:

        -   fields: {\'PeriFlux\'}

        -   data: \[1×1 struct\]

    -   interim: \[1×1 struct\]

Export/Saving of Data
---------------------

**function \[animal\] = ARCUS_OutputData(animal, RedCapFlag, ecmoFlag,
rawFlag, interimFlag, endpointsFlag)**

Saves the following files:

-   \"\*\_ecmosummary.xlsx\"

-   \"\*\_codemeds.xlsx\"

-   \"\*\_bloodgas.xlsx\"

-   \"\*\_cardiacoutput.xlsx\"

-   \"\*\_microdialysis.xlsx\"

-   \"\*\_hemodynamics.xlsx\" or \"\*\_hemodynamics_raw.xlsx\"

### Detailed dive:

Default raw, interim, endpoints flags for legacy support: 

-   rawFlag = 1;

-   interimFlag = 0;

-   endpointsFlag = 0;

[Cardiac Arrest]{.ul} (*if strcmp(animal.experimentType, \'CPR\') \|\|
strcmp(animal.experimentType, \'ECPR\')*)

-   Calculate the number of periods, detect intermittent data types
    (*flags*) and format their output structure/headers/data in
    *animal.output.(dataType).data*\
    **\[animal, numPeriods, postRoscPeriod, intermitTypes, flags\] =
    Output_PeriodSize(animal, periodList, RedCapFlag);**

    -   flags.bloodgasFlag = 0;\
        flags.cardiacoutputFlag = 0;\
        flags.microdialysisFlag = 0;

    -   animal.output.bloodgas.headers = {\'Period\', \'Hours\',\...\
        \'Minutes\', \'A-pH\',\...\
        \'A-pCO2\', \'A-pO2\', \'A-Sodium\', \'A-Potassium\',
        \'A-Calcium\',\...\
        \'A-Glucose\', \'A-Lactate\', \'A-Hematocrit\',
        \'A-Bicarbonate\',\...\
        \'A-BaseExcess\',
        \'V-pH\',\'V-pCO2\',\'V-pO2\',\'V-Sodium\',\...\
        \'V-Potassium\',\'V-Calcium\',\'V-Glucose\',\'V-Lactate\',\...\
        \'V-Hematocrit\',\'V-Bicarbonate\',\'V-BaseExcess\',\...\
        \'V-O2Sat\', \'ACT\'};

    -   animal.output.cardiacoutput.headers = {\'Period\',
        \'Hours\',\...\
        \'Minutes\', \'Wedge\', \'DocumentedMeanPA\',\...\
        \'CO-1\', \'HR-1\', \'CO-2\', \'HR-2\',\...\
        \'CO-3\', \'HR-3\', \'CO-4\', \'HR-4\'};

    -   animal.output.microdialysis.headers = {\'Period\',
        \'Hours\',\...\
        \'Minutes\', \'Pyruvate\',\'Lactate\', \'Glycerol\',
        \'Glucose\'};

-   Designate output data streams to match with intermittent data
    (above):

    -   intermitHemoHeaders= {\... % Must be exact match to
        animal.output.main.headers\
                \'MAP\', \...\
                \'CPP\', \...\
                \'EtCO2\', \...\
                \'PbtO2\', \...\
                \'ICP\', \...\
                \'Periflux\', \...\
                \'DCS\', \...\
                \'StO2\', \...\
                \'THC\', \...\
                \'Hb\', \...\
                \'HbO2\'};

-   For each period format hemodynamics epoch data for output, create
    *animal.output.main*:\
    **\[animal, epochIndex\] = Output_Hemodynamics(animal, periodList{i,
    1}, i, epochIndex);**

    -   Designate format of \"\*\_hemodynamics.xlsx\" file including
        data streams to output:

        -   animal.output.main.headers = {\...\
                \'Animal_Number\',\...     %1\
                \'Group\',\...             %2\
                \'Period\',\...            %3\
                \'Epoch\',\...             %4\
                \'Epoch_Length\',\...      %5\
                \'SpO2\',\...              %6\
                \'Temp\',\...              %7\
                \'MAP\',\...               %8\
                \'RaP_Mean\',\...          %9\
                \'PaP\',\...               %10\
                \'PbtO2\',\...             %11\
                \'BrainTemp\',\...         %12\
                \'ICP\',\...               %13\
                \'Periflux\',\...          %14\
                \'HR\',\...                %15\
                \'SBP\',\...               %16 \
                \'DBP\',\...               %17\
                \'CPP\',\...               %18\
                \'RaP_Diastole\',\...      %19\
                \'EtCO2\',\...             %20\
                \'Depth_mm\',\...          %21\
                \'ReleaseVelocity\',\...   %22\
                \'DCS\',\...               %23\
                \'StO2\',\...              %24\
                \'THC\',\...               %25\
                \'Hb\',\...                %26\
                \'HbO2\'};              %27

    -   If \"Optics_Guide\" is detected in the
        *animal.(period).raw.headers*, also add optics labchart headers:

        -   animal.output.main.headers = \[\...\
                    animal.output.main.headers {\...\
                    \'Optics_Guide\',\...      %28\
                    \'DCS_Labchart\',\...      %29\
                    \'HbO2_Labchart\',\...     %30\
                    \'Hb_Labchart\',\...       %31\
                    \'StO2_Labchart\',\...     %32\
                    \'THC_Labchart\'}\];        %33

-   If intermittent data for the period exists, match hemodynamic data
    to the timepoints, save to *animal.output.(dataType).data*\
    **function \[animal, outputIndex\] = Output_IntermittentData(animal,
    period, periodNum, outputIndex, dataType)**

    -   Additional hemodynamic data specified by \<intermitHemoHeaders\>
        is time matched

-   If ECMO study, write special ecmo summary (\'\*\_ecmosummary.xlsx\')
    from redcap (*animal.ecmo.summary.data*) to interim directroy.

-   Write pressor data to \"\*\_codemeds.xlsx\" in interim directory.

-   Write bloodgas data to \"\*\_bloodgas.xlsx\" in interim directory.

-   Write cardiac output data to \"\*\_cardiacoutput.xlsx\" in interim
    directory.

-   Write microdialysis data to \"\*\_microdialysis.xlsx\" in interim
    directory.

-   Write hemodynamics files

    -   if \~interimflag, then save to data/raw/\<YYMMDD_ANUM\> and add
        \"\_raw\" extension

    -   Else save to data/interim/\<YYMMDD_ANUM\>

    -   Archives all existing \"\*\_hemodynamics\*.xlsx\" files in the
        directory before saving to prevent overwriting.
